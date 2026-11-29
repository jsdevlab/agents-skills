# CI reference

Two workflows, two purposes:

1. **Check** every pull request and push: `cargo deny check` plus a drift check
   for committed LICENSE/NOTICE files. Read-only token.
2. **Regenerate** on a schedule or manual dispatch: run the generation script
   and open a pull request with the changed artifacts. Write token, no fork code.

Keeping them separate keeps the normal CI read-only and makes the write path
explicit. Both install their tools with `taiki-e/install-action`, which downloads
prebuilt binaries with checksums instead of building from source or pulling a
Docker image.

## Contents

- [Pinned versions](#pinned-versions)
- [Why install-action](#why-install-action)
- [Check workflow](#check-workflow)
- [Official cargo-deny action](#official-cargo-deny-action)
- [Advisories](#advisories)
- [Regeneration workflow](#regeneration-workflow)
- [Permissions and tokens](#permissions-and-tokens)
- [Determinism](#determinism)
- [Monorepos](#monorepos)
- [SARIF and code scanning](#sarif-and-code-scanning)

## Pinned versions

The examples use full commit SHAs with a version comment. Update them
deliberately; a floating `@v2` can change behavior between runs.

| Action / tool | Version | Pin |
| --- | --- | --- |
| `actions/checkout` | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| `dtolnay/rust-toolchain` | stable branch | `39008827e6b4319a349e9a42dfc90579dd25f1ca` |
| `taiki-e/install-action` | v2.90.11 | `073e1fd0bc889c9aee68dbaaa927cde1b5653a83` |
| `cargo-deny` via install-action | 0.22.1 | `tool: cargo-deny@0.22.1` |
| `cargo-about` via install-action | 0.9.3 | `tool: cargo-about@0.9.3` |
| `EmbarkStudios/cargo-deny-action` | v2.1.5 (alternative) | `bb119f768ea239e765aeaef5769558d4f21213aa` |
| `peter-evans/create-pull-request` | v8.1.3 | `3ffccacd46053766916f087ce41d627c0b8cf2d1` |

Version note: install-action v2.90.11 (2026-11-26) predates cargo-deny 0.22.2
(2026-11-27), so its manifest pins **0.22.1**. That is within the 0.22 schema the
skill targets. When install-action publishes a release whose
`manifests/cargo-deny.json` includes 0.22.2, bump the pin and the action SHA
together. The official cargo-deny action v2.1.5 bundles 0.22.2 if you need the
newest patch now.

`taiki-e/install-action` is a composite action, so Node runtime policy does not
apply. It downloads the release binary and verifies its checksum; the manifests
for both tools are maintained in the install-action repository.

## Why install-action

- **Fast:** a prebuilt musl/Windows/macOS binary is downloaded, not compiled.
  `cargo install cargo-about` builds a large dependency tree and can take
  several minutes; the Docker cargo-deny action pulls an image.
- **Pinned:** `tool: cargo-about@0.9.3` installs exactly that release, so the
  NOTICE output is reproducible.
- **Checksummed:** install-action verifies the release hash by default. Do not
  disable `checksum`.
- **No extra cache step:** the action handles download caching internally. The
  old `actions/cache` workaround for `~/.cargo/bin/cargo-about` is unnecessary.

If a platform has no prebuilt asset, install-action falls back to
`cargo-binstall` and then `cargo install`. For a fast, deterministic CI, run the
generation/check jobs on `ubuntu-latest` (x86_64 Linux has binaries for both
tools). Set `fallback: none` if you prefer a hard failure over a silent source
build.

## Check workflow

`.github/workflows/licenses.yml`:

```yaml
name: License compliance

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: '17 6 * * *'   # daily advisory check

permissions:
  contents: read

concurrency:
  group: licenses-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  deny-gate:
    name: cargo-deny (bans, licenses, sources)
    if: github.event_name != 'schedule'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
        with:
          toolchain: "1.90.0"

      - uses: taiki-e/install-action@073e1fd0bc889c9aee68dbaaa927cde1b5653a83 # v2.90.11
        with:
          tool: cargo-deny@0.22.1

      - name: Check policy
        run: cargo deny --all-features --locked --workspace check bans licenses sources

  advisories:
    name: cargo-deny (advisories)
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
        with:
          toolchain: "1.90.0"

      - uses: taiki-e/install-action@073e1fd0bc889c9aee68dbaaa927cde1b5653a83 # v2.90.11
        with:
          tool: cargo-deny@0.22.1

      - name: Check advisories
        run: cargo deny --all-features --locked --workspace check advisories

  license-artifacts:
    name: LICENSE and NOTICE are current
    if: github.event_name != 'schedule'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
        with:
          toolchain: "1.90.0"

      - uses: taiki-e/install-action@073e1fd0bc889c9aee68dbaaa927cde1b5653a83 # v2.90.11
        with:
          tool: cargo-about@0.9.3

      - name: Verify tools
        run: |
          cargo-about --version
          jq --version

      - name: Fetch dependencies
        run: cargo fetch --locked

      - name: Check artifacts
        run: bash scripts/rust-license-files.sh check
```

Notes:

- `--workspace` makes every workspace member a graph root. It is automatic for a
  virtual manifest, but a non-virtual workspace root otherwise checks only the
  root package's graph. Pass it in CI for workspaces.
- `--locked` requires a committed `Cargo.lock`. For a library that does not
  commit a lockfile, drop `--locked` from both the CLI and the script's CI path;
  artifacts are then resolved fresh and are not fully reproducible. The
  recommendation is to commit `Cargo.lock` for applications and for CI.
- The `toolchain` input is the project's MSRV or a current stable release. The
  cargo-deny binary invokes `cargo metadata`, so a Rust toolchain must be
  installed even though cargo-deny itself is prebuilt.
- `deny-gate` deliberately excludes advisories so a newly published advisory
  does not fail unrelated pull requests. The scheduled `advisories` job is the
  policy gate for advisories.
- `jq` is preinstalled on GitHub-hosted Ubuntu runners. The script checks for it
  and fails with an install hint if it is missing.
- If `scripts/rust-license-files.sh` is not present, this job fails. Copy it into
  the repository when adopting the skill.

## Official cargo-deny action

If the repository prefers the official Docker action (or needs cargo-deny 0.22.2
before install-action's manifest catches up), replace the install-action and CLI
step with:

```yaml
      - uses: EmbarkStudios/cargo-deny-action@bb119f768ea239e765aeaef5769558d4f21213aa # v2.1.5
        with:
          command: check bans licenses sources
          arguments: --all-features --locked --workspace
          rust-version: "1.90.0"
```

The action bundles cargo-deny 0.22.2 and Rust 1.85.0; `rust-version` updates the
toolchain before the check. It is convenient for private git dependencies
(`credentials`, `ssh-key` inputs), but slower than install-action because it
pulls a Docker image. Do not use both in the same job.

## Advisories

Advisories change without a code change, so a push-only check is insufficient.
Run advisories on a schedule (daily for active projects, weekly for
low-activity ones). Options:

- **Scheduled job in the same workflow** as above, failing the scheduled run.
  GitHub notifies the maintainers of failed scheduled workflows by email.
- **Scheduled job that opens an issue** using `gh issue create` or
  `peter-evans/create-issue-from-file` when the check fails. This gives a
  durable record, but needs `issues: write`.
- **Upstream matrix pattern** with `continue-on-error` on advisories so new
  advisories do not break PRs. This is acceptable, but do not let it be the
  only advisory check; keep a failing scheduled run.

Ignore an advisory only with a reason and an expiry:

```toml
[advisories]
ignore = [
  { id = "RUSTSEC-0000-0000", reason = "code path not used; upstream fix pending", expiry = "2026-12-31" },
]
```

## Regeneration workflow

`.github/workflows/licenses-generate.yml`:

```yaml
name: Regenerate license artifacts

on:
  workflow_dispatch:
  schedule:
    - cron: '41 4 * * 1'   # weekly

permissions:
  contents: write
  pull-requests: write

concurrency:
  group: licenses-generate
  cancel-in-progress: false

jobs:
  regenerate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
        with:
          toolchain: "1.90.0"

      - uses: taiki-e/install-action@073e1fd0bc889c9aee68dbaaa927cde1b5653a83 # v2.90.11
        with:
          tool: cargo-about@0.9.3

      - name: Fetch dependencies
        run: cargo fetch

      - name: Generate
        run: bash scripts/rust-license-files.sh generate

      - name: Open pull request
        uses: peter-evans/create-pull-request@3ffccacd46053766916f087ce41d627c0b8cf2d1 # v8.1.3
        with:
          branch: chore/regenerate-license-artifacts
          delete-branch: true
          commit-message: 'chore(licenses): regenerate LICENSE and NOTICE files'
          title: 'chore(licenses): regenerate LICENSE and NOTICE files'
          body: |
            Regenerated by `.github/workflows/licenses-generate.yml`.

            Review the third-party component changes before merging.
          add-paths: |
            **/LICENSE
            **/LICENSE-*
            **/NOTICE
```

Notes:

- When there is nothing to commit, `create-pull-request` succeeds without
  opening a PR.
- The default `GITHUB_TOKEN` can create the branch and PR, but workflows on
  that PR (including the check workflow) do not run. If the generated PR must
  run CI, use a GitHub App token (`actions/create-github-app-token`) or a
  fine-grained PAT with only the needed scopes.
- The generation job runs only on `workflow_dispatch` / `schedule`, never on
  `pull_request`, so it never checks out and executes fork code with a write
  token.
- Running generation weekly catches artifact drift caused by upstream yanks,
  cargo-about database updates, or a lockfile that was updated directly. Most
  drift comes from dependency PRs, which the `license-artifacts` check catches
  before merge.
- If the repository uses a `NOTICE` filename different from the script's output,
  adjust the script and `add-paths` together.

## Permissions and tokens

| Workflow | Permissions |
| --- | --- |
| Check | `contents: read` |
| Regeneration | `contents: write`, `pull-requests: write` |

- Never run license generation with `pull_request_target` and a checkout of the
  PR head; that executes untrusted code with a write token.
- For fork PRs, the default token is read-only. The check workflow only reads,
  so it works. The regeneration workflow is not triggered by forks.
- A GitHub App token is preferable to a PAT for generated PRs: short-lived,
  repository-scoped, and auditable.
- If the repository restricts third-party actions, replace install-action with a
  pinned release archive download and checksum verification; keep the commands
  identical.

## Determinism

- Generate and check on the same OS (Ubuntu in these examples). Platform-specific
  dependencies can change `targets` resolution and the resulting file.
- Use the same cargo-about version everywhere; pin it in the workflow and in
  the local instructions.
- Use `--locked` and a committed `Cargo.lock`.
- Keep `targets` and feature resolution identical between `deny.toml`,
  `about.toml`, and the script's `CARGO_ABOUT_ARGS`.
- Do not run `cargo update` inside the check job. If the lockfile must be
  refreshed, that is a separate change reviewed on its own.

## Monorepos

For multiple independent workspaces in one repository, run one job per
workspace:

```yaml
      - uses: taiki-e/install-action@073e1fd0bc889c9aee68dbaaa927cde1b5653a83 # v2.90.11
        with:
          tool: cargo-about@0.9.3

      - name: Check workspace A
        working-directory: services/api
        run: |
          cargo fetch --locked
          PROJECT_ROOT="$PWD" bash "$GITHUB_WORKSPACE/scripts/rust-license-files.sh" check

      - name: Check workspace B
        working-directory: services/worker
        run: |
          cargo fetch --locked
          PROJECT_ROOT="$PWD" bash "$GITHUB_WORKSPACE/scripts/rust-license-files.sh" check
```

For cargo-deny, install `cargo-deny@0.22.1` once and run it per workspace with
`working-directory` and `--manifest-path`/`--workspace`. Each workspace needs
its own `deny.toml`, `about.toml`, and license files.

## SARIF and code scanning

`cargo-deny` can emit SARIF:

```bash
cargo deny check --format sarif > deny.sarif
```

Upload with `github/codeql-action/upload-sarif` and `security-events: write`.
The experimental format can change; pin the cargo-deny version. Install
cargo-deny with install-action and run the CLI so the SARIF file is on the
runner.
