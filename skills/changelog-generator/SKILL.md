---
name: changelog-generator
description: >-
  Use this skill to generate or update a CHANGELOG.md, release notes, and release handover summaries from git commits, merged pull requests, diffs, tags, or a plain list of changes. Covers Keep a Changelog structure, Conventional Commits classification, SemVer bump decisions, breaking-change and deprecation entries, user-facing release notes versus engineering changelogs, known issues and deferred work, and append-only history. Trigger it when the user mentions changelog, CHANGELOG.md, release notes, what's new, what shipped, or asks to turn commits or a PR list into a release entry. Chinese cues — 变更日志, 更新日志, 发布说明, 发版说明, 版本变更, 本次更新, 生成 changelog, 写 release notes. Skip Changesets or `.changeset/` workflows (use the `changesets` skill), release-plz configuration (use the `release-plz` skill), commit message authoring (use the `git-workflow` skill), and README writing (use the `readme` skill).
---

# Changelog generator

A changelog records what shipped, not what the code currently looks like. It is historical and append-only: published entries are never rewritten, only appended. The same facts serve two audiences. A `CHANGELOG.md` speaks to engineers and operators upgrading the software; release notes speak to users of the product. Both come from one fact list and must not contradict each other.

The default format is [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) with [Semantic Versioning 2.0.0](https://semver.org/) and [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) categories. When the repository already has a `CHANGELOG.md`, its conventions win: match its section names, date style, version prefix, and link style instead of reformatting history.

## When to invoke, and not

Invoke after a meaningful change ships (a feature, a fix of real size, a deprecation, a removal), when writing release notes, or when summarizing what shipped across commits, PRs, or a release range. Do not add entries for trivial edits (roughly three changed files or three commits) or for changes that were reverted before release.

## Workflow

1. **Inspect the repository first.** Read the existing `CHANGELOG.md`, manifests for the current version, release tags, commit conventions, PR labels, and `.github/release.yml` if present. Note whether tags are prefixed (`v1.2.0` vs `1.2.0`) and whether versions use link references. Follow what exists.
2. **Fix the scope.** Identify the commit range: unreleased changes since the latest tag, a specific version, or the changes the user supplied. Commands for both git-only and GitHub-backed repositories are in [`references/sources.md`](references/sources.md). If the range is ambiguous and would change the result, ask; otherwise assume the latest tag to `HEAD` and report the range used.
3. **Collect the change set.** Prefer merged PRs on squash-merge repositories and the commit log elsewhere. Read linked issues for user-visible symptoms, and inspect the diff when a commit subject does not explain the impact.
4. **Filter noise.** Drop merge commits, version bumps, release housekeeping, CI-only, test-only, and style-only changes, and trivial edits. Never drop breaking changes, security fixes, deprecations, or removals. The full commit-type mapping is in [`references/versioning.md`](references/versioning.md).
5. **Classify each change.** Assign exactly one standard category: Added, Changed, Deprecated, Removed, Fixed, or Security. Changes that break existing usage go in a leading **Breaking changes** section, never buried inside a category.
6. **Decide the version bump.** Breaking changes take MAJOR, new features MINOR, fixes PATCH. On `0.x` versions follow the project's policy and state it. When the bump is uncertain, leave the section as `[Unreleased]`, say which bump is required and why, and do not invent a version.
7. **Write the entries.** Use the entry anatomy in [`references/writing.md`](references/writing.md): a bold lead stating the outcome, then the cause and the fix, with exact identifiers inline in code spans. Lead with user-visible impact, not implementation detail. Present tense, active voice, one claim per sentence, no marketing language. A Fixed entry explains the failure mode, not the diff.
8. **Lead with breaking changes and removals.** Each breaking entry names the affected surface, the required migration action, and links the migration guide when one exists. Each Deprecated entry states the removal date or release and the replacement. Record removals, not only additions.
9. **Deduplicate and group.** Collapse commits that shipped one change into one entry. Never repeat an entry already present in a published version. Order versions newest first and entries by user impact.
10. **State what is not done.** Add Known issues, Deferred items, and Deliberate omissions using the honesty conventions in [`references/writing.md`](references/writing.md#honesty-conventions). Never mark anything implemented, deployed, or verified unless that exact action was completed and checked.
11. **Update the file append-only.** Add a new dated `## [X.Y.Z] - YYYY-MM-DD` section above the previous release, or add to `## [Unreleased]`. Never edit, reorder, or delete a published entry; a correction is a new entry. Use ISO dates.
12. **Produce release notes when asked.** Release notes are the audience-facing cut of the same facts: what changed, who it affects, what to do about it. Use the templates in [`references/format.md`](references/format.md); they must agree with the changelog. Publish with `gh release create --notes-file`; see [`references/tooling.md`](references/tooling.md).
13. **Validate and report.** Run the checklist at the end of this file. Report the range used, the version or bump decided, entries dropped as noise, and anything that could not be verified.

## Entry shape

Each entry opens with a bold lead stating the user-visible outcome, followed by the cause and the fix. Exact names stay inline in code spans.

```markdown
- **Reference-to-video requests route correctly.** The resolver recognized only
  three operation kinds, so requests with reference media fell back to
  image-to-video. A `hasReferenceMedia()` check now selects the
  reference-to-video branch first.
```

A Fixed entry describes the failure mode the user saw:

```markdown
- **CSV export works for files over 10 MB.** Exports above the old 10 MB buffer
  failed with `ERR_STREAM_WRITE_AFTER_END`. The writer now streams to disk
  instead of buffering the whole file.
```

Weak entries name a change without an outcome or a symptom: "Fixed the export button", "various fixes", "performance improvements". Replace them with the concrete result and, where one exists, the number.

## Categories

| Section | Use for | Required detail |
| --- | --- | --- |
| Breaking changes | Anything that requires existing users to change code, configuration, data, or workflow | Affected surface, migration action, link to the migration guide |
| Added | New user-facing capability | What the user can now do and where |
| Changed | Changes to existing behavior, performance, or dependencies that alter behavior | Previous behavior when the change is not additive |
| Deprecated | Features still present but scheduled for removal | Removal date or release and the replacement |
| Removed | Features, endpoints, platforms, or flags deleted in this release | What disappears and the replacement |
| Fixed | Bug fixes | Failure mode and the fixed outcome |
| Security | Vulnerabilities fixed or security-relevant changes | CVE or advisory when public; no exploit details before disclosure |

Use the Keep a Changelog names. Do not invent synonyms such as "Enhancements" or "Bugfixes" when the file uses the standard set. Keep a project-specific section (for example "Documentation" or "Dependencies") only when the existing file already uses it consistently.

## Honesty conventions

Three entry types keep a changelog citable and stop the same omissions from being relitigated:

- **Known issues**: problems surfaced but not fixed in this release, named as such.
- **Deferred items**: work still owed, such as a deploy needed to activate a key or a migration scheduled for the next release.
- **Deliberate omissions**: what was intentionally left out, described by category and reason, so it is not mistaken for an oversight.

Never state that work is implemented, deployed, or verified unless that action was completed and checked. Distinguish implemented (in the repository), deployed (live), and externally verified (checked in the target system). "Verified" always names what was checked.

## Release notes versus changelog

| | Changelog | Release notes |
| --- | --- | --- |
| Audience | Engineers and operators upgrading the software | Users of the product |
| Home | `CHANGELOG.md` in the repository | GitHub/GitLab release, announcement, email |
| Content | Every user-relevant change, categorized and dated | The subset users need: what changed, who it affects, what to do |
| Voice | Terse, factual entries | Plain language, outcomes and actions |

Both are derived from the same fact list in one pass. Neither may contradict the other.

## Handover summary

When the user asks for a summary to hand finished work to a reviewer or operator, cover these sections in order: why the work exists; what shipped; where to point the review (the decisions a reviewer must understand); verification status with exact commands and their results, never a bare checkmark; honest caveats and mistakes; residual risks and what not to do; state and what is owed (merged-not-pushed, migrations, ordered steps with the consequence of wrong ordering). A skeleton is in [`references/format.md`](references/format.md#handover-summary) and the rules are in [`references/writing.md`](references/writing.md#handover-summary).

## Quality gate

- [ ] Every commit or PR in the range is accounted for: included, merged into another entry, or explicitly dropped as noise.
- [ ] No published entry was edited, reordered, or deleted.
- [ ] Versions follow SemVer and match the manifest, tag, and CI expectation.
- [ ] Draft sections for an unreleased version are under `[Unreleased]` or use a dated heading with an ISO `YYYY-MM-DD` date; newest first.
- [ ] Breaking changes lead their section and state the migration action.
- [ ] Every Deprecated entry names the removal date or release and the replacement.
- [ ] Entries lead with user-visible impact; no vague entries, hype words, or raw commit hashes in user-facing text.
- [ ] No entry is duplicated within or across versions.
- [ ] Release notes and changelog state the same facts and do not contradict each other.
- [ ] Known issues, deferred items, and deliberate omissions are labeled; implemented, deployed, and verified are not conflated.
- [ ] Markdown renders on GitHub: sequential headings, valid links, code spans for identifiers.

## Reference map

| Task | Read |
| --- | --- |
| File header, version sections, category order, link references, standard / user-facing / technical templates, monorepo layout | [`references/format.md`](references/format.md) |
| Entry anatomy, voice, words to avoid, breaking and deprecation wording, honesty conventions, handover summary | [`references/writing.md`](references/writing.md) |
| SemVer bump rules, Conventional Commits mapping, breaking-change detection, `0.x`, prereleases, yanked releases | [`references/versioning.md`](references/versioning.md) |
| Git ranges, merged PR and issue queries with `gh`, repositories without Conventional Commits, squash and merge commits, contributors | [`references/sources.md`](references/sources.md) |
| GitHub Releases and generated notes, `.github/release.yml`, git-cliff / release-please / semantic-release, CI checks, adjacent skills | [`references/tooling.md`](references/tooling.md) |

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Published history was rewritten | Entries edited in place | Restore them and append a correction or a new version; history is immutable. |
| User-visible fixes are missing | Only `feat` commits were recorded | Include all user-relevant types; filter only internal noise. |
| Users cannot tell what to do | Breaking change buried inside Changed | Put it in the leading Breaking changes section with the migration action. |
| Same change appears in two versions | Log generated from full history with no range | Scope to the release range since the previous tag. |
| Entry is a pasted commit subject | No rewrite for impact | Rewrite as bold outcome, cause, and fix. |
| Version bump is wrong | A breaking change was treated as Changed | Detect breaking changes from `!`, the `BREAKING CHANGE:` footer, PR labels, and API diffs. |
| Release notes contradict the changelog | Two separate passes or later independent edits | Derive both from one fact list and diff them before publishing. |
| Changelog claims work is deployed or verified | Status assumed from the merge | Verify it or downgrade to implemented and mark the rest deferred. |
| Dates are unsorted or ambiguous | Local date format; entries appended at the bottom | ISO `YYYY-MM-DD`; newest version at the top. |
| Removals are absent | Only additions were tracked | Add Removed entries and give every Deprecated entry a removal date. |

## Official links

- Keep a Changelog 1.1.0: <https://keepachangelog.com/en/1.1.0/>
- Semantic Versioning 2.0.0: <https://semver.org/>
- Conventional Commits 1.0.0: <https://www.conventionalcommits.org/en/v1.0.0/>
- GitHub release notes: <https://docs.github.com/en/repositories/releasing-projects-on-github>
- Automatically generated release notes: <https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes>
- `gh release create`: <https://cli.github.com/manual/gh_release_create>
- git-cliff: <https://git-cliff.org/>
- release-please: <https://github.com/googleapis/release-please>
- semantic-release: <https://github.com/semantic-release/semantic-release>
- Changesets: <https://github.com/changesets/changesets>
- GNU changelog conventions: <https://www.gnu.org/prep/standards/html_node/Change-Logs.html>
