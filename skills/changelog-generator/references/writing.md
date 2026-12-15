# Writing changelog entries

The entry is the unit of a changelog. A reader scans a list of bold leads to decide which entries matter to them. Each entry states what changed for the reader, why the previous behavior failed or fell short, and what they can do now. This page covers entry anatomy, voice, words to avoid, honesty conventions, and the handover summary.

## Contents

- [Audience and document types](#audience-and-document-types)
- [Entry anatomy](#entry-anatomy)
- [Fixed entries](#fixed-entries)
- [Added and Changed entries](#added-and-changed-entries)
- [Breaking changes entries](#breaking-changes-entries)
- [Deprecated and Removed entries](#deprecated-and-removed-entries)
- [Security entries](#security-entries)
- [Voice and mechanics](#voice-and-mechanics)
- [Words to avoid](#words-to-avoid)
- [Duplicate and related changes](#duplicate-and-related-changes)
- [Honesty conventions](#honesty-conventions)
- [Handover summary](#handover-summary)
- [Before and after](#before-and-after)

## Audience and document types

A changelog is historical. It records what shipped between two versions, not what the code currently does. That rule settles most editing questions: an accepted entry is a fact about a past release and is never rewritten; a correction is a new entry.

Three outputs share one fact list and differ in audience:

| Output | Audience | What it answers |
| --- | --- | --- |
| `CHANGELOG.md` entry | Engineers and operators upgrading the software | What changed, in which category, with the identifiers needed to act |
| Release notes | Users of the product | What changed, who it affects, what to do about it |
| Handover summary | Reviewer or operator taking over the work | Why it exists, what shipped, what was verified, what is still owed |

Do not let one drift from the others. When an entry is edited after the ticket was written, update the release notes in the same pass.

## Entry anatomy

An entry has three parts:

1. **Bold lead** stating the user-visible outcome, ending with a period inside the bold.
2. **Cause**: what failed, what was missing, or what the old behavior was.
3. **Fix**: what changed, with exact names inline in code spans.

```markdown
- **Reference-to-video requests route correctly.** The resolver recognized only
  three operation kinds, so requests with reference media fell back to
  image-to-video. A `hasReferenceMedia()` check now selects the
  reference-to-video branch first.
```

The bold lead is what a reader triages on. It carries the impact, so a reader can skip entries that do not affect them. Inline code spans let a reader search the codebase for the exact symbol, flag, or error string.

The bold-lead form is a document-type exception to the general rule against heading-style bullets. It applies to changelog outcomes and to the named Known issues, Deferred items, and Deliberate omissions categories. Do not use repeated `**Label:** text` bullets elsewhere.

A multi-commit feature gets one entry. Link the PR or issue once at the end, using the file's convention.

## Fixed entries

A Fixed entry explains the failure mode, not the diff. Name what the user saw, including the exact error string when there is one, then the fixed outcome.

```markdown
- **CSV export works for files over 10 MB.** Exports above the old 10 MB buffer
  failed with `ERR_STREAM_WRITE_AFTER_END`. The writer now streams to disk
  instead of buffering the whole file.
```

Avoid:

- "Fixed a bug in export." No symptom, no outcome.
- "Refactored the export writer to use streams." Describes the diff, not the failure.
- "Fixed export (#412)." The reader cannot tell whether it affects them.

When a fix affects only a narrow setup, say so in the cause: "Sessions opened over connections slower than 30 kbit/s expired before the token refresh finished."

## Added and Changed entries

**Added** names the capability and where to reach it: a menu path, flag, command, setting, or endpoint.

```markdown
- **Dark mode follows the system preference.** Settings > Appearance adds a
  "System" option that switches themes with the operating system (#398).
```

**Changed** states the old behavior when the change is not purely additive, and gives a number when one exists.

```markdown
- **Search returns results in about half the time for large workspaces.**
  Queries above 100k rows dropped from 1.8 s to 0.9 s on the reference dataset
  with the new `workspace_id` index (#405).
```

A number must be measurable and attributable. "50% faster on the reference dataset" is a claim a reader can check; "blazing fast" is not. When no measurement exists, state the mechanism instead: "Large tables no longer buffer in memory."

Do not list an internal refactor as Added. It belongs in Changed only when users can observe a different behavior or public API.

## Breaking changes entries

A breaking entry tells the reader four things: what breaks, who is affected, what action is required, and where the migration guide lives. Put it in the leading `### Breaking Changes` section, not inside `### Changed`.

```markdown
- **`POST /v2/events` now requires `event_type`.** Requests that omit the field
  return `422`. Add `event_type` from the table in
  [docs/api-migration.md](docs/api-migration.md#event-type) before upgrading.
```

- Name the affected surface: endpoint, CLI flag, config key, public function, data format, platform, or minimum runtime.
- State the action as a verb: "Replace", "Add", "Run", "Upgrade", "Migrate". "This change may affect integrations" is not an action.
- Link the migration guide when one exists. If none exists, include the minimal before/after in the entry.
- Do not bury the break under "Improved" or "Changed". If the project has no `### Breaking Changes` heading, use `### Removed` or `### Changed` and mark the entry as breaking in its lead.
- When unsure whether a change breaks someone, treat it as breaking and ask the author.

## Deprecated and Removed entries

A **Deprecated** entry marks a feature that still works but is scheduled for removal. It states what is deprecated, the removal date or release, and the replacement or migration path.

```markdown
- **Legacy API v1 is deprecated and will be removed in 3.0.0.** Migrate to API
  v2; the endpoint mapping is in [docs/api-migration.md](docs/api-migration.md)
  (#421).
```

A **Removed** entry states what disappeared and what replaces it. Removing something users depend on is breaking. When the file has a `### Breaking Changes` section, put the removal there with the migration action and do not duplicate it under `### Removed`. When the file uses only the six Keep a Changelog headings, put it under `### Removed` and open the lead with the replacement or breakage.

```markdown
- **Internet Explorer 11 is no longer supported.** The 2.1 bundle requires a
  browser with native ES modules (#389).
```

Never delete the older Deprecated entry when the removal ships. The history shows when the deprecation was announced and when the removal happened.

## Security entries

A Security entry names the vulnerability class, the affected versions or surfaces, the fixed version, and the reader's action. Link a CVE or advisory when it is public. Do not publish exploit steps, proof-of-concept payloads, or unpatched details before coordinated disclosure. Do not invent a CVE identifier; when no CVE exists, describe the issue by class.

```markdown
- **Dependencies updated to patch CVE-2026-12345.** `lodash` 4.17.20 is
  replaced by 4.17.21 (#433).
- **Session cookies are rejected after logout.** A revoked session token
  remained valid for up to 15 minutes. Upgrading to 2.1.1 invalidates revoked
  tokens immediately.
```

A security fix goes in Security, not also in Fixed. Pick the category that carries the most important signal.

## Voice and mechanics

- **Present tense, active voice, named actor.** "The resolver recognizes three operation kinds", not "three operation kinds are recognized". Name the code, command, or component that acts.
- **One claim per sentence.** Average around 20 words and keep any sentence under roughly 35 words. Split conditional claims into the sentence that carries them rather than tacking them on.
- **Front-load the outcome.** The bold lead carries the result; the cause and fix follow in order.
- **Keep articles.** "The export menu", not "Export menu". Dropped articles read as headline voice.
- **No noun stacks over three words.** "Workspace search index config" is hard to parse; rephrase.
- **One term per concept.** Pick one word for a thing and keep it for the whole entry. Do not rotate create / add / introduce.
- **Replace an adjective with a number where one exists.** "140 keys" beats "many keys".
- **Concrete over abstract.** Name the failure mode, version, or flag instead of "issues" or "recent releases".
- **Match the file's established entry style.** If every existing entry is "Added X" in simple past tense, do not switch the file to bold leads. When starting a file, use the bold-outcome anatomy.
- **Keep the register plain.** No slogan, sales copy, or academic abstraction.
- **Quotes and symbols.** Put identifiers, flags, error strings, env vars, config keys, file paths, and dependency versions in code spans. Use the project's link and reference style.
- **No emoji furniture and no exclamation marks.** Emoji as bullets or category markers obscure the text; follow the project only if its existing notes already use them consistently.

## Words to avoid

| Pattern | Examples | Fix |
| --- | --- | --- |
| Vague summaries | "various fixes", "misc improvements", "general improvements", "small fixes" | Name each change, or merge them into one concrete entry |
| Unmeasured performance claims | "performance improvements", "much faster", "optimized" | Give the measured result, or state the mechanism |
| Inflated adjectives | crucial, robust, comprehensive, seamless, significant, essential, powerful | A number, a named property, or nothing |
| Promotional vocabulary | groundbreaking, state-of-the-art, game-changing, world-class, revolutionary, cutting-edge, next-generation | Concrete, verifiable statements |
| Filler | simply, just, basically, essentially, of course, obviously, note that | Delete |
| Stacked hedging | "could potentially", "may possibly", "in some cases arguably" | At most one qualifier, only when the source needs it |
| Time-relative claims | "new", "recently", "soon", "latest" without a date or issue | Anchor to a version, date, or issue |
| Trailing analysis tails | ", improving the experience", ", which is more reliable" with no fact | Delete the tail |
| Blameless phrasing | "users may experience issues with export" | Name the symptom and the affected setup |
| Assistant residue | "Here's a summary", "I hope this helps", "As requested" | Delete; ship only the entry |

"Now" is allowed in a changelog because the entry describes the change at release time: "The writer now streams to disk." Avoid "currently" and "will soon" unless anchored to a release.

## Duplicate and related changes

- **One entry per shipped change.** Five commits that implement one feature become one entry. One PR that adds a flag and documents it is one entry.
- **Never duplicate an entry that already exists** in a published version. Check the two newest versions before adding.
- **One category per change.** A security fix is Security only; a breaking removal is Breaking changes only when a Breaking section exists. Do not repeat the same entry under two headings.
- **Group related changes** into one entry when the reader would experience them as one change, or order them by impact when they stay separate.
- **Drop reverted changes** that were reverted inside the same release range. If a reverted change already shipped in a published version, the revert is a new entry.
- **Do not mirror commit history.** A reader wants the change, not the engineering path to it.

## Honesty conventions

Three entry types keep a changelog citable and stop an omission from being re-litigated or mistaken for an oversight:

- **Known issues**: problems surfaced but not fixed in this release, named as such. "Dark mode does not apply inside embedded iframes."
- **Deferred items**: work still owed, with what is pending and what it blocks. "Re-enabling webhook signing needs one deploy after the key rotation finishes."
- **Deliberate omissions**: what was intentionally left out, described by category and reason. "Streaming export for files over 2 GB is out of scope for this release; the writer still buffers."

Where they live: under the version heading in a `### Known issues` section when the file uses that convention, or in release notes and the handover summary. Do not silently omit a known problem.

Never mark anything implemented, deployed, or verified unless that exact action was completed and checked. These states are distinct:

| State | Means | Evidence |
| --- | --- | --- |
| Implemented | Exists in the repository or merged branch | Commit or PR present |
| Deployed | Running in the target environment | Deployment record, health check, or command output |
| Externally verified | Checked in the target system | Named check and result |

"Verified" always names what was checked: "PASS (checked migration on staging)." A bare checkmark is not evidence. When a fact cannot be verified, say so in the report to the user and in the handover summary; do not publish it as fact in the changelog or release notes. Do not invent dates, versions, issue numbers, CVE identifiers, or contributor handles. Mark an open question as open rather than filling the gap with a guess.

## Handover summary

When handing finished work to a reviewer or operator, cover these sections in order. The skeleton is in [`format.md`](format.md#handover-summary).

1. **Why this work exists.** The problem, who ran into it, and the outcome expected. One short paragraph.
2. **What shipped.** The changes in user or system outcomes, with PR or issue links.
3. **Where to point the review.** The decisions a reviewer must understand before judging the change, and the files that carry them. Do not list every changed file.
4. **Verification status.** Exact commands and their results, run against a named commit or environment. Never a bare checkmark. List what was not checked.
5. **Honest caveats and things done wrong.** Mistakes caught and reverted, shortcuts taken, and assumptions made.
6. **Residual risks and what not to do.** What can still fail, and the actions that would make it fail. State the prohibition directly.
7. **State and what is owed.** Merged-not-pushed, pushed-not-deployed, migrations pending, and ordered steps. For each step, state the consequence of running it out of order.

## Before and after

| Weak | Better |
| --- | --- |
| `- fix: resolve login timeout issue` | `- **Login no longer times out on slow connections.** Sessions opened over connections slower than 30 kbit/s expired before the token refresh finished. The refresh now starts 60 seconds before expiry (#402).` |
| `- Added dark mode` | `- **Dark mode follows the system preference.** Settings > Appearance adds a "System" option that switches themes with the operating system (#398).` |
| `- Various performance improvements` | `- **Search returns results in about half the time for large workspaces.** Queries above 100k rows dropped from 1.8 s to 0.9 s on the reference dataset (#405).` |
| `- Removed legacy flag` | ``- **`--legacy-export` is removed; use `--format csv`.** Scripts that still pass the flag fail with `unknown option '--legacy-export'`. See the [migration guide](docs/migration-2.1.md).`` |
| `- security fix` | ``- **Dependencies updated to patch CVE-2026-12345.** `lodash` 4.17.20 is replaced by 4.17.21 (#433).`` |
| `- Breaking: API changes` | ``- **`POST /v2/events` now requires `event_type`.** Requests that omit the field return `422`. Add `event_type` from the table in [docs/api-migration.md](docs/api-migration.md#event-type) before upgrading.`` |
