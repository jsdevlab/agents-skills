# Changelog formats and templates

The changelog file has a fixed layout, and the other outputs are cut from the same facts. This page defines the structure, then gives copy-paste skeletons for the four outputs: a `CHANGELOG.md` file, user-facing release notes, technical release notes, and a handover summary.

## Contents

- [File layout](#file-layout)
- [Header](#header)
- [Version sections](#version-sections)
- [Categories and ordering](#categories-and-ordering)
- [Links and issue references](#links-and-issue-references)
- [Standard changelog template](#standard-changelog-template)
- [Breaking changes entries](#breaking-changes-entries)
- [User-facing release notes template](#user-facing-release-notes-template)
- [Technical release notes template](#technical-release-notes-template)
- [Handover summary](#handover-summary)
- [Monorepos and multiple packages](#monorepos-and-multiple-packages)
- [Markdown rules](#markdown-rules)

## File layout

- Use `CHANGELOG.md` at the repository root. If the project already uses `CHANGES.md` or `HISTORY.md`, keep that file name.
- Link the changelog from the README; do not copy changelog sections into the README.
- Newest version first. The file reads from top to bottom as a reverse timeline.
- One file per released artifact. A repository that publishes several independently versioned packages gets one changelog per package, next to its manifest.

Order inside the file:

1. Title and preamble.
2. `## [Unreleased]`, when the project tracks unreleased changes.
3. `## [X.Y.Z] - YYYY-MM-DD`, newest first.
4. Link reference definitions at the bottom, when the project uses them.

## Header

A new file starts with the Keep a Changelog preamble:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
```

Do not replace an existing custom header. If the existing file omits the links, leave it that way unless the user asks to modernize the file.

## Version sections

- A released version uses `## [X.Y.Z] - YYYY-MM-DD`. The date is the release date, in ISO 8601 `YYYY-MM-DD`, normally the UTC date the release was cut.
- `## [Unreleased]` collects changes that have merged but have no version yet. Set the version and the date at release time; the heading then moves above the previous release.
- Version numbers in headings omit the tag prefix. A `v1.2.0` git tag is `## [1.2.0] - 2026-11-20` in Keep a Changelog style. Follow the existing file when it includes the `v`.
- A release pulled after publication keeps its entry and adds `[YANKED]`: `## [1.0.1] - 2026-01-15 [YANKED]`. Tell users which version replaces it.
- Omit categories that have no entries. An empty `### Fixed` heading is noise.
- When the project has no unreleased section, do not add one; put the new version heading directly above the previous release.

## Categories and ordering

Use the six Keep a Changelog headings at level 3 under the version:

| Heading | Content |
| --- | --- |
| `### Added` | New user-facing capability |
| `### Changed` | Changes to existing behavior, performance, or dependency behavior |
| `### Deprecated` | Features still present and scheduled for removal |
| `### Removed` | Features, endpoints, platforms, or flags deleted in this release |
| `### Fixed` | Bug fixes |
| `### Security` | Vulnerabilities fixed or security-relevant changes |

When the release contains breaking changes, add `### Breaking Changes` above `### Added`. It is not one of the Keep a Changelog headings, but leading with breakage is the common extension and matches the rule that breaking changes lead the version. When the file has a `### Breaking Changes` section, deleting a public flag, endpoint, platform, or feature is a breaking change and is recorded there, not duplicated under `### Removed`. The `### Removed` heading is used when the file keeps only the six Keep a Changelog headings, or for a removal that is not breaking to users.

Order sections: Breaking Changes, Added, Changed, Deprecated, Removed, Fixed, Security. Order entries within a section by user impact, highest first.

Do not rename the standard headings to "Enhancements", "Bugfixes", "New Features", or "Improvements" when the file uses the standard set. Keep a project-specific heading such as `### Documentation` or `### Dependencies` only when the existing file already uses it consistently. Existing heading case (Title Case "### Added" vs sentence case "### Added features") stays as the file has it.

## Links and issue references

- **Version links.** Keep a Changelog links each version heading to a comparison or tag URL using reference definitions at the bottom:

  ```markdown
  [Unreleased]: https://github.com/OWNER/REPO/compare/v2.1.0...HEAD
  [2.1.0]: https://github.com/OWNER/REPO/compare/v2.0.0...v2.1.0
  [2.0.0]: https://github.com/OWNER/REPO/releases/tag/v2.0.0
  ```

  Match the repository's tag prefix in the URLs. When a new version is added, add its link definition and update the `[Unreleased]` comparison target.
- **Issue and PR references.** Follow the file's existing pattern. Common forms are a trailing `(#412)` or a markdown link. GitHub auto-links `#412` in the same repository.
- **Commit hashes.** Do not put raw commit hashes in user-facing entries or release notes. A hash may appear in technical release notes only when the project's existing format includes it.
- **Relative paths.** Link repository files with relative paths (`docs/migration-2.1.md`). Use absolute URLs only for external resources.

## Standard changelog template

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.0] - 2026-11-20

### Breaking Changes

- **`--legacy-export` is removed; use `--format csv`.** The flag has been a
  no-op since 2.0. Scripts that still pass it fail with
  `unknown option '--legacy-export'`. Replace it as shown in the
  [migration guide](docs/migration-2.1.md).
- **Internet Explorer 11 is no longer supported.** The 2.1 bundle requires a
  browser with native ES modules (#389).

### Added

- **CSV export works for tables over 10 MB.** The export menu streams rows to
  disk instead of buffering the whole table, so large tables no longer fail
  with `ERR_STREAM_WRITE_AFTER_END` (#412).
- **Dark mode follows the system preference.** Settings > Appearance adds a
  "System" option that switches themes with the operating system (#398).

### Changed

- **Search returns results in about half the time for large workspaces.**
  Queries above 100k rows dropped from 1.8 s to 0.9 s on the reference dataset
  with the new `workspace_id` index (#405).

### Deprecated

- **Legacy API v1 is deprecated and will be removed in 3.0.0.** Migrate to API
  v2; the endpoint mapping is in [docs/api-migration.md](docs/api-migration.md)
  (#421).

### Fixed

- **Login no longer times out on slow connections.** Sessions opened over
  connections slower than 30 kbit/s expired before the token refresh finished.
  The refresh now starts 60 seconds before expiry (#402).

### Security

- **Dependencies updated to patch CVE-2026-12345.** `lodash` 4.17.20 is
  replaced by 4.17.21 (#433).

## [2.0.0] - 2026-09-01

### Added

- Initial v2 release.

[Unreleased]: https://github.com/OWNER/REPO/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/OWNER/REPO/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/OWNER/REPO/releases/tag/v2.0.0
```

## Breaking changes entries

A breaking entry names the affected surface, the required action, and the migration guide. Put it at the top of the version, above the standard categories.

```markdown
### Breaking Changes

- **`POST /v2/events` now requires `event_type`.** Requests that omit the field
  return `422`. Add `event_type` from the table in
  [docs/api-migration.md](docs/api-migration.md#event-type) before upgrading.

- **Node.js 20 is no longer supported.** Version 2.1 requires Node.js 22 or
  newer. Upgrade the runtime before installing the package.
```

A removal of anything users depend on is breaking. When the file has a `### Breaking Changes` section, put the removal there with the replacement and migration action and do not repeat it under `### Removed`. When the file uses only the six Keep a Changelog headings, put it under `### Removed` and mark the removal as breaking in the entry text.

## User-facing release notes template

Release notes are the audience-facing cut of the changelog. They keep what changed, who it affects, and what to do, in plain language.

```markdown
# What's new in 2.1

Version 2.1 adds CSV export for large tables, a system dark mode, and faster
search. Check the upgrade steps before updating.

## Highlights

- **Export large tables to CSV.** Tables over 10 MB now export in one click
  from the Actions menu.
- **Dark mode follows your operating system.** Open Settings > Appearance and
  choose "System".
- **Search is about twice as fast on large workspaces.**

## Important changes

- **Legacy API v1 is deprecated and will be removed in 3.0.** See the
  [migration guide](link) for the replacement endpoints.
- **The `--legacy-export` flag is removed.** If a script passes it, switch to
  `--format csv`.
- **Internet Explorer 11 is no longer supported.**

## Bug fixes

- Login no longer times out on slow connections.
- The export button responds on mobile devices again.

## Known issues

- Dark mode does not apply inside embedded iframes.

## Upgrade steps

1. Replace `--legacy-export` with `--format csv`.
2. Move API v1 calls to API v2 before version 3.0.
```

Emoji section markers are optional. Use them only when the project's existing release notes already use them; never introduce emoji as the only signal for a category. When the notes cover a release with no new features, drop the Highlights heading and keep only the sections that apply.

## Technical release notes template

Use the technical template when the audience is engineers integrating with the software or operators deploying it. Tables are appropriate here because readers compare rows across properties such as ID, severity, and PR.

```markdown
# Release v2.1.0

**Release date**: 2026-11-20
**Version type**: Minor
**Breaking changes**: Yes (2)

## Summary

Version 2.1 removes `--legacy-export`, adds streaming CSV export, and halves
search latency on large workspaces.

## Breaking changes

| Change | Affected surface | Required action |
| --- | --- | --- |
| `--legacy-export` removed | CLI | Replace with `--format csv` |
| `event_type` required | `POST /v2/events` | Add the field from the migration guide |

## Features

| ID | Description | PR |
| --- | --- | --- |
| FEAT-123 | CSV export for tables over 10 MB | #412 |
| FEAT-124 | System-preference dark mode | #398 |

## Fixes

| ID | Description | Severity | PR |
| --- | --- | --- | --- |
| BUG-789 | Login timeout on slow connections | High | #402 |
| BUG-790 | Mobile export button unresponsive | Medium | #410 |

## Dependencies updated

| Package | From | To | Reason |
| --- | --- | --- | --- |
| lodash | 4.17.20 | 4.17.21 | Security patch |

## Migration guide

See [docs/migration-2.1.md](docs/migration-2.1.md). Standard workspaces need
no action beyond replacing the removed CLI flag.

## Known issues

- Dark mode does not apply to embedded iframes.

## Contributors

@developer1, @developer2
```

Omit columns and tables the project does not track, such as issue IDs or severity. Do not invent IDs, severities, or contributor handles to fill a table.

## Handover summary

Use this skeleton when the user asks for a summary to hand finished work to a reviewer or operator. The section rules are in [`writing.md`](writing.md#handover-summary).

```markdown
## Why this work exists

The checkout retried failed card charges, so duplicate charges appeared in
customer statements.

## What shipped

- `checkout` acquires an idempotency key per attempt (#418).
- Retries reuse the original key and return the stored result (#419).

## Where to point the review

- Whether reusing a key for 24 hours matches the payment provider's window.
- The migration in `db/migrations/20261120_idempotency.sql`.

## Verification status

- `cargo test`: 214 passed, 0 failed (run 2026-11-20 on `9f3a2c1`).
- `npm run test:e2e`: 18 passed (run 2026-11-20 against staging).
- Not checked: refund path against the live provider sandbox.

## Caveats and mistakes

- The first migration draft dropped the old index; reverted before review.

## Residual risks and what not to do

- Do not deploy the worker before the migration finishes.

## State and what is owed

- Merged to `main`; not deployed.
- Operations must run the migration before the deployment.
- If the worker deploys first, every request returns 500 until the column exists.
```

## Monorepos and multiple packages

Choose the layout the repository already uses; do not introduce a second one.

| Layout | When | How entries are written |
| --- | --- | --- |
| One `CHANGELOG.md` per package, next to its manifest | Packages are versioned and released independently | Each package owns its versions and entries; the package name is implicit |
| One root `CHANGELOG.md` with a section per package | Packages are released together or share a version | Group entries under a package heading or prefix them with the package name in code spans |
| One root `CHANGELOG.md`, one version timeline | The repository ships one product with internal packages | Normal Keep a Changelog file; mention the affected subsystem in the entry |

- A change to a shared package can be user-visible in a dependent package. Add entries where users will look for them; do not copy the same entry into files that do not change.
- In a shared changelog, name the package in the entry when a reader cannot tell from the wording: "**`@acme/api` accepts pagination cursors up to 4 KB.**"
- Preserve the existing versioning strategy: fixed group, independent versions, or lockstep. Do not bump unrelated packages in the same release.

## Markdown rules

- Keep heading levels sequential: `#` file title, `##` version, `###` category. Do not skip levels.
- Use fenced code blocks with language tags when an entry includes a short before/after snippet. Keep the snippet to what the reader needs to migrate or try the change.
- Wrap lines the way the file wraps. Keep a Changelog samples wrap near 80 columns; some repositories write one line per entry. Match the file.
- Use code spans for identifiers, flags, environment variables, error strings, file paths, and version numbers of dependencies.
- No emoji as category markers, no exclamation marks, no badge walls.
- Test that the file renders on GitHub: headings, nested lists, tables, relative links, and anchors.
