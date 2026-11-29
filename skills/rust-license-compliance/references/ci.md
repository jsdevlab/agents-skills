# CI reference

Three workflows, three purposes:

1. **Check** on pull requests and pushes: `cargo deny check` policy gate, plus a
   drift check for committed LICENSE/NOTICE files on pull requests. Read-only
   token.
2. **Advisories** on a schedule: `cargo deny check advisories`, because new
   advisories appear without a code change.
3. **Sync** on every push to the main branch: regenerate the artifacts; if they
   differ, open or update a pull request and leave it for human review. Write
   token, trusted pushes only, never auto-merged.

Keeping check and sync separate keeps the normal CI read-only and makes the
write path explicit. All jobs install their tools with `taiki-e/install-action`,
which downloads prebuilt binaries with checksums instead of building from source
or pulling a Docker image.

## Contents

- [Adapt to the existing repository](#adapt-to-the-existing-repository)
- [Pinned versions](#pinned-versions)
- [Why install-action](#why-install-action)
- [Check workflow](#check-workflow)
- [Official cargo-deny action](#official-cargo-deny-action)
- [Advisories](#advisories)
- [Push-triggered sync workflow](#push-triggered-sync-workflow)
- [Permissions and tokens](#permissions-and-tokens)
- [Determinism](#determinism)
- [Monorepos](#monorepos)
- [SARIF and code scanning](#sarif-and-code-scanning)

## Adapt to the existing repository

The YAML below assumes GitHub Actions and a `main` branch. Before copying it:

- Detect the default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`,
  or read the existing workflows) and replace `main` in `on.push.branches`,
  `if: github.ref == 'refs/heads/main'`, and any PR base.
- Inspect existing workflow files and jobs. Add these jobs to the existing CI
  file, or use a new file with a non-conflicting name. Do not duplicate tests or
  dependency jobs that already run.
- If the repository uses GitLab CI, Buildkite, or another system, translate the
  commands and permissions. The sync PR becomes a merge request. Do not create
  `.github/workflows` for a repository that does not use GitHub Actions.
- Reuse the repository's runner OS, Rust toolchain/MSRV, features, targets, and
  cache. The examples' `1.90.0` and six-target lists are illustrative.
- Preserve existing permissions and secrets. The check jobs need
  `contents: read`; the sync job needs write only on trusted pushes.
- If branch protection requires checks on the sync PR, remember that a PR
  created with the default `GITHUB_TOKEN` does not trigger workflows; use a
  GitHub App token or a PAT.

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
    if: github.event_name == 'pull_request' || github.event_name == 'workflow_dispatch'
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
- `license-artifacts` runs on pull requests, not on pushes to main. On main, the
  sync workflow regenerates and opens a PR; the pull-request check ensures that
  PR (and every other PR) contains current artifacts before it can merge. This
  keeps main from turning red simply because a dependency merged.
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

## Push-triggered sync workflow

`.github/workflows/licenses-sync.yml`:

```yaml
name: Sync license artifacts

on:
  push:
    branches: [main]
    paths:
      - '**/Cargo.toml'
      - '**/Cargo.lock'
      - '**/about.toml'
      - '**/LICENSE'
      - '**/LICENSE-*'
      - '**/COPYING'
      - '**/COPYING.*'
      - '**/NOTICE'
      - '**/rust-license-files.sh'
  workflow_dispatch:
  schedule:
    - cron: '41 4 * * 1'   # weekly safety net

permissions:
  contents: write
  pull-requests: write

concurrency:
  group: licenses-sync
  cancel-in-progress: false

jobs:
  sync:
    if: github.ref == 'refs/heads/main'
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
        run: cargo fetch --locked

      - name: Generate
        run: bash scripts/rust-license-files.sh generate

      - name: Open or update pull request
        uses: peter-evans/create-pull-request@3ffccacd46053766916f087ce41d627c0b8cf2d1 # v8.1.3
        with:
          branch: chore/regenerate-license-artifacts
          delete-branch: true
          commit-message: 'chore(licenses): sync LICENSE and NOTICE files'
          title: 'chore(licenses): sync LICENSE and NOTICE files'
          body: |
            The committed LICENSE/NOTICE files differ from the output generated
            from the current lockfile.

            This PR is generated by `.github/workflows/licenses-sync.yml` after a
            push to main. It is intentionally left for human review and is **not**
            auto-merged. Check the dependency and license changes before merging.

            If this PR needs to run the normal checks, re-run it with a GitHub App
            token or a fine-grained PAT: PRs created with the default
            `GITHUB_TOKEN` do not trigger workflows.
          add-paths: |
            **/LICENSE
            **/LICENSE-*
            **/COPYING
            **/COPYING.*
            **/NOTICE
```

Notes:

- Runs on every push to `main`, including the merge of this PR. If nothing
  changed, `create-pull-request` succeeds without opening a PR, so there is no
  loop.
- If a PR already exists on the branch, the action updates it with the new
  artifacts instead of opening a second PR.
- **No auto-merge.** The PR waits for a maintainer. Do not add auto-merge or a
  merge-queue rule for this branch unless the review policy explicitly allows
  it.
- The sync job runs only on `push` to `main`, `workflow_dispatch` on `main`,
  and `schedule`; never on `pull_request`. It never checks out and executes fork
  code with a write token.
- The policy gate (`deny-gate`) runs on the same push. If the new dependency
  violates policy, the sync PR may still be opened, but it cannot merge until
  the policy issue is fixed. That is intentional: the PR shows both the artifact
  change and the policy failure.
- The default `GITHUB_TOKEN` cannot trigger workflows on the PR it creates. If
  the PR must run CI, use a GitHub App token
  (`actions/create-github-app-token`) or a fine-grained PAT with only the
  scopes this workflow needs. A GitHub App token is preferable: short-lived,
  repository-scoped, auditable.
- The weekly schedule is a safety net for drift that does not come from a push
  (for example, a manual lockfile edit or a tooling change). Remove it only if
  every dependency change reaches `main` through this workflow.
- The `paths` filter keeps the sync job off documentation-only pushes. It
  includes dependency manifests, the lockfile, the cargo-about config, license
  files, NOTICE, and the generation script. Add any other input the script reads
  (for example a custom `NOTICE_JQ` file).
- A custom root `license-file` such as `legal/TERMS.md` is copied under its
  basename. Add that path to `paths` and the copied basename (for example
  `**/TERMS.md`) to `add-paths`; otherwise the sync PR misses it.
- If the repository uses a `NOTICE` filename or a `COPYING` convention different
  from the script's output, adjust the script, the `paths` filter, and
  `add-paths` together.

## Permissions and tokens

| Workflow | Permissions |
| --- | --- |
| Check | `contents: read` |
| Sync | `contents: write`, `pull-requests: write` |

- Never run license generation with `pull_request_target` and a checkout of the
  PR head; that executes untrusted code with a write token.
- For fork PRs, the default token is read-only. The check workflow only reads,
  so it works. The sync workflow is not triggered by forks; it runs only on
  trusted pushes to `main`, manual dispatch, and schedule.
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
- Do not run `cargo update` inside the check or sync job. If the lockfile must
  be refreshed, that is a separate change reviewed on its own.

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
its own `deny.toml`, `about.toml`, and license files. The sync workflow must
also be run once per workspace (one job per `PROJECT_ROOT`), or its `paths`
filter and `add-paths` must cover every workspace.

## SARIF and code scanning

`cargo-deny` can emit SARIF:

```bash
cargo deny check --format sarif > deny.sarif
```

Upload with `github/codeql-action/upload-sarif` and `security-events: write`.
The experimental format can change; pin the cargo-deny version. Install
cargo-deny with install-action and run the CLI so the SARIF file is on the
runner.
