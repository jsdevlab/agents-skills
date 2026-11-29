# cargo-deny reference

Targets cargo-deny 0.22.x (config schema and CLI). Verify with
`cargo deny --version`.

## Contents

- [Commands and exit codes](#commands-and-exit-codes)
- [Configuration layout](#configuration-layout)
- [graph](#graph)
- [advisories](#advisories)
- [bans](#bans)
- [sources](#sources)
- [licenses](#licenses)
- [License expressions](#license-expressions)
- [Clarifications](#clarifications)
- [Policy recipes](#policy-recipes)
- [Diagnostics and fixes](#diagnostics-and-fixes)
- [Output formats and SARIF](#output-formats-and-sarif)

## Commands and exit codes

```bash
cargo deny check                       # all checks
cargo deny check bans licenses sources # subset
cargo deny check advisories
cargo deny --workspace check           # every workspace member as a graph root
cargo deny check --format json
cargo deny check --format sarif
cargo deny list                        # inventory: crate -> licenses
cargo deny list --format json --layout crate
cargo deny fetch                       # prefetch advisory DBs
cargo deny init                        # write a fully commented template
```

`--workspace` is automatic when the manifest is a virtual workspace manifest.
When the workspace root is itself a package, cargo-deny otherwise uses only the
root package as the graph root; pass `--workspace` to include the other members.

- `check` exit code is a bitset of the checks that failed:
  - advisories `0x1`
  - bans `0x2`
  - licenses `0x4`
  - sources `0x8`
- `0` means every requested check passed. Do not test `== 1`; test `!= 0`.
- Human output goes to stderr; JSON/SARIF go to stdout.
- `0.22.1` made the exit code identical across output formats.
- `cargo deny list` exits 0 even when licenses are unknown; use `check licenses`
  as the gate.

## Configuration layout

Default path: `<cwd>/deny.toml`; override with `--config`. Since 0.21, cargo-deny
also looks in `.config/deny.toml` (and related `.config` locations).
`--config` relative paths are resolved against the current working directory,
not the manifest directory.

Lint fields accept `deny`, `warn`, or `allow`.

## graph

```toml
[graph]
targets = ["x86_64-unknown-linux-gnu", "x86_64-pc-windows-msvc"]
all-features = true
# no-default-features = false
# features = ["extra"]
# exclude = ["some-crate"]
```

- `targets`: when non-empty, crates reachable only through non-matching `cfg()`
  platform dependencies are pruned. Empty means all targets.
- Keep `targets` identical to cargo-about's `targets`; otherwise the gate and the
  generated NOTICE describe different dependency graphs.
- `all-features` / `no-default-features`: feature resolution for the graph.
- `exclude`: PackageSpecs pruned from the graph. This also prunes their
  dependencies, so use it deliberately. `--exclude-dev`,
  `--exclude-unpublished`, `--workspace`, and `--locked` are CLI equivalents for
  graph construction.

## advisories

```toml
[advisories]
db-urls = ["https://github.com/RustSec/advisory-db"]
# db-path = "$CARGO_HOME/advisory-dbs"
yanked = "deny"
unmaintained = "workspace"
unsound = "workspace"
ignore = [
  "RUSTSEC-0000-0000",
  { id = "RUSTSEC-0000-0001", reason = "not reachable", expiry = "2026-12-31" },
  { crate = "old-crate@0.1.1", reason = "no patched release yet" },
]
unused-ignored-advisory = "warn"
# ignore-expiry = "P90D"
```

Version notes:

- `version` is no longer used. `vulnerability`, `notice`, and
  `severity-threshold` were removed; every vulnerability advisory is an error.
- `unsound` was added in 0.19.0. `unmaintained` defaults to `workspace` since
  0.22.0.
- `ignore` entries can be advisory IDs, crate PackageSpecs, or objects with
  `reason`, `expiry`, and `allow`.
- `expiry` accepts an RFC3339 duration (`P30D`) relative to the advisory's
  publish date or an absolute `YYYY-MM-DD`. After expiry the ignore stops
  working and `advisory-ignore-expired` is emitted.
- `patched = "warn"` (default) warns when an ignored advisory has a semver
  compatible patch.
- `unused-ignored-advisory`: `warn` (default), `allow`, or `deny`. Set `deny` in
  strict repositories so stale ignores are removed.
- `maximum-db-staleness` (default `P90D`) only applies when fetching is disabled
  (`--offline` or `--disable-fetch`).
- Advisory checks need network access unless the DB is cached or `--offline` is
  used with a fresh enough DB.

## bans

```toml
[bans]
multiple-versions = "warn"   # deny for a strict graph
wildcards = "deny"
allow = []
deny = [
  { crate = "openssl", use-instead = "rustls" },
  { crate = "some-crate", reason = "CVE-...; replace in #123" },
]
skip = [
  { crate = "windows-sys@0.52.0", reason = "used by crate-x; update PR #42" },
]
skip-tree = [
  { crate = "windows-sys<=0.52", depth = 2, reason = "transitive Windows stack" },
]
```

- `multiple-versions`: duplicate crate versions.
- `wildcards`: `*` version requirements. `allow-wildcard-paths` relaxes this for
  path/git dependencies and dev-dependencies.
- `deny` entries can set `wrappers` (allow only direct dependents listed),
  `deny-multiple-versions`, `reason`, and `use-instead`.
- `allow` is deny-by-default for every crate not listed; use only for a strict
  allowlist. `allow-workspace = true` keeps workspace members allowed.
- `skip` / `skip-tree` entries should carry a reason and a version bound; stale
  entries produce `unmatched-skip` warnings. `skip-tree` is a very large hammer.
- `workspace-dependencies` lint (0.22): `duplicates`, `unused`, and
  `include-path-dependencies`.
- `build` lint (0.22): `allow-build-scripts`, `executables`, `interpreted`,
  `script-extensions`, `enable-builtin-globs`. This raises awareness of native
  executables and scripts; it is not malware detection.

## sources

```toml
[sources]
unknown-registry = "deny"
unknown-git = "deny"
allow-registry = ["https://github.com/rust-lang/crates.io-index"]
allow-git = ["https://github.com/your-org/your-fork"]
private = ["https://internal.example.com"]
required-git-spec = "tag"   # any, branch, tag, rev
[sources.allow-org]
github = ["your-org"]
```

- `allow-registry` defaults to crates.io when omitted. An empty list denies all
  registries.
- `allow-git` matches exact URLs (a trailing `.git` is stripped). `private`
  matches a host plus path prefix for internal git servers.
- `required-git-spec` forces pinned `branch`, `tag`, or `rev` for git sources.
- `unused-allowed-source` / `unused-allowed-org` default to `warn`.

## licenses

```toml
[licenses]
include-dev = false
include-build = true
confidence-threshold = 0.9
unused-allowed-license = "warn"
unused-license-exception = "warn"
allow = [
  "MIT",
  "Apache-2.0",
  "Apache-2.0 WITH LLVM-exception",
  "BSD-2-Clause",
  "BSD-3-Clause",
  "ISC",
  "Unicode-3.0",
  "Zlib",
]
exceptions = [
  { crate = "some-crate", allow = ["MPL-2.0"] },
]

[licenses.private]
ignore = true
registries = ["internal"]
ignore-sources = ["https://internal.example.com/index"]
```

- `allow` is the complete allowlist. Any license not listed is rejected. For
  `MIT OR Apache-2.0`, satisfying either branch is enough. For
  `MIT AND Unicode-3.0`, both must be allowed.
- `exceptions` adds licenses for specific PackageSpecs. Prefer this over a
  global allow entry. TOML cannot combine `exceptions = [...]` with
  `[[licenses.exceptions]]`; use one spelling or the other.
- `private.ignore = true` skips license expressions for unpublished workspace
  crates. `registries` and `ignore-sources` extend that to private registries.
- `unused-allowed-license` warns when an allow entry is not used. In strict
  repositories set `deny` and remove dead entries.
- `include-dev` defaults to false because dev-dependencies are not distributed.
  `include-build` defaults to true because build scripts can affect artifacts.
  Mirror both in `about.toml`.
- A separate `deny.exceptions.toml` (or `.deny.exceptions.toml` /
  `.cargo/deny.exceptions.toml`) can hold project-local exceptions; only the
  `exceptions` field is read.

## License expressions

The expression source precedence is:

1. A matching `[[licenses.clarify]]` entry.
2. The crate's `Cargo.toml` `license` field.
3. `license-file` plus every `LICENSE*` file, joined with `AND`.

Consequences:

- A crate with both `LICENSE-MIT` and `LICENSE-APACHE` and no `license` field is
  treated as `MIT AND Apache-2.0`, requiring both to be allowed.
- A crate whose manifest says `MIT` but whose files contain Apache text is
  trusted as `MIT`; cargo-deny does not cross-check.
- GNU licenses are compared pedantically since 0.18.4. `GPL-3.0-only` does not
  match `GPL-3.0-or-later` or the deprecated `GPL-3.0`. Detected GNU text is
  reported as the `-or-later` variant; clarify if that is wrong.
- `LicenseRef-...` identifiers are allowed for custom licenses.

## Clarifications

Use a clarification only when a crate's licensing is genuinely ambiguous or
unpackaged. It is pinned to the exact license file contents:

```toml
[[licenses.clarify]]
crate = "some-crate"
expression = "MIT AND ISC"
license-files = [
  { path = "LICENSE", hash = 0xbd0eed23 },
]
```

- `hash` is cargo-deny's opaque hash, not a SHA-256. It is emitted in the
  unlicensed diagnostic when cargo-deny can determine the file. Copy it from
  that output; do not reuse cargo-about's checksum.
- If the file changes, the clarification stops matching and the crate is checked
  normally.
- A clarification accepts a custom `LicenseRef-` expression when no SPDX ID fits.

## Policy recipes

**Default: permissive, commercial-friendly.** This is the bundled baseline and
the right starting point for most applications and libraries:

```toml
allow = ["MIT", "Apache-2.0", "Apache-2.0 WITH LLVM-exception",
         "BSD-2-Clause", "BSD-3-Clause", "ISC", "Unicode-3.0", "Zlib"]
```

It contains no copyleft: MPL/EPL are weak copyleft and LGPL/GPL/AGPL are
copyleft. They are not implied by "open source" and are not in the default.

**Opt-in: weak copyleft.** If the project has explicitly decided that
file-level copyleft is acceptable, add MPL/EPL:

```toml
allow = [..., "MPL-2.0", "EPL-2.0"]
```

Prefer a per-crate exception over widening the global list:

```toml
exceptions = [
  # Reason: only MPL dependency; replacement tracked in #123.
  { crate = "some-crate", allow = ["MPL-2.0"] },
]
```

**Strong copyleft.** GPL/AGPL projects add the exact `GPL-*` / `AGPL-*`
identifiers (and every variant they rely on) explicitly. Never add a copyleft
license just to make CI green; it changes the distribution obligations of the
whole product. Escalate to the maintainer.

**Other permissive licenses** (Unicode-DFS-2016, BSL-1.0, MIT-0, CC0-1.0,
Unlicense) can be added individually when a dependency needs them. They are
commercial-friendly but not part of the default list, so the allowlist stays
small and deliberate. `Unicode-DFS-2016` is the older Unicode license used by
older `unicode-ident` releases; add it only if such a release is in the graph.

## Diagnostics and fixes

| Diagnostic | Meaning | Fix |
| --- | --- | --- |
| `rejected` | No allowed license satisfies the expression | Add the license to `allow` only if policy permits; otherwise replace the dependency. For a single crate use `exceptions`. |
| `unlicensed` | No usable expression or license file | Upgrade the crate, add a verified `clarify`, or replace it. |
| `no-license-field` | Manifest has no `license` / `license-file` | Same as above; do not ignore silently. |
| `license-not-encountered` | Allow entry unused | Remove it, or set `unused-allowed-license = "allow"` if the list is intentionally broad. |
| `unmatched-skip` | `skip` / `skip-tree` entry does not match | Remove or adjust the version bound. |
| `duplicate` | Multiple versions of a crate | Update dependents, or add a reasoned `skip`. |
| `wildcard` | `*` version requirement | Pin a range; use `allow-wildcard-paths` only for path/git dev deps. |
| `unknown-registry` / `unknown-git` | Source not allowlisted | Add the exact source, or remove the dependency. |
| `yanked` | Locked version was yanked | `cargo update -p crate`; ignore only with a reason and expiry. |
| `advisory` | RUSTSEC advisory | Upgrade; otherwise ignore with `reason` and `expiry`. |
| `advisory-not-detected` / `advisory-withdrawn` | Ignored advisory not in the graph, or withdrawn from the database | Remove the ignore. |
| `advisory-ignore-expired` | Ignore expired | Upgrade or renew the ignore with a new justification. |
| `unmaintained` | Unmaintained crate | Replace, or ignore with a reason; scope is configurable. |

Do not add `-A all`, `allow = ["*"]`, or an empty `[licenses]` to make CI pass.
A policy change is a maintainer decision.

## Output formats and SARIF

```bash
cargo deny check --format json > deny.json
cargo deny check --format sarif > deny.sarif
```

- `--format json` emits one JSON document per advisory database for advisories;
  other checks emit their own structures. The exit code is still the bitset.
- `--format sarif` is experimental. It can be uploaded with
  `github/codeql-action/upload-sarif` when the workflow has
  `security-events: write`. The `cargo-deny-action` is a Docker action; if you
  need SARIF, install a pinned cargo-deny binary and run the CLI directly so the
  file is on the runner.
- `--audit-compatible-output` only applies to JSON advisories output and is
  intended for migrations from cargo-audit.
