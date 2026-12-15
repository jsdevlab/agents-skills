# Collecting changes from git and GitHub

Changelog accuracy depends on reading the history directly. Every count and entry traces to a commit, PR, issue, or diff in the repository. This page covers how to determine the release range, the git and `gh` commands for gathering changes, repositories without Conventional Commits, merge strategies, reading the diff, contributors, and recording evidence.

## Contents

- [Determine the range](#determine-the-range)
- [Git log commands](#git-log-commands)
- [Merged PRs and issues with gh](#merged-prs-and-issues-with-gh)
- [Repositories without Conventional Commits](#repositories-without-conventional-commits)
- [Merge, squash, and rebase commits](#merge-squash-and-rebase-commits)
- [Reading the diff for context](#reading-the-diff-for-context)
- [Contributors](#contributors)
- [Recording evidence](#recording-evidence)

## Determine the range

Inspect the repository state first:

```sh
# Branch and worktree state
git status --short
git branch --show-current

# Existing changelog and manifest
ls CHANGELOG.md CHANGES.md HISTORY.md 2>/dev/null
head -40 CHANGELOG.md 2>/dev/null
cat package.json Cargo.toml pyproject.toml 2>/dev/null | grep -n -m3 -E 'version'

# Latest tag and recent tags
git describe --tags --abbrev=0 2>/dev/null
git tag --sort=-creatordate | head -20

# Commits since the latest tag
git log --oneline "$(git describe --tags --abbrev=0)..HEAD"
```

Then choose the range:

- **Unreleased changes**: latest tag to `HEAD` (`v1.2.0..HEAD`).
- **A specific release**: the two tags (`v1.2.0..v1.3.0`).
- **First release**: no tag exists. Use the full history, or ask what baseline the user wants.
- **A date cut**: `--since=2026-11-01` only when the project has no tags and the user names a date.
- **A supplied change list**: use the list as the scope; do not add repository changes the user did not supply unless asked.

Check the working tree too. Uncommitted changes are not shipped and do not belong in the changelog unless the user explicitly asks for a preview; mark a preview as not yet released. A stash never belongs in a release.

If the manifest version is ahead of the newest changelog heading, entries for that version may be missing. Report the mismatch and confirm the range before writing. If the manifest version matches a tag yet the changelog has no heading for it, flag the missing release.

## Git log commands

```sh
# One line per commit with short hash and ISO date, merge commits excluded
git log v1.2.0..HEAD --no-merges --pretty=format:'%h %ad %s' --date=short

# Subject and body, to see BREAKING CHANGE footers and references
git log v1.2.0..HEAD --no-merges --pretty=format:'=== %h %s%n%b'

# First-parent view, one entry per merged PR on merge-commit repositories
git log v1.2.0..HEAD --first-parent --pretty=format:'%h %s'

# Files touched per commit, for scope and context
git log v1.2.0..HEAD --no-merges --name-only --pretty=format:'=== %h %s'

# Diff summary for the range
git diff --stat v1.2.0..HEAD
```

- Parse Conventional Commits as `<type>(<scope>)!: <description>` with an optional body and footers. The `!` and `BREAKING CHANGE:` footer mark breaking changes.
- Scope narrows the area but is not a category. Use the type mapping in [`versioning.md`](versioning.md#mapping-commits-to-categories).
- When a subject is vague, read the files it touches with `git show --stat <sha>` and the diff itself.
- Use two-dot ranges (`v1.2.0..HEAD`) for "changes in HEAD not in v1.2.0". Three-dot ranges (`v1.2.0...HEAD`) compare from the merge base and usually do not match a release boundary.

## Merged PRs and issues with gh

Use `gh` when the repository is on GitHub (see the `gh` skill for auth and JSON handling). PR titles, labels, and bodies often carry better user-facing wording than raw commit subjects.

```sh
# Publication date of the last release, as a cutoff when tags and releases differ
gh release view v1.2.0 --json tagName,publishedAt --jq '[.tagName, .publishedAt] | @tsv'

# Merged PRs in a date window
gh pr list --state merged --search "merged:>=2026-11-01" \
  --json number,title,labels,mergedAt,author,body \
  --jq '.[] | [.number, .title, ([.labels[].name] | join(",")), .mergedAt] | @tsv'

# Commits in a compare range through the API
gh api repos/OWNER/REPO/compare/v1.2.0...HEAD \
  --jq '.commits[].commit.message'

# Context for an issue referenced by a PR (Fixes #123, Closes #123)
gh issue view 123 --json title,body,labels,state

# Issues closed in the period, to catch fixes that bypassed PR labels
gh issue list --state closed --search "closed:>=2026-11-01" \
  --json number,title,labels,closedAt
```

- Get the repository slug from `gh repo view --json nameWithOwner --jq .nameWithOwner` when constructing API paths.
- GitHub's compare API returns commits, not PR metadata; use the merged-PR query when PR titles and labels are the better source.
- Issue bodies may contain customer data, private reproduction details, or security reports. Take the symptom and wording, not private details, into public release notes.
- PR bodies often contain checkboxes, test plans, and screenshots. Extract the user-facing change, not the template boilerplate.

## Repositories without Conventional Commits

Do not assume Conventional Commits. Check the recent log with `git log --oneline -30` first.

Fallback signals, in order:

1. **PR labels**: `type: feature`, `type: bug`, `breaking-change`, `security`, or the repository's equivalents. Map labels to categories.
2. **PR titles and bodies**: imperative titles such as "Add CSV export" and template fields such as "What changed" and "Breaking changes".
3. **Linked issues**: issue labels and titles show whether the change fixes a bug or adds a capability.
4. **The diff**: new public functions, flags, endpoints, or migrations indicate the category and impact.

When the impact is ambiguous, read the diff and the linked issue. When it remains ambiguous, list the item as unclassified in the report and ask the maintainer. Never guess user impact. Do not rewrite old commit messages to fit a convention; they are evidence of what shipped.

Some repositories use the `changesets` or `release-plz` workflow, where the change description already lives in a changeset file or the release PR. Use those files as the source for entries and leave their generation to that tool.

## Merge, squash, and rebase commits

| Merge strategy | History shape | How to collect changes |
| --- | --- | --- |
| Squash merge | One commit per PR on the base branch, usually ending in `(#N)` | Use commit subjects; each is one change. Use `--no-merges`. |
| Merge commit | A merge commit plus the branch commits | Use `--no-merges` to drop merge commits, then deduplicate branch commits that belong to one PR; or use `--first-parent` to see one merge commit per PR. |
| Rebase merge | Individual commits land linear with no merge commit | Group commits that share a PR number or scope into one entry. |

- On squash-merge repositories, the PR number in the subject (`feat: add CSV export (#412)`) links the commit to the PR; use it to look up labels and the PR body.
- On merge-commit repositories, the merge commit subject is often `Merge pull request #412 from ...`; it is noise. The PR title lives in the individual commits or the PR record via `gh`.
- Avoid counting a PR and its commits as separate entries.
- Ignore release-bot commits (`chore(release): ...`, "Version Packages"), dependency-bot noise unless the project reports dependency changes, and merge-conflict cleanup commits.

## Reading the diff for context

When the commit list does not explain the user-visible change:

```sh
git show <sha> --stat
git show <sha> -- path/to/file
git diff v1.2.0..HEAD -- path/to/public-api
```

For breaking-change checks, inspect the public surface the diff changes: exported symbols, CLI argument definitions, configuration schema, OpenAPI or protobuf definitions, database migrations, and minimum runtime declarations. When the project has an API difference tool configured (`cargo-semver-checks`, `oasdiff`, `api-extractor`, `buf breaking`), run it against the two tags.

Do not cite line numbers or commit hashes in the changelog entry. Exact identifiers such as function names, flags, error codes, and versions are enough.

## Contributors

Include a Contributors section only when the project's existing format has one. Gather names from PR authors or `git shortlog -sn v1.2.0..HEAD`. Use GitHub handles, never email addresses. Exclude bots (`dependabot[bot]`, release bots) unless the project credits them. When a contributor asks to be left out, leave them out.

## Recording evidence

Report outside the changelog:

- The range used, for example `v1.2.0..HEAD`, and when it was collected.
- The commands run and their counts: number of commits and merged PRs.
- Every commit or PR dropped as noise, with the one-line reason.
- Anything that could not be verified, such as a version bump policy, an ambiguous breaking change, or a missing manifest version.

Numbers drift as new commits land; state when they were checked. Run counts against committed state (`HEAD`), not the working tree.
