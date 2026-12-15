# Versioning and change classification

A changelog entry says what changed. The version number says how risky the upgrade is. This page covers Semantic Versioning, choosing the bump, mapping commits and PRs to changelog categories, detecting breaking changes, `0.x` versions, deprecations, prereleases, and version strings.

## Contents

- [SemVer rules](#semver-rules)
- [Choosing the bump](#choosing-the-bump)
- [Mapping commits to categories](#mapping-commits-to-categories)
- [Detecting breaking changes](#detecting-breaking-changes)
- [Zero-major versions](#zero-major-versions)
- [Deprecation policy](#deprecation-policy)
- [Prereleases](#prereleases)
- [Yanked releases](#yanked-releases)
- [No releasable changes](#no-releasable-changes)
- [Version strings and tags](#version-strings-and-tags)

## SemVer rules

[Semantic Versioning 2.0.0](https://semver.org/) defines `MAJOR.MINOR.PATCH`:

- **MAJOR** for incompatible API changes.
- **MINOR** for backward-compatible functionality.
- **PATCH** for backward-compatible bug fixes.

A prerelease suffix (`1.2.0-rc.1`) has lower precedence than the associated normal version. Build metadata (`1.2.0+build.5`) is ignored for precedence. "API" in SemVer means the public surface: exported functions and types, CLI flags and output, configuration keys, environment variables, HTTP endpoints and payloads, file formats, and required runtime versions.

The bump is a property of the release, not of a single commit. A release containing a breaking change and five fixes is a MAJOR release.

## Choosing the bump

Apply the highest applicable rule:

| Release contains | Bump | Example |
| --- | --- | --- |
| Any breaking change | MAJOR | `1.4.2` to `2.0.0` |
| No breaking change, at least one new capability | MINOR | `1.4.2` to `1.5.0` |
| Only fixes, behavior adjustments, security patches, or deprecation announcements | PATCH | `1.4.2` to `1.4.3` |
| Only internal changes (CI, tests, refactors with no observable effect) | No release | Keep in `[Unreleased]` or drop from the changelog |

When the range is already on a prerelease (`2.0.0-rc.2`), the next prerelease is `2.0.0-rc.3`, and the stable release is `2.0.0`. Do not skip from `1.9.3` to `2.0.0` for a feature release without a reason.

If the bump is uncertain, do not pick a version silently. Draft the entries under `[Unreleased]`, state the required bump and the evidence, and let the maintainer confirm. Never change manifest versions as a side effect of updating a changelog unless the user asked for the release bump.

## Mapping commits to categories

When the repository uses [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), the type most often maps to a changelog category and a bump. Repositories vary; when existing history disagrees with this table, follow the repository.

| Commit signal | Changelog section | Typical bump | Include in changelog |
| --- | --- | --- | --- |
| `feat` | Added | MINOR | Yes |
| `fix` | Fixed | PATCH | Yes |
| `perf` | Changed | PATCH | Yes, with the measured result when available |
| `refactor` | Changed | None or PATCH | Only when it changes user-visible behavior or the public API |
| `revert` | Changed or Fixed | Depends on what was restored | Yes; describe the restored behavior |
| `deprecate` | Deprecated | MINOR | Yes, with the removal date or release and replacement |
| `remove`, or deletion of public surface | Breaking Changes (or Removed when there is no Breaking section) | MAJOR | Yes, always |
| `security`, or a fix with a security label | Security | PATCH | Yes, always |
| `docs` | Changed or a project Documentation section | None | Only when user-facing docs ship with the release and the file already tracks docs |
| `style` | None | None | No |
| `test` | None | None | No |
| `build`, `ci`, `chore` | None | None | No, unless it changes distributed artifacts or the minimum runtime |
| `!` after the type or scope, or `BREAKING CHANGE:` footer | Breaking Changes | MAJOR | Yes, always |

Notes:

- The commit `scope` can group entries or name the affected area, but it is not a changelog category. Do not create a category per scope.
- The `feat` / `fix` split describes conventional types, not impact. A large user-visible fix still belongs in Fixed; a trivial new flag still belongs in Added.
- A breaking change can come from any type. A `refactor!` that renames a public function is MAJOR just like `feat!`.
- Some repositories do not use Conventional Commits. Classify from PR labels, PR titles, linked issues, and the diff; see [`sources.md`](sources.md#repositories-without-conventional-commits).

## Detecting breaking changes

Check every signal before deciding the bump:

- **Commit syntax**: a `!` before the colon (`feat(api)!: remove v1`) or a `BREAKING CHANGE:` / `BREAKING-CHANGE:` footer in the commit body.
- **PR labels**: `breaking-change`, `semver-major`, `type: breaking`, or the repository's equivalent.
- **Public API diff**: removed or renamed exports, changed parameter or return types, changed defaults, changed serialized field names or formats, changed error codes. Use tooling where the project has it: `cargo-semver-checks` for Rust libraries, `api-extractor` for TypeScript declarations, `oasdiff` for OpenAPI, `buf breaking` for Protobuf.
- **Removed surface**: a deleted CLI flag, command, config key, environment variable, endpoint, platform, or supported runtime version.
- **Raised floor**: a higher minimum runtime, OS, browser, database, or language version.
- **Changed defaults**: behavior that existing users rely on, even when the API signature is unchanged.
- **Upgrade procedure**: a mandatory data or schema migration or manual step.

When a signal is ambiguous, treat the change as breaking and ask the author. Never downgrade a suspected breaking change to Changed to avoid a major bump. Do not rely on commit messages alone when the diff is available to check.

## Zero-major versions

Under `1.0.0`, SemVer allows anything to change in a MINOR release. Projects differ in practice:

- Some treat a `0.x` MINOR bump as the breaking release (`0.4.0` to `0.5.0`).
- Some treat `0.x` PATCH bumps as breaking.
- Some keep `0.x` until they commit to a stable public API.

Do not invent the policy. Read the project's existing changelog bumps and any `README` or `CONTRIBUTING` statement. If no policy is documented, follow what earlier releases did, state the assumption in the report, and do not promote `0.x` to `1.0.0` without a maintainer decision. Breaking changes under `0.x` still lead the version and still state the migration action.

## Deprecation policy

A deprecation is an announcement, not a removal. Each Deprecated entry states:

1. What is deprecated (the exact endpoint, flag, function, config key, or platform).
2. The planned removal date or release.
3. The replacement and migration path.

Rules:

- Announce at least one MINOR release before removal unless maintainers say otherwise.
- Keep the deprecated surface working until the removal release.
- The removal ships as a breaking change (MAJOR) and follows the rules in [`format.md`](format.md#breaking-changes-entries).
- When the removal ships, keep the original Deprecated entry in the older release. Do not delete or edit it.
- If a removal date slips, add a new Deprecated entry recording the new date; do not rewrite the old one.

## Prereleases

- Heading versions include the full prerelease identifier: `## [2.0.0-rc.1] - 2026-11-10`.
- Decide the baseline and state it in the report: a prerelease entry normally lists changes since the last stable release (or since the previous prerelease if the project documents that instead).
- Avoid carrying prerelease-only entries into the final release as duplicates. The stable release entry lists the changes from the previous stable version; when a prerelease lists the same changes, keep the wording consistent so the final release reads as the complete record.
- Do not mark a prerelease as the latest stable release on GitHub; mark it as a prerelease.

## Yanked releases

A release with a critical defect can be yanked. Keep its entry and add `[YANKED]` to the heading, matching Keep a Changelog 1.1.0:

```markdown
## [1.0.1] - 2026-01-15 [YANKED]
```

Tell users which version replaces it and what to do if they already upgraded. Never delete the entry; history stays intact.

## No releasable changes

When the range has no user-relevant change, do not create a version heading and do not cut an empty release. Internal-only changes stay out of the changelog. Dependency or tooling changes are user-relevant when they change distributed artifacts, runtime requirements, or security posture; otherwise they stay out.

A release that contains only a reverted change is not a release. Leave `[Unreleased]` empty or absent.

## Version strings and tags

- **Tag prefix**: match the existing tags. Many repositories use `v1.2.0`; others use `1.2.0`. The comparison URLs in link definitions must use the same prefix as the tags.
- **Heading**: Keep a Changelog examples omit the `v`; follow the file when it already includes one.
- **Manifest sync**: the version in the manifest (`package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod` modules, etc.) must match the newest changelog version. When they disagree, report the mismatch and check which one is current; do not silently rewrite either.
- **Release titles**: release notes typically use the version or `vX.Y.Z`; match the project's existing GitHub release titles when one exists.
