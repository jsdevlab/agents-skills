# Publishing, automation, and CI checks

A changelog lives in version control; release notes are published on a forge; CI can keep both honest. This page covers GitHub Releases, `.github/release.yml` generated notes, `gh release` commands, changelog automation tools, CI checks, adjacent skills, and the failure modes of automated output.

## Contents

- [GitHub Releases](#github-releases)
- [Auto-generated release notes](#auto-generated-release-notes)
- [Publishing with gh release](#publishing-with-gh-release)
- [Changelog automation tools](#changelog-automation-tools)
- [CI checks for changelogs](#ci-checks-for-changelogs)
- [Adjacent skills](#adjacent-skills)
- [Automation pitfalls](#automation-pitfalls)

## GitHub Releases

A GitHub release attaches a title, notes, assets, and flags (draft, prerelease, latest) to a git tag. Creating a release does not edit `CHANGELOG.md`. Keep the repository changelog as the source of truth and copy the matching version section into the release body, or write release notes first and derive the changelog entry from the same facts.

- Use `--draft` while editing notes. Publishing a non-draft release is visible to users and should be confirmed unless the user already authorized the publish.
- Mark prereleases with `--prerelease`; do not let GitHub mark them as latest.
- Use `--verify-tag` when the tag must already exist remotely.
- Attach binaries and archives after the draft exists with `gh release upload`.

## Auto-generated release notes

GitHub can generate release notes from merged PRs since the previous release. Configure the categories in `.github/release.yml`:

```yaml
# .github/release.yml
changelog:
  exclude:
    labels:
      - ignore-for-release
      - skip-changelog
    authors:
      - octocat
  categories:
    - title: Breaking changes
      labels:
        - breaking-change
        - semver-major
    - title: Features
      labels:
        - type: feature
        - enhancement
    - title: Bug fixes
      labels:
        - type: bug
        - bug
    - title: Other changes
      labels:
        - "*"
```

- Categories are evaluated in order; a PR goes to the first matching category.
- `"*"` is the catch-all for PRs that matched no earlier category. Put it last, or unmatched PRs are left out of the generated notes.
- `exclude.labels` and `exclude.authors` remove PRs before categorization. Per-category `exclude` also exists.
- The labels here must exist in the repository's label taxonomy. Keep them in sync with the `github-labels` skill.
- `.github/release.yml` applies only to GitHub-generated notes. It has no effect on hand-written notes, git-cliff, release-please, or semantic-release output.
- GitHub starts from the previous release tag; pass `--notes-start-tag <tag>` to override the baseline. Check the generated body before publishing, especially after a prerelease.
- Generated notes list merged PRs only. Direct commits to the default branch and unlabeled PRs without the catch-all category are missing.

## Publishing with gh release

```sh
# Draft with hand-written notes, tag must already exist on the remote
gh release create v1.2.0 --draft --title "v1.2.0" --verify-tag --notes-file release-notes-1.2.0.md

# Draft from GitHub-generated notes, overriding the previous tag
gh release create v1.2.0 --draft --generate-notes --notes-start-tag v1.1.0

# Edit notes or promote a draft
gh release edit v1.2.0 --notes-file release-notes-1.2.0.md
gh release edit v1.2.0 --draft=false

# Verify what was published
gh release view v1.2.0 --json tagName,isDraft,isPrerelease,publishedAt,body
```

- Pick one source for the body: `--notes-file`, `--notes`, or `--generate-notes`. Do not pass `--generate-notes` and `--notes-file` together.
- `gh release create` creates the tag from the default branch when it does not exist; pass `--target` or `--verify-tag` when the tag must point elsewhere. Push the tag first in most workflows.
- `--notes-file -` reads the body from standard input, useful for extracting a version section from `CHANGELOG.md`.
- Publishing is outward-facing: confirm before running a non-draft release command unless the user asked for it.

## Changelog automation tools

| Tool | Ecosystem | Model | Use when |
| --- | --- | --- | --- |
| Conventional Changelog / commit-and-tag-version | JavaScript | Reads Conventional Commits, bumps version, writes changelog, creates tag | Small npm packages with strict commit history |
| semantic-release | JavaScript, plugins for other ecosystems | Fully automated version, changelog, tag, and publish from CI on every qualifying commit | Team wants zero manual releases and enforces Conventional Commits |
| release-please | Multi-language, GitHub Action or CLI | Opens a release PR that updates version and changelog from commits; merging publishes | Release PR review with generated entries |
| git-cliff | Any git repository (Rust binary) | Configurable templates (Tera) generate changelog text from commits and tags | Custom formats, monorepos, used by release-plz |
| changesets | JavaScript monorepos | Per-change changeset files merged into a version PR | npm monorepos; use the `changesets` skill |
| release-plz | Rust | Release PRs, changelogs via git-cliff, `cargo-semver-checks`, `cargo publish` | Rust crates and workspaces; use the `release-plz` skill |

Rules for working with a generator:

- Automation produces a draft. Review the prose before publishing; raw commit subjects are rarely good user-facing entries.
- Do not hand-edit a changelog or version file that the tool owns in its normal flow (for example a Changesets `CHANGELOG.md`). Edit the inputs instead: commit or PR titles, changeset descriptions, git-cliff templates, or the release PR draft.
- Never regenerate a published version. If the generator produced a wrong entry, fix the wording in the release PR or append a correction; do not rewrite the historical file.
- If commit messages are poor, improve them at the source (commit and PR titles) rather than repeatedly editing generated output. The `git-workflow` skill governs commit message format.
- If the project already has a release workflow, follow it rather than writing generated files by hand.

## CI checks for changelogs

Useful checks, ordered by value:

1. **Require a changelog entry on user-facing PRs.** Check that `CHANGELOG.md` is touched, and exempt internal changes with a `skip-changelog` label.
2. **Version consistency.** Fail when the manifest version has no matching changelog heading.
3. **Markdown lint and link check.** Validate rendering and broken links with markdownlint and lychee.
4. **Breaking-change guard.** When a PR carries a breaking-change label, require a `### Breaking Changes` entry or a migration note.

A compact workflow for the first check:

```yaml
name: changelog

on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]

permissions:
  contents: read
  pull-requests: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
      - name: Require a changelog entry unless skipped
        env:
          LABELS: ${{ toJSON(github.event.pull_request.labels.*.name) }}
          BASE_REF: ${{ github.base_ref }}
        run: |
          if [[ "$LABELS" == *'"skip-changelog"'* ]]; then
            echo "skipped by skip-changelog label"
            exit 0
          fi
          git fetch origin "$BASE_REF" --depth=1
          if git diff --name-only "origin/$BASE_REF...HEAD" | grep -q '^CHANGELOG\.md$'; then
            echo "CHANGELOG.md updated"
          else
            echo "Add a CHANGELOG.md entry or apply the skip-changelog label."
            exit 1
          fi
```

- The example only checks that the file was touched, not that the entry is accurate. Pair it with review or with a format check.
- Keep event data in environment variables, never interpolated directly into `run:` scripts.
- Pin third-party actions to a full commit SHA and grant least-privilege permissions, following the repository's CI policy.
- A version consistency check for npm-style manifests:

  ```sh
  version=$(node -p "require('./package.json').version")
  grep -q "^## \[$version\]" CHANGELOG.md || {
    echo "CHANGELOG.md has no heading for $version"
    exit 1
  }
  ```

  Adjust the heading pattern when the project uses link references without brackets or includes the tag prefix.

## Adjacent skills

| Task | Skill |
| --- | --- |
| Writing commit messages, branches, PRs | `git-workflow` |
| npm Changesets workflow in `.changeset/` | `changesets` |
| Rust release-plz release PRs and changelogs | `release-plz` |
| `gh` CLI auth, JSON output, releases, issues, PRs | `gh` |
| README edits that link to the changelog | `readme` |
| Label taxonomy used by `.github/release.yml` | `github-labels` |

## Automation pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| Generated notes miss direct commits | Generated notes list merged PRs only | Route changes through PRs or add entries manually |
| A PR lands in "Other changes" | The label is missing or the category list does not match | Add the label to the taxonomy; keep `"*"` last |
| `.github/release.yml` changes do nothing | Notes are written by hand or another tool | Use `--generate-notes`, or configure the generator that actually produces notes |
| Duplicate entries after switching tools | New tool regenerated a range already published | Set the generator baseline to the last published tag; never regenerate published versions |
| Entries are raw commit subjects | No editorial pass | Review and rewrite before publishing; improve PR titles at the source |
| Version links point to 404 | Tag prefix mismatch (`v` vs no `v`) | Match the repository's tag format in link definitions and compare URLs |
| Prerelease changes repeated in the stable release | The stable notes were generated from the prerelease range | Pass `--notes-start-tag` with the last stable tag and edit the draft |
| Release exists without notes | Tag pushed and release created without `--notes-file` or `--generate-notes` | Edit with `gh release edit --notes-file` |
