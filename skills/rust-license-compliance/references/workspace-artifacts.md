# LICENSE and NOTICE artifacts

## Contents

- [Artifact model](#artifact-model)
- [Create the project LICENSE](#create-the-project-license)
- [Per-crate propagation](#per-crate-propagation)
- [Generate NOTICE](#generate-notice)
- [The generation script](#the-generation-script)
- [Existing NOTICE files](#existing-notice-files)
- [Packaging checks](#packaging-checks)
- [Multiple workspaces](#multiple-workspaces)
- [Legal notes](#legal-notes)

## Artifact model

| File | Covers | Generated from |
| --- | --- | --- |
| `LICENSE` (or `LICENSE-MIT` + `LICENSE-APACHE`) | Your own code | The project's chosen SPDX license |
| `NOTICE` | Third-party crates | `cargo about generate --format json` plus the bundled renderer |
| `deny.toml` / `about.toml` | Policy and attribution configuration | Maintainer decisions |

Do not put the project's own license into NOTICE, and do not put third-party
license texts into LICENSE. Keeping them separate makes the project's licensing
unambiguous and makes NOTICE reproducible from `Cargo.lock`.

In a workspace, every package gets its own LICENSE and NOTICE because
`cargo package` / `cargo publish` packages each crate independently. A root
license file alone is not included in a member's `.crate` archive.

## Create the project LICENSE

First establish two facts, asking the user when they are not recorded:

1. **SPDX license ID** — from `Cargo.toml` `[package].license` or
   `[workspace.package].license`.
2. **Copyright holder and year** — from an existing LICENSE, `authors`, the
   organization, or the user. Never invent these.

If a root `LICENSE` / `LICENSE-*` / `COPYING*` already exists, treat it as the
source of truth. Do not overwrite it to match a template.

If the repository intentionally licenses each package separately and every
package declares its own `license-file`, a root project LICENSE can be absent;
the script proceeds with a note. Otherwise create a root LICENSE (or declare a
root package / workspace `license-file`) so every package has text to carry.

Bundled canonical texts (SPDX License List): `assets/licenses/` contains
Apache-2.0, MIT, BSD-2-Clause, BSD-3-Clause, ISC, and MPL-2.0.

Fill the placeholders:

| License | Placeholder |
| --- | --- |
| MIT | `<year>`, `<copyright holders>` |
| Apache-2.0 | `[yyyy]`, `[name of copyright owner]` in the appendix |
| BSD-2-Clause / BSD-3-Clause | `<year>`, `<owner>` |
| ISC | `<year>`, `<owner>` |
| MPL-2.0 | none |

For a single license, place the full text in `LICENSE`.

For `MIT OR Apache-2.0` (the common Rust dual license), create:

- `LICENSE-MIT` — MIT text
- `LICENSE-APACHE` — Apache-2.0 text
- `LICENSE` — the dual-license pointer in `assets/LICENSE-dual.txt`

For any other SPDX ID, fetch the canonical text from the SPDX License List
(`https://spdx.org/licenses/<ID>.json` or the
`spdx/license-list-data` text directory) or ask the user to supply it. Do not
hand-write license text.

## Per-crate propagation

`cargo package` includes files in the crate directory. It does not reach up to
the workspace root. Copy the project license files into every package:

```text
LICENSE-MIT
LICENSE-APACHE
LICENSE
crates/core/
crates/core/LICENSE-MIT
crates/core/LICENSE-APACHE
crates/core/LICENSE
```

The script does this automatically. It reads the actual package metadata rather
than assuming one root license:

- Root `LICENSE*` / `COPYING*` files, including symlinks and case variants.
- A root package's or workspace-level `license-file`, even a custom name such
  as `legal/TERMS.md`. Cargo reports the path relative to the package root; the
  script resolves it before comparing.
- Each member's `license-file`. A package that declares one keeps it: Cargo
  packages that file (a workspace-level file is packaged under its basename), so
  the script does not copy root files over it. It verifies that the file exists.
- It warns when a member's `license` differs from the root package's. The
  warning is advisory; a mixed-license workspace can be valid, but the agent
  should confirm it rather than silently copy the wrong text.

If there is no project-level license file and every selected package declares
its own `license-file`, the script proceeds with a note. If any package lacks
one, it stops: there is nothing to package for that crate.

Cargo's `include` / `exclude` lists can accidentally omit the license files.
Verify with:

```bash
cargo package --list -p <crate> | grep -Ei 'license|notice|copying|terms'
```

## Generate NOTICE

NOTICE is generated per package from that package's dependency graph, not from
the whole workspace. A library's attribution obligations are its own
dependencies; a binary's NOTICE includes the transitive graph of the binary,
including external dependencies reached through workspace path dependencies.
Local workspace crates themselves are first-party and are filtered out.

The bundled renderer includes:

- A generated header and the package name.
- A sorted component list: crate name, version, license expression, repository.
- A `LICENSE TEXTS` section with each distinct license text, listing the
  external crates it applies to.
- A statement when the package has no third-party dependencies.

Filtering rules:

- `package.source == null` → workspace/path crate → excluded from the list and
  from `used_by`.
- `ignore-dev-dependencies = true` → dev-dependencies absent.
- `ignore-build-dependencies = false` → build-dependencies present.
- `targets` filters platform-only dependencies.

If a path dependency is genuinely third-party (for example a vendored fork that
is not part of the project), cargo-about treats it as local. Add it manually to
NOTICE or vendor it through a registry-source replacement so it has a registry
source.

## The generation script

`scripts/rust-license-files.sh` is self-contained and is meant to be copied into
the project (typically `scripts/`). CI must call the copy in the repository, not
a path inside the skill installation.

```bash
bash scripts/rust-license-files.sh generate
bash scripts/rust-license-files.sh check
```

What it does:

1. Reads `cargo metadata --no-deps` for the real package list, publish flags,
   `license` expressions, and `license-file` paths.
2. Finds root `LICENSE*` / `COPYING*` files (including symlinks and case
   variants), plus a root package or workspace-level `license-file` with a
   custom name.
3. Enumerates the selected members (all metadata packages, or the package
   directories passed as arguments) and resolves their metadata by directory.
4. Copies the root license files into each member that does not use
   `license-file`; verifies member `license-file` paths instead of overwriting
   them.
5. Runs `cargo about generate --format json --fail` for each member.
6. Renders `NOTICE` from the JSON, filtering first-party crates.
7. Merges the generated block below the sentinel so hand-written notices above
   it survive.

Behavior worth knowing:

- `generate` may update `Cargo.lock` for new workspace members before it runs
  the per-member generation with `--locked`; it prints a note when the lockfile
  changed.
- `check` never updates the lockfile. It requires a committed `Cargo.lock`,
  passes `--locked`, and fails when the lockfile is stale or the artifacts
  differ.
- Missing or non-regular `license-file` / `NOTICE` paths are reported as
  failures; they are not silently overwritten.
- Two license files that would be copied under the same basename are a hard
  error: choose the project license files deliberately.
- Windows drive-letter paths and paths with spaces are normalized to physical
  POSIX paths before comparison.
- Default extra cargo-about args are `--all-features`, matching the recommended
  `deny.toml`. Set `CARGO_ABOUT_ARGS=` (empty) or `CARGO_ABOUT_ARGS=--locked`
  to change that. Do not pass `--fail` or `-o`; the script owns them.
- Temporary output goes under `target/rust-license-artifacts.<pid>` and is
  removed on exit.
- Exit code is `0` when everything is up to date, `1` on drift or a generation
  failure, `2` on a usage/config error.

Repository-specific choices:

- Preserve an existing LICENSE and the hand-written part of NOTICE. Do not let
  the sample config replace the repository's actual license files.
- Files such as `LICENSE-THIRD-PARTY` or `LICENSE.vendor` match the root glob but
  are not the project license. Curate the root files, or use
  `SKIP_LICENSE_COPY=1` and manage the license copies yourself.
- A per-package `license-file` is an override. Do not copy the root license
  over it; verify it is included with `cargo package --list`.
- In a mixed-license workspace, confirm each exception with the maintainers.
  The script's mismatch warning is not a policy decision.
- For multiple independent workspaces, run the script once per `PROJECT_ROOT`
  with that workspace's `about.toml` and license files.

Environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PROJECT_ROOT` | git root, else cwd | Repository root |
| `PROJECT_NAME` | crate name | Override the NOTICE header |
| `CARGO_ABOUT` | `cargo-about` | Binary path |
| `CARGO_ABOUT_ARGS` | `--all-features` | Extra `generate` args |
| `ABOUT_CONFIG` | `<root>/about.toml` | Config path |
| `NOTICE_JQ` | built-in | Custom jq renderer |
| `LICENSE_STAGE_DIR` | `<root>/target` | Temp parent |
| `SKIP_LICENSE_COPY` | unset | `1` = only manage NOTICE |

Requirements: bash 4.4+, `cargo`, `cargo-about` 0.9+, `jq`. In CI, install
cargo-about with `taiki-e/install-action` (`tool: cargo-about@0.9.3`) instead
of `cargo install`. On Windows, run the script from Git Bash or WSL; PowerShell
cannot run it directly.

## Existing NOTICE files

Apache-2.0 projects often already have a hand-written `NOTICE`. The script never
replaces the whole file. It preserves everything above this sentinel:

```text
===== BEGIN GENERATED THIRD-PARTY NOTICES =====
```

and regenerates everything below it. On the first run, a hand-written NOTICE is
kept and the generated block is appended. On later runs, only the block below
the sentinel changes.

Guidelines:

- Put project-specific notices, upstream attribution, and any text required by
  an Apache-2.0 NOTICE above the sentinel.
- Do not edit below the sentinel; the next generation overwrites it.
- If a package should not have a generated NOTICE at all, remove it from the
  member list or do not run the script for that package.
- If a NOTICE has no sentinel and no generated block, the first `check` fails by
  design; run `generate` once and review the merged result.

Some projects prefer a separate `THIRD-PARTY-NOTICES` file and a short NOTICE
that references it. That is a valid layout, but the script and the skill's CI
examples assume `NOTICE`; adapt the output path if the project uses another
name, and update the CI `add-paths` accordingly.

## Packaging checks

For every published crate:

```bash
cargo package --list -p <crate> | grep -E '(^|/)LICENSE|NOTICE'
cargo package -p <crate> --no-verify
```

- `license` or `license-file` must be present in `Cargo.toml`.
- `LICENSE*` and `NOTICE` must actually be in the package list.
- If the crate has a `NOTICE`, Apache-2.0 distributions must propagate the
  required notices; the generated third-party block is additive to that.
- Regenerate artifacts on the same OS and with the same cargo-about version that
  CI uses. Different platforms can resolve different target-specific
  dependencies.

## Multiple workspaces

The script manages one workspace rooted at `PROJECT_ROOT`. For a repository
with several independent workspaces:

```bash
PROJECT_ROOT=services/api bash scripts/rust-license-files.sh generate
PROJECT_ROOT=services/worker bash scripts/rust-license-files.sh generate
```

Each workspace needs its own `about.toml`, license files, and `target` directory.
Do not point one workspace's script at another workspace's config.

For a workspace with a mix of publishable and internal crates, generate for all
of them by default (the requirement is every crate). If an internal crate should
not carry artifacts, pass only the publishable package directories explicitly.

## Legal notes

This skill generates attribution artifacts; it does not provide legal advice.
License compatibility, NOTICE obligations, and the decision to accept a license
belong to the project owner. When a dependency's license is ambiguous, the
correct action is to clarify the fact (upgrade, replace, or obtain a written
statement), not to silence the check.
