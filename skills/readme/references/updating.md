# Updating a README

Drift is the normal failure mode of a README. It is written once, at the moment the project is best understood, and then the code moves while the landing page stays still. Updating is a verification task before it is a writing task.

## Contents

- [Why READMEs drift](#why-readmes-drift)
- [Choose an update mode](#choose-an-update-mode)
- [Build a claim inventory](#build-a-claim-inventory)
- [Verify claims](#verify-claims)
- [Fix in priority order](#fix-in-priority-order)
- [Preserve what works](#preserve-what-works)
- [Move content out](#move-content-out)
- [Update triggers](#update-triggers)
- [Treat the README as part of the change](#treat-the-readme-as-part-of-the-change)
- [Report the result](#report-the-result)
- [Worked example](#worked-example)
- [Final checklist](#final-checklist)

## Why READMEs drift

- The README is written at launch; names, versions, defaults, and commands change later.
- Contributors update code and reference docs but not the landing page.
- Sections are copied from a docs site, and only one copy gets maintained.
- Badges point at workflows or branches that were renamed.
- Screenshots outlive the UI they captured.
- Counts ("ten skills", "three packages") silently become wrong when the list changes.
- External links rot, move, or start requiring authentication.

A README that is merely plain is not a problem. A README that confidently gives a broken command is.

## Choose an update mode

| Mode | Use when | Output |
| --- | --- | --- |
| Surgical | One known drift: a rename, a version bump, a dead link, a new prerequisite | The smallest diff that makes the README true again |
| Refresh | Facts are mostly right, but structure, scope, or tone needs work | A reorganized README with verified claims |
| Rewrite | The project's identity, audience, or product changed and the old README cannot be salvaged | A new README, with a summary of what was replaced |
| Beautify | Facts are mostly right but presentation is flat or inconsistent, and the user asked to beautify | Verified content kept; header, badges, emoji scheme, layout, and real visuals polished per [`beautifying.md`](beautifying.md) |
| Audit-only | The user asked for a review or a report and did not authorize edits | A claim table with verdicts and suggested fixes |

When the user asks to "update" without qualification, prefer surgical. It is easier to review, preserves the author's intent, and avoids turning a factual fix into an opinionated rewrite. Escalate to refresh or rewrite only when the structure itself is the problem.

## Build a claim inventory

Read the README once without editing. List every statement that can be true or false, with its line or section:

| # | Claim | Location | Source of truth | Verdict | Action |
| --- | --- | --- | --- | --- | --- |
| 1 | Package name is `old-name` | install block | `package.json` | Stale | Rename to `new-name` |
| 2 | Requires Node 18+ | prerequisites | `engines` | Stale | Update to Node 22+ |
| 3 | CI badge is `build.yml` | header | `.github/workflows/` | Stale | Point at `ci.yml` |
| 4 | Link to `docs/setup.md` | setup | repository tree | Stale | Fix path |
| 5 | "Supports Windows" | compatibility | CI matrix | Unverified | Check CI or remove |

Include implicit claims. "Supports Windows" implies Windows CI or documented testing. "Fast" implies a benchmark. A screenshot implies the UI still looks like that. A count implies the list was counted.

Do not stop at commands. Description, audience, feature list, compatibility, status, and license are all claims.

## Verify claims

| Claim | Where to check |
| --- | --- |
| Package or binary name | Manifest (`name`, `bin`), lockfile, published registry |
| Version | Manifest, latest release tag, registry |
| License | `LICENSE`, manifest `license`, repository settings |
| Runtime support | `engines`, `rust-version`, `requires-python`, CI matrix |
| OS/platform support | CI matrix, release assets, documentation |
| Install command | Manifest scripts, lockfile, CI, published package |
| Build/test/lint commands | Manifest scripts, `Makefile`, `justfile`, task runner config |
| File paths | Repository tree at the current commit |
| Environment variables and defaults | `.env.example`, config schema, compose files, source |
| Ports and URLs | Config, compose files, development server output |
| Badge target | `.github/workflows/`, releases, registry, `LICENSE` |
| Screenshots and GIFs | Current UI, current version |
| Counts | The actual list of packages, skills, commands, or platforms |
| External links | The destination, with redirects followed |
| Feature descriptions | Source, tests, CLI `--help`, release notes |

For commands, run them from a clean checkout when possible. For feature descriptions, find the code path or the test that proves the behavior. If neither is possible, mark the claim unverified rather than silently keeping it.

## Fix in priority order

1. **Broken or wrong instructions** — install, run, build, configuration. These waste the most reader time.
2. **False claims** — unsupported platforms, features that no longer exist, wrong versions, misleading screenshots.
3. **Broken links, badges, and media** — 404s, dead workflows, missing images.
4. **Duplicated or misplaced content** — docs copied into the README, contribution rules that belong in `CONTRIBUTING.md`.
5. **Development and testing records** — remove test output, command transcripts, "not verified" notes, stub disclosures, and WIP notes from the README; move them to `NOTES.md` or the pull request.
6. **Style, tone, and visual polish** — only after the facts are right, and only when the user asked for a refresh or beautification ([`beautifying.md`](beautifying.md)).

Fixing style first produces a beautifully written README that still fails.

## Preserve what works

- Keep the author's voice, examples, and accurate sections. A README is a product of its maintainers, not a blank page for a new tone.
- Keep the existing structure when it serves the reader. Reordering is a real change; do it for a reason.
- Keep external links unless they are broken; do not replace a working link with a search result.
- Keep screenshots that are still current.
- Keep the existing badge style, emoji scheme, and current visual assets; refresh them only in beautify mode.
- Keep the project's language. Do not switch languages during a factual update.
- Do not "fix" unrelated sections in a targeted update. Note them for a follow-up instead.

A surgical change should be reviewable as a diff: a reader should see the rename, the version, and the badge change without hunting for rewrites.

## Move content out

When a section is in the wrong document, move it and leave a link:

| Content | Destination |
| --- | --- |
| Contribution process, review rules, local setup for contributors | `CONTRIBUTING.md` |
| Release history and migration steps per version | `CHANGELOG.md` or GitHub Releases |
| Deep guides, tutorials, architecture | `docs/` or a docs site |
| API reference | generated docs or `docs/api/` |
| Legal terms | `LICENSE` |
| Vulnerability reporting | `SECURITY.md` |
| Community rules | `CODE_OF_CONDUCT.md` |
| Roadmap | issues, milestones, or a project board |
| Support policy | `SUPPORT.md` or the support site |
| Test output, command transcripts, verification notes, stub/WIP disclosures | `NOTES.md`, the pull request, or the issue tracker |

Create the destination only when it is in scope or already exists. If the user asked for a README update only, shorten the section and link to the canonical source instead of creating new documents silently.

## Update triggers

| Change | README sections to update |
| --- | --- |
| Package, binary, or product rename | H1 if needed, description, install, imports, usage, badges |
| New release or minimum runtime | Prerequisites, compatibility, install version, expected output |
| New or removed feature | Features, usage, screenshots, configuration |
| New environment variable or option | Configuration table, examples |
| Changed port, URL, or default | Quickstart, expected output, configuration |
| CI workflow renamed or moved | Badge URL |
| License change | License line, license badge, manifest |
| Documentation moved | Links, docs section |
| UI change | Screenshots and GIFs |
| New or removed package, skill, or plugin | Catalog table, counts, per-item links |
| Repository split or monorepo conversion | Root and package README boundaries |
| Default branch renamed | Badge branch, clone commands, links |
| Deprecation or end of support | Status, compatibility, migration guide link |

Treat this table as a checklist on every release, not only when someone notices the README is wrong.

## Treat the README as part of the change

- If a change alters installation, configuration, user-visible behavior, supported platforms, or the public surface, update the README in the same pull request.
- A changelog entry is not a substitute: users read the README before the changelog, and many never read the changelog at all.
- Reviewers should treat a stale README as a defect in the change, not as separate documentation debt.
- If the README cannot be updated in the same change, open an issue that names the drifted claim and blocks the release note that depends on it.

## Report the result

When you finish an update, give the user a short report:

- **Verified** — claims checked and found accurate, with the source used.
- **Changed** — what was updated and why.
- **Unverified** — claims that could not be checked, and what would be needed to check them.
- **Follow-ups** — sections that belong in another document, links that need a maintainer decision, or media that needs a new capture.

Do not say "all links checked" when only internal links were checked. Do not say "documentation is now accurate" when some claims remain unverified. This report belongs in the conversation, the pull request, or `NOTES.md`; do not paste it into the README.

## Worked example

Scenario: a package renamed from `old-name` to `new-name`, the minimum Node version raised to 22, a workflow renamed from `build.yml` to `ci.yml`, and two documentation links moved.

Claim inventory:

| # | Claim | Source | Verdict |
| --- | --- | --- | --- |
| 1 | `npm install old-name` | `package.json` → `new-name` | Stale |
| 2 | `import { parse } from "old-name"` | `package.json`, source exports | Stale |
| 3 | "Node.js 18+" | `engines.node` → `>=22` | Stale |
| 4 | Badge points to `build.yml` | `.github/workflows/ci.yml` exists, `build.yml` does not | Stale |
| 5 | Link to `docs/setup.md` | file moved to `docs/getting-started.md` | Stale |
| 6 | "Zero runtime dependencies" | `package.json` has no `dependencies` | Accurate |
| 7 | Quickstart output | run the example | Accurate |

Changes:

- Rename the package in install and import examples.
- Update the Node requirement in prerequisites and the compatibility line.
- Point the badge at `ci.yml` and the default branch.
- Fix both documentation links.
- Leave the features, structure, and voice untouched.

Report: "Updated the package name, Node requirement, badge target, and two documentation links. Verified the zero-dependency claim and the quickstart output against the repository. I did not re-run the Docker instructions because they require a local daemon; they remain unverified."

## Final checklist

- [ ] Every command in the README was run or explicitly marked unverified.
- [ ] Package name, version, license, and runtime support match the manifest.
- [ ] Badges point at targets that exist and show the intended branch.
- [ ] Relative links resolve; external links were checked.
- [ ] Screenshots match the current UI and contain no sensitive data.
- [ ] Counts and catalog tables match the actual items.
- [ ] Content that belongs elsewhere has been moved or linked, not duplicated.
- [ ] The README contains no test output, command transcripts, "not verified" notes, stub disclosures, TODOs, or WIP records.
- [ ] The diff is limited to what the update requires; unrelated sections are unchanged.
- [ ] Visual polish follows [`beautifying.md`](beautifying.md): consistent emoji, linked badges, descriptive alt text, valid TOC anchors, and no instructions hidden in images.
- [ ] The report distinguishes verified, changed, and unverified items.
