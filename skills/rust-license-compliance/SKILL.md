---
name: rust-license-compliance
description: >-
  Use this skill for license and dependency-compliance work in Rust/Cargo projects: auditing the crate graph with cargo-deny, writing `deny.toml` policy, generating a LICENSE for the project and a NOTICE for third-party dependencies with cargo-about, doing this per crate in a workspace, and automating the check or regeneration in CI, including a push-triggered sync PR when LICENSE/NOTICE artifacts drift. Trigger it when the user mentions cargo-deny, cargo-about, `deny.toml`, `about.toml`, Rust license checks, third-party NOTICE/attribution files, dependency license allowlists, workspace LICENSE/NOTICE generation, or a failing Rust license CI job. Chinese cues — Rust 许可证合规, 开源协议检查, 第三方依赖声明, NOTICE 生成, cargo-deny, cargo-about, 许可证 CI. Skip non-Rust ecosystems, license-header insertion (the `license` skill covers skywalking-eyes/license-eye), and general license-choice advice.
---

# Rust license compliance

Three artifacts, two tools:

| Artifact | Covers | Produced by |
| --- | --- | --- |
| `LICENSE` (or `LICENSE-MIT` + `LICENSE-APACHE`) | Your own code | The project's SPDX choice, from the bundled canonical texts |
| `NOTICE` | Third-party crates | `cargo-about` JSON, rendered by the bundled script |
| `deny.toml` / `about.toml` | Policy and attribution config | Maintainer decisions |

`cargo-deny` is the **gate**: it rejects a dependency graph whose licenses,
sources, bans, or advisories violate policy. `cargo-about` is the **writer**: it
resolves each crate's license expression and produces the attribution data.

They do different jobs, but they must describe the same graph. If
`deny.toml` allows a license that `about.toml` does not accept (or vice versa),
CI becomes contradictory: the gate passes while NOTICE is incomplete, or the
gate fails on a dependency that NOTICE already attributes. The alignment table
in "Configure cargo-about" is the part to get right.

In a workspace this is **per crate**. A root LICENSE is not packaged into a
member's `.crate` archive, and a workspace-wide NOTICE over-attributes every
crate. Every package gets its own LICENSE and NOTICE.

## Inspect first

Run from the repository root and establish the facts before writing anything:

```bash
# Layout, licensing, publication
cat Cargo.toml
find . -name Cargo.toml -not -path './target/*'
cargo metadata --no-deps --format-version 1 | jq -r \
  '.packages[] | [.name, (.license // "none"), (.publish|tostring), .manifest_path] | @tsv'

# Existing artifacts and policy
ls LICENSE* COPYING* NOTICE deny.toml about.toml 2>/dev/null
head -20 LICENSE 2>/dev/null
grep -R "cargo-deny\|cargo-about\|license-files" .github/workflows 2>/dev/null

# Tooling
cargo --version
cargo deny --version
cargo about --version
jq --version
```

Then answer:

1. **What SPDX license does the project claim?** `[package].license`,
   `[workspace.package].license`, or an existing LICENSE file. If none, ask.
   Do not pick a license for the user.
2. **Who is the copyright holder and what year?** Existing LICENSE, `authors`,
   the organization, or ask. Do not invent a legal person.
3. **Single crate or workspace?** Which members are publishable
   (`publish != false`)? The user wants artifacts for every crate unless they
   say otherwise.
4. **Which platforms ship?** Linux only? Desktop across three OSes? This
   determines `targets` in both configs.
5. **What is the license policy?** Permissive only, or are MPL/EPL/LGPL
   acceptable? This determines the allowlist. Do not assume a broad policy.

## Step 1: create the project LICENSE

If a root `LICENSE`, `LICENSE-*`, or `COPYING*` exists, it is the source of
truth. Do not overwrite it with a template; inspect that it matches the
declared SPDX ID.

If it is missing, create it from `assets/licenses/`:

- Single license: copy the text to `LICENSE`, replacing:
  - MIT: `<year>`, `<copyright holders>`
  - Apache-2.0: `[yyyy]`, `[name of copyright owner]`
  - BSD-2-Clause / BSD-3-Clause: `<year>`, `<owner>`
  - ISC: `<year>`, `<owner>`
  - MPL-2.0: no placeholders
- `MIT OR Apache-2.0`: create `LICENSE-MIT` and `LICENSE-APACHE` from the
  canonical texts, plus `LICENSE` from `assets/LICENSE-dual.txt`.
- Any other SPDX ID: fetch the canonical text from the SPDX License List
  (`https://raw.githubusercontent.com/spdx/license-list-data/main/text/<ID>.txt`
  or `https://spdx.org/licenses/<ID>.json`) or ask for it. Never hand-write or
  paraphrase license text.

For a different license expression (for example `MIT OR Apache-2.0 OR
BSD-3-Clause`), adapt the pointer file; the script copies every root
`LICENSE*` file into each crate. `workspace-artifacts.md` has the details.

## Step 2: configure cargo-deny

Start from `assets/deny.toml`. The essential decisions:

```toml
[graph]
targets = ["x86_64-unknown-linux-gnu", "aarch64-apple-darwin", "x86_64-pc-windows-msvc"]
all-features = true

[advisories]
yanked = "deny"
unmaintained = "workspace"
unsound = "workspace"
ignore = []

[bans]
multiple-versions = "warn"
wildcards = "deny"

[sources]
unknown-registry = "deny"
unknown-git = "deny"

[licenses]
confidence-threshold = 0.9
allow = [
  "MIT", "Apache-2.0", "Apache-2.0 WITH LLVM-exception",
  "BSD-2-Clause", "BSD-3-Clause", "ISC", "Unicode-3.0", "Zlib",
]
```

- The default is **permissive-only and commercial-friendly**: MIT, Apache-2.0
  (including the LLVM exception), BSD-2/3-Clause, ISC, Unicode-3.0, Zlib.
  MPL/EPL (weak copyleft) and LGPL/GPL/AGPL (copyleft) are deliberately not in
  the default. Add one only as a policy decision, preferably as a per-crate
  exception; never add a copyleft license just to make CI green. Ask when the
  project owner has not stated a copyleft policy.
- Prefer a per-crate exception over a global allow entry. In the bundled
  template, add entries inside the existing `exceptions = [...]` array; do not
  also add a `[[licenses.exceptions]]` table (TOML sees one key).
- Keep `include-dev = false` and `include-build = true` (the defaults) in sync
  with `about.toml`.
- `targets` must match `about.toml`; otherwise the gate checks a different
  graph than NOTICE describes.
- Set `multiple-versions = "deny"` only after the graph is clean; start at
  `warn` and add reasoned `skip` entries.
- `wildcards = "deny"` treats a path dependency in a publishable crate as a
  wildcard unless it also declares `version`; add `version = "0.1.0"` next to
  `path` rather than relaxing the lint.

Run the gate early. In a workspace, add `--workspace` so every member is a graph
root (automatic for a virtual manifest, required when the root is a package):

```bash
cargo deny check --workspace
```

Exit code is a bitset: 1 advisories, 2 bans, 4 licenses, 8 sources. Fix the
dependency graph or the policy configuration, not the check output. Every
ignore, skip, exception, or clarification is a policy decision and needs a
reason. See
`references/cargo-deny.md` for every field, the expression rules, and fixes for
each diagnostic.

## Step 3: configure cargo-about

Start from `assets/about.toml`. The alignment table:

| Concern | `deny.toml` | `about.toml` |
| --- | --- | --- |
| License allowlist | `[licenses].allow` | `accepted` (order = preference) |
| Platforms | `[graph].targets` | `targets` |
| Dev-dependencies | `[licenses].include-dev = false` | `ignore-dev-dependencies = true` |
| Build-dependencies | `[licenses].include-build = true` | `ignore-build-dependencies = false` |
| Per-crate exception | `[[licenses.exceptions]]` | `[crate] accepted` |
| Private crates | `[licenses.private] ignore` | `private.ignore` |
| Text confidence | `confidence-threshold` | `--threshold` |

- `accepted` is the full set of licenses that may satisfy a crate. It should
  contain the same IDs as `deny.toml` `allow`, ordered by the text you prefer
  to reproduce. For `MIT OR Apache-2.0`, the first matching entry wins.
- `ignore-dev-dependencies = true` because dev-dependencies are not
  distributed. Build-dependencies stay in the graph, matching cargo-deny.
- Add `workarounds` only for crates that actually need them (`ring`, `rustls`,
  `unicode-ident`, ...).
- If a crate's license cannot be resolved, prefer an upgrade, then a
  workaround, then a `clarify` with a SHA-256. The last resort is a per-crate
  `accepted` entry.
- Mirror cargo-deny's per-crate exceptions in `[crate] accepted`, and vice
  versa.

Never remove `--fail` from the generation command to make CI pass; that hides
unresolved licenses and produces an incomplete NOTICE.

## Step 4: generate LICENSE and NOTICE per crate

Copy `scripts/rust-license-files.sh` into the project (typically
`scripts/rust-license-files.sh`). CI must call the copy in the repository, not
a path inside the skill installation.

Requirements: bash 4.4+, `cargo`, `cargo-about` 0.9+, `jq`. Install
cargo-about with the CLI feature:

```bash
cargo install --locked --features cli cargo-about --version 0.9.3
```

Then:

```bash
bash scripts/rust-license-files.sh generate
bash scripts/rust-license-files.sh check
```

What the script does, per package, without needing a template:

1. Copies the root `LICENSE*` files into the package (unless the package sets
   `license-file`).
2. Runs `cargo about generate --format json --fail` for that package's graph.
3. Renders NOTICE from the JSON, excluding first-party workspace/path crates
   (whose `package.source` is empty) and including full license texts for the
   external crates.
4. Merges the generated block below the sentinel
   `===== BEGIN GENERATED THIRD-PARTY NOTICES =====`, preserving any
   hand-written text above it.

`generate` writes; `check` regenerates into a temp directory and diffs, so it
is suitable as a CI gate. The script prints a per-package LICENSE/NOTICE
status and exits non-zero on drift or a cargo-about failure.

Verify the result:

```bash
# Every member should have LICENSE files and NOTICE
cargo metadata --no-deps --format-version 1 |
  jq -r '.packages[].manifest_path' |
  while read -r m; do dirname "$m"; done |
  while read -r d; do ls "$d"/LICENSE* "$d"/NOTICE; done

# The artifacts are actually packaged
cargo package --list -p <crate> | grep -E '(^|/)(LICENSE|NOTICE)'
```

Inspect one NOTICE: it must list external crates only, exclude dev-dependencies,
and include the license texts. See `references/workspace-artifacts.md` for the
artifact model, the script's environment variables, hand-written NOTICE merges,
and packaging checks.

## Step 5: wire CI

Keep three workflows:

- **Check** on push/PR/manual: `cargo deny check bans licenses sources` (add
  `--workspace` for a workspace whose root is a package). On pull requests it
  also runs `bash scripts/rust-license-files.sh check`, so stale artifacts
  cannot merge. Read-only token.
- **Advisories** on a schedule: `cargo deny check advisories`. New advisories
  appear without code changes, so a push-only gate is not enough.
- **Sync** on every push to the main branch (and manual/scheduled runs): run
  `generate`; if LICENSE or NOTICE differs, open or update a pull request with
  the regenerated files and leave it for human review. **Never auto-merge the
  sync PR.** The write token is used only on trusted pushes, never on
  `pull_request` or fork code.

How the two sides fit together:

- On push to `main`, the policy gate runs. If the new dependency is allowed but
  the generated artifacts are stale, the sync workflow opens a PR. The PR is the
  fix; it waits for a maintainer to review the dependency and license changes
  and merge.
- On pull requests (including the sync PR), the artifact check ensures the
  committed files match the lockfile. A PR that changes dependencies without
  regenerating fails this check.
- The sync PR created with the default `GITHUB_TOKEN` does not trigger workflows.
  If the PR must run CI, use a GitHub App token or a fine-grained PAT.
- No auto-merge, no merge queue for the sync branch. The point is a human review
  of third-party attribution changes.

Install CI tools with `taiki-e/install-action` (`tool: cargo-about@0.9.3` and
`tool: cargo-deny@0.22.1` with the current action release): it downloads
prebuilt, checksum-verified binaries, which is much faster than `cargo install`
or the Docker cargo-deny action. The official cargo-deny action remains an
alternative and bundles 0.22.2. Pin actions to full commit SHAs and use the
versions in `references/ci.md`. The complete check, advisory, and sync
workflows are in that reference.

CI rules that matter:

- Generate and check on the same OS (Ubuntu in the examples) with the same
  cargo-about version. Platform-specific dependencies change the output.
- Commit `Cargo.lock`; `--locked` is what makes the check reproducible. If the
  repository does not commit it, drop `--locked` everywhere and accept that
  artifact resolution is not pinned.
- Do not run `cargo update` inside the check job.
- The default `GITHUB_TOKEN` cannot trigger workflows on a PR it creates. Use a
  GitHub App token or a fine-grained PAT if the generated PR must run CI.
- The check workflow needs `jq`; GitHub-hosted Ubuntu runners include it. The
  generation job installs cargo-about at the pinned version.

## Workspace rules

- Enumerate every member with `cargo metadata`. Do not assume a flat
  `crates/*` layout.
- Generate for **every** crate, including unpublished internal crates, unless
  the user explicitly wants only publishable packages.
- A package with `license-file` owns its license text; the script skips copying
  the root license into it. Verify the file is packaged.
- A package whose `license` expression differs from the rest of the workspace
  is a conflict to resolve, not a copy to force.
- First-party path dependencies are excluded from NOTICE. If a path dependency
  is genuinely third-party, vendor it through a registry source or add it
  manually.
- For a repository with multiple independent workspaces, run the script once
  per workspace with `PROJECT_ROOT=<workspace>` and a per-workspace
  `about.toml`. Do not share one config across workspaces.

## Troubleshooting map

| Symptom | Likely cause |
| --- | --- |
| `cargo deny` exit 4 but MIT is allowed | Expression uses `AND`; add `Unicode-3.0` or the other branch. Exit 4 means licenses, not a generic failure. |
| License looks allowed but rejected | `WITH` exception, GNU pedantic matching, deprecated ID, or a typo. Read the full diagnostic expression. |
| `unlicensed` crate | No license field/file; upgrade, replace, or clarify with cargo-deny's hash. |
| `license-not-encountered` | Unused allow entry; trim the list or set `unused-allowed-license = "allow"`. |
| `cargo-about` cannot synthesize a license | Missing/ambiguous files; add a workaround or a SHA-256 clarify. Do not drop `--fail`. |
| NOTICE is missing a dependency | Dev-dependency excluded, platform filtered, optional feature off, or a local path dependency. |
| NOTICE lists the project itself | A template rendered local crates; use the script, which filters an empty `package.source`. |
| NOTICE differs in CI | Different OS, cargo-about version, features, targets, or lockfile. Regenerate on the CI platform. |
| `check` fails with "cannot update lock file" | A member was added without updating `Cargo.lock`; run `generate` or `cargo metadata`, commit the lockfile. |
| Push to main did not open a sync PR | No drift, workflow missing/disabled, branch guard, or missing write permissions. |
| Sync PR did not run CI | Default `GITHUB_TOKEN` limitation; use a GitHub App/PAT. |
| Windows script fails | Run under Git Bash/WSL, not PowerShell; `bash` from `WindowsApps` may be WSL with different paths. |

Detailed causes and fixes: `references/troubleshooting.md`.

## Legal boundary

This skill generates attribution artifacts; it does not provide legal advice.
License compatibility, NOTICE obligations, and the decision to accept a license
belong to the project owner. When a dependency's license is unclear, clarify the
fact (upgrade, replace, or obtain a statement), not silence the check.

## References and assets

- `references/cargo-deny.md` — every `deny.toml` field, exit codes, license
  expressions, clarifications, policy recipes, and diagnostic fixes.
- `references/cargo-about.md` — every `about.toml` field, workarounds,
  clarifications, CLI flags, JSON shape, template variables, limitations.
- `references/workspace-artifacts.md` — LICENSE/NOTICE model, per-crate
  propagation, the generation script, sentinel merge, packaging checks.
- `references/ci.md` — pinned check/advisory/regeneration workflows, caching,
  permissions, determinism, monorepos, SARIF.
- `references/troubleshooting.md` — symptom-by-symptom fixes.
- `assets/deny.toml`, `assets/about.toml` — starting configs.
- `assets/licenses/` — canonical SPDX texts for the project LICENSE.
- `assets/LICENSE-dual.txt` — dual-license pointer.
- `scripts/rust-license-files.sh` — per-crate LICENSE/NOTICE generator and
  checker.
