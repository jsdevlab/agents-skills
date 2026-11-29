# Troubleshooting

## Contents

- [cargo-deny](#cargo-deny)
- [cargo-about](#cargo-about)
- [Artifacts and the script](#artifacts-and-the-script)
- [CI](#ci)

## cargo-deny

### CI failed with exit code 4, but the error says MIT is rejected

`cargo deny check` returns a bitset:

- 1 advisories
- 2 bans
- 4 licenses
- 8 sources

Exit code 4 means the license check failed. Do not test for exit code 1.

### A license is in `allow` but still rejected

Check the crate's full expression in the diagnostic:

- `MIT OR Apache-2.0` needs only one branch, but `MIT AND Unicode-3.0` needs
  both. Add the missing AND branch (usually `Unicode-3.0`).
- An exception is expressed as `Apache-2.0 WITH LLVM-exception`. Allowing
  `Apache-2.0` does not allow the exception form.
- GNU licenses are matched pedantically. `GPL-3.0-only` does not match
  `GPL-3.0-or-later` or the deprecated `GPL-3.0`. Detected GNU text is reported
  as `-or-later`; clarify the crate if that is wrong.
- Deprecated SPDX IDs are accepted for detection but must match the manifest
  spelling. If a crate declares `MIT/Apache-2.0`, cargo-deny no longer rewrites
  `/` to `OR`; use a clarification or upgrade the crate.
- A typo or different case in `allow` fails silently except for the
  `license-not-encountered` warning. Compare strings exactly.

Never fix this by adding a broad license you did not intend to accept. Use a
per-crate `[[licenses.exceptions]]` entry when only one crate needs it.

### `duplicate key: exceptions` when adding a per-crate exception

TOML treats `exceptions = []` and `[[licenses.exceptions]]` as the same key.
Either put the entry inside the existing array:

```toml
# Reason: replacement tracked in #123.
exceptions = [
  { crate = "option-ext", allow = ["MPL-2.0"] },
]
```

or replace the empty array with the table form:

```toml
# Reason: replacement tracked in #123.
[[licenses.exceptions]]
crate = "option-ext"
allow = ["MPL-2.0"]
```

`licenses.exceptions` has no `reason` field; an inline `reason` is rejected as an
unexpected key. Put the justification in a comment, or in a PR/issue link.

Do not leave both. The same rule applies to any array field that also has an
array-of-tables form (`bans.skip`, `advisories.ignore`).

### `unlicensed` / `no-license-field`

The crate has no usable expression and no parseable license file. Options:

1. Upgrade to a release with licensing metadata.
2. Replace the crate.
3. Add a `[[licenses.clarify]]` entry with the crate's actual expression and
   the hash cargo-deny reports. This is a deliberate exception; record why.

An unlicensed crate is not automatically a legal problem, but it is an
unresolved fact. Do not add `-A unlicensed`.

### `license-not-encountered` warnings

An entry in `allow` is unused by the graph. Remove it or set
`unused-allowed-license = "allow"` if the list is intentionally broad (for
example, a shared organization policy). In strict repositories, set it to
`deny` so dead entries are cleaned up.

### `unmatched-skip` / `unmatched-skip-root`

A `skip` or `skip-tree` entry no longer matches. Remove it or correct the
version bound. Stale skips hide future duplicate problems.

### `wildcard` on a path dependency

A path dependency in a publishable crate is a wildcard dependency unless it
also declares a `version`:

```toml
demo-core = { path = "../core", version = "0.1.0" }
```

Add the version next to `path`. `allow-wildcard-paths = true` only relaxes
private-crate and dev-dependency cases; it does not exempt a normal path
dependency in a publishable crate. This is the common first failure when adding
`wildcards = "deny"` to a workspace.

### Duplicate versions

`multiple-versions = "deny"` fails when two versions of a crate are in the
graph. Prefer updating the dependents. A temporary `skip` entry needs a version
bound and a reason; otherwise it silently becomes permanent.

`skip-tree` also skips the crate's transitive dependencies up to `depth`
(default infinite). It is a large hammer; use it only when a whole subgraph is
blocked on an upstream update.

### Yanked crate

`yanked = "deny"` fails when a locked version was yanked. Run
`cargo update -p <crate>`; if no fixed release exists, ignore the exact version
with a reason and expiry. Do not set `yanked = "allow"` globally.

### Advisory failures

- New advisory on an unchanged lockfile: the scheduled advisories job is doing
  its job. Update the crate or record a time-boxed ignore.
- `advisory-ignore-expired`: the ignore reached its expiry. Upgrade or renew
  with a fresh justification.
- `unused-ignored-advisory` warning: the advisory no longer applies; remove the
  ignore.
- Advisory DB fetch fails: the runner needs network access or a cached
  `$CARGO_HOME/advisory-dbs`. `--offline` requires a DB younger than
  `maximum-db-staleness` (default 90 days).
- `cargo-deny-action` uses an older Rust: set `rust-version` to the project's
  MSRV or a current stable version.

### Unknown git or registry source

`sources.unknown-git = "deny"` and `unknown-registry = "deny"` are strict. Add
the exact URL to `allow-git` / `allow-registry`, or use `sources.private` for an
internal host. A git source can be pinned with `required-git-spec = "tag"` or
`"rev"`.

## cargo-about

### `unable to synthesize license expression for <crate>`

`--fail` turns this into a non-zero exit. Causes:

- The crate has no `license` field and no license file.
- The license file is not recognizable within the confidence threshold.
- A multi-license file confuses detection.

Fixes, in order of preference:

1. Upgrade the crate.
2. Add a built-in workaround (`workarounds = ["ring"]`, `["rustls"]`, ...).
3. Add a per-crate `clarify` with a SHA-256 checksum of the source-of-truth file.
4. As a last resort, add an accepted per-crate license to `[crate] accepted`.

Do not remove `--fail` to make CI green; that hides unresolved licenses and
produces an incomplete NOTICE.

### `cargo install cargo-about` installs no binary

Since 0.9.0 the CLI is behind the `cli` feature:

```bash
cargo install --locked --features cli cargo-about --version 0.9.3
```

In CI, skip the compile entirely: `taiki-e/install-action` with
`tool: cargo-about@0.9.3` downloads a prebuilt, checksum-verified binary. If CI
is slow in the artifact job, this is the first thing to change.

### `cargo about clarify` says "unable to find crate source"

The crate source must already be downloaded and discoverable. Run `cargo fetch`
in a project that depends on it. If the source lives in a nonstandard
`CARGO_HOME`, or the tool still cannot find it, use the `repo` form with the
upstream URL and revision. The generated snippet contains a SHA-256; do not
paste cargo-deny's clarify hash.

### A clarification is ignored

`clarify.checksum` must be the full SHA-256 of the file contents. `start` /
`end` substrings must match exactly. If the crate is republished with different
files, the checksum stops matching by design; regenerate it.

A clarification that specifies neither `files` nor `git` is a configuration
error since 0.9.1.

### `workarounds` entry has no effect

Workarounds apply to specific crate/version ranges. If the upstream crate fixed
its packaging, the workaround may no longer match. Check the cargo-about
workarounds page for the current list.

### PowerShell output is corrupted

cargo-about detects PowerShell redirection and errors rather than writing
UTF-16. Always use `-o`:

```powershell
cargo about generate --fail -o NOTICE notice.hbs
```

### License text shows another crate's copyright

cargo-about deduplicates license texts by content. The MIT block may show the
first MIT crate's copyright line for every MIT dependency. The component list
still names every crate, version, repository, and license expression. If
per-crate copyright lines are mandatory, collect each package's own `LICENSE*`
files instead of relying on the deduplicated text. Do not silently accept this
limitation for a legal review; call it out.

## Artifacts and the script

### `jq` not found

The script uses jq to discover workspace members and to render NOTICE. Install
jq (`apt install jq`, `brew install jq`, `winget install jqlang.jq`, or the
standalone binary). On CI, `ubuntu-latest` includes it.

### `bash 4.4+ is required`

macOS ships bash 3.2. Install a current bash with Homebrew and invoke it
explicitly:

```bash
/opt/homebrew/bin/bash scripts/rust-license-files.sh check
```

On Windows, run the script from Git Bash or WSL. PowerShell cannot execute it
directly. `bash` resolved from `WindowsApps` may be WSL with a different working
directory model; use the Git for Windows bash if paths are confusing.

### `cargo metadata` failed with "cannot update the lock file because --locked was passed"

`check` mode intentionally refuses to update the lockfile. Either:

- Run `cargo metadata` / `cargo update` and commit the lockfile, or
- Run `bash scripts/rust-license-files.sh generate` (which may update the
  lockfile) and review the lockfile change.

A package added to `[workspace] members` without updating `Cargo.lock` is the
usual cause.

### `<file> declared` / `license-file is set`

The package declares `license-file` in its `Cargo.toml`. That file is its
license of record; copying the workspace license over it would be wrong. The
script verifies that the file exists. A workspace-level
`[workspace.package] license-file` is shared and packaged under its basename;
that is expected, not a per-package override.

### `license-file missing: ...`

The package declares a `license-file` path but the file is not there. Cargo
metadata reports it relative to the package root; the script resolves it before
checking. Fix the path or add the file. Generation cannot invent license text
for a package that declares a different file.

### `no LICENSE/COPYING file ... and <crate> has no license-file`

There is no project-level license file and at least one package has no
`license-file`. Either add a root LICENSE/COPYING (or a root package
`license-file`), or give every package its own `license-file`. If every package
already has one, the script proceeds with a note.

### `NOTICE not a regular file: ...`

`NOTICE` is a directory, a broken symlink, or another non-regular file. Replace
it with a regular file or a symlink to one. The script will not write through a
directory or overwrite a broken link.

### `two license files would be copied as '<name>'`

Two root license files have the same basename but different paths (for example
`LICENSE` and `legal/LICENSE`). Copying both to a member would collide. Choose
the project license files deliberately, rename the extra one, or use
`SKIP_LICENSE_COPY=1`.

### `package directory is outside PROJECT_ROOT`

A workspace member resolves outside the project root, or `PROJECT_ROOT` points
at the wrong directory. Confirm the member is intentional; the script would
otherwise copy license files outside the repository. Set `PROJECT_ROOT` to the
workspace root.

### `license-file is outside PROJECT_ROOT`

The package's license file is outside the repository. Cargo may still package
it, but it is unusual. Confirm the path and that the file is included in
`cargo package --list`.

### `license "<member>" differs from root package "<root>"`

A package declares a different license expression than the root package. This
is a warning, not a failure: mixed-license workspaces are valid. Confirm whether
it is intentional; if it is a per-package license, keep `license-file` or a
matching license expression so the artifact is clear.

### A root `LICENSE-THIRD-PARTY` / `LICENSE.vendor` is copied everywhere

The script matches `LICENSE*` at the root because those are conventional project
license names. A third-party attribution file with such a name is not the
project license. Curate the root files, rename it, or use
`SKIP_LICENSE_COPY=1` and manage the copies yourself. The script cannot know the
legal meaning of every file name.

### A custom root license name is not picked up

Set `license-file` in the root package's `Cargo.toml` (or in
`[workspace.package]` for a virtual workspace). The script reads metadata, not
file-name guesses, and will include a custom path such as `legal/TERMS.md`.
Without a declared `license-file`, name the file `LICENSE*` or `COPYING*`.

### Windows drive-letter paths or spaces in the path

The script converts cargo's `C:\...` paths to physical POSIX paths and quotes
all paths, so spaces and drive letters are supported under Git Bash. Do not
run it from PowerShell directly; use Git Bash or WSL. A path that contains a
literal tab or newline is not supported.

### A package's LICENSE was overwritten

Generation copies the root LICENSE files into every package. If a package had a
different license, that is a policy conflict, not a copy to make. Restore the
file, set `license-file` in that package, and do not pass that package to the
script (or add a per-package override). Always inspect existing license files
before the first generation run.

### NOTICE has two copies or duplicated content

The script preserves everything above the sentinel and regenerates below it.
If a NOTICE was generated by an older tool without the sentinel, the first run
appends a second block. Remove the old generated block, keep the hand-written
text, and rerun. Do not manually merge below the sentinel; it will be
overwritten.

### NOTICE is missing a dependency

Check, in order:

1. Is it a dev-dependency? `ignore-dev-dependencies = true` excludes it by
   design.
2. Is it filtered out by `targets`? It may only exist on another platform.
3. Is it a local path dependency? First-party crates are excluded; a vendored
   third-party crate with no registry source is treated as local.
4. Is it optional and not enabled by the feature set? The script defaults to
   `--all-features`; if `CARGO_ABOUT_ARGS` overrides that, optional deps may be
   absent.

### NOTICE includes crates that are not in the binary

The graph is resolved with the configured targets and features
(`--all-features` by default). Over-attribution is safe; under-attribution is
not. If the NOTICE must match a specific release build exactly, generate one
artifact per release configuration with matching `--features` / `--target` and
review the result.

### NOTICE differs between local and CI

Generate on the same OS and with the same cargo-about version as CI. Different
targets, feature flags, lockfiles, or cargo-about versions change the output.
Do not "fix" CI by copying a local file without understanding the difference.

### `check` passes with no NOTICE files

The script only checks packages it discovered. A virtual workspace with no
members, a wrong `PROJECT_ROOT`, or passing only some package dirs will skip the
rest. Run from the workspace root without arguments so `cargo metadata`
enumerates every member.

## CI

### The license-artifacts job fails on `cargo fetch --locked`

`Cargo.lock` is missing or stale. Commit it, or drop `--locked` (less
reproducible). Do not run `cargo update` inside the check job.

### The generated PR does not run CI

A PR opened with the default `GITHUB_TOKEN` does not trigger workflows. Use a
GitHub App token or a fine-grained PAT, or merge with the understanding that the
generated changes were already checked by the sync job. See `ci.md`.

### A push to main does not open a sync PR

Check, in order:

1. Is the sync workflow file present and enabled on `main`? GitHub only runs
   workflows that exist on the branch.
2. Does the job guard `github.ref == 'refs/heads/main'`? A manual run on a
   feature branch is skipped by design.
3. Are `contents: write` and `pull-requests: write` granted? Organization or
   repository default workflow permissions may be read-only.
4. Is there actually drift? Run `bash scripts/rust-license-files.sh check`
   locally; if it exits 0, `generate` has nothing to commit and no PR is opened.
5. Did `cargo fetch --locked` fail on a stale `Cargo.lock`? The sync job stops
   before generating; update the lockfile in a separate change.
6. Is the default branch named `main`? Change the trigger and the `if` guard
   together if it is `master` or something else.

### A new sync PR appears after merging the previous one

The generated output is not stable. Confirm that local and CI use the same
cargo-about version, OS, `targets`, feature flags, and committed `Cargo.lock`.
Do not run `cargo update` inside the sync job. Generate on Linux in CI; a
Windows-generated NOTICE with CRLF will not match.

If the previous PR was merged while a newer push was already queued, the newer
push can legitimately produce another sync PR. Keep `cancel-in-progress: false`
on the sync workflow and let the action update the existing branch.

### Main turns red on every dependency merge

The check workflow's `license-artifacts` job should run on `pull_request`, not
on every push to `main`; the sync workflow handles pushes by opening a PR. If
the artifact job still has `if: github.event_name != 'schedule'`, main will fail
before the sync PR can fix it. Align the conditions with `ci.md`.

### The sync PR contains unrelated files

`create-pull-request` commits the changes in the working tree. Keep `add-paths`
limited to `LICENSE`, `LICENSE-*`, and `NOTICE`, and do not run other generators
in the same job.

### The action cannot access a private git dependency

`cargo-deny-action` supports `credentials` and `ssh-key` inputs. For
cargo-about, configure the runner's git credentials (for example with
`webfactory/ssh-agent` or a git credential helper) before running the script.
Never echo a token into logs.

### Scheduled advisories fail but PRs pass

That is expected: the scheduled job is the advisory gate. Triage the new
advisory, update the affected crate or add a time-boxed ignore, and rerun. Do
not disable the schedule to silence it.
