---
name: readme
description: >-
  Use this skill to write, rewrite, audit, or update a repository README.md from the repository's actual state: choose sections for libraries, CLIs, apps, services, monorepos, plugins, skill collections, templates, and internal tools; write a clear title, one-sentence description, and copy-pasteable quickstart; replace stale badges, dead links, outdated screenshots, and duplicated docs; and verify commands, paths, versions, and claims. Trigger it when the user mentions README, README.md, repo landing page, README badges, README review, README cleanup, broken README links, README lint, or README drift. Chinese cues — README, README 更新, README 审查, README 模板, README 过时, 项目说明, 项目介绍, 快速开始, 安装说明, 文档与代码不一致. Skip CONTRIBUTING, CHANGELOG, API reference pages, docs-site pages, repository About/topics, package metadata descriptions, and general prose editing that is not about a README.
---

# README

A README is the project's landing page. Most visitors read it and nothing else, and they decide within seconds whether the project is for them. It has two jobs: tell a newcomer what the project is and who it is for, and get a user to a working result on the first try.

Accuracy outranks polish. A plain README whose install command works is better than a beautiful one that sends people down a broken path. Treat every command, version, path, badge, and screenshot as a claim that must trace back to the repository.

This skill covers the root README, secondary READMEs in a monorepo, and READMEs that package registries display on their project pages. It does not turn a README into full documentation; that belongs in `docs/`, a docs site, or the code itself.

## Workflow

1. **Inspect the project.** Read manifests (`package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`), source layout, CI workflows, release tags, existing docs, and the current README. Classify the project: library, CLI, app, service/API, monorepo, plugin/skill collection, template, or internal tool. The type decides which sections earn space.
2. **Choose the README's job.** Decide what a first-time visitor must learn here and what should live in linked docs. Duplicating a docs site makes both drift.
3. **Audit existing claims, if any.** Number every verifiable statement in the current README and check it against the repository before editing. Skip this only when no README exists.
4. **Branch by request.** For an audit or review, do steps 3 and 9 and stop without editing. For an existing README, use [Updating an existing README](#updating-an-existing-readme). For a new README, draft the skeleton from [`references/templates.md`](references/templates.md) and delete sections that do not apply; an empty heading is worse than no heading.
5. **Write the first screen.** Put the name, a one-sentence description, and the fastest path to a working result above the fold. See [The first screen](#the-first-screen).
6. **Write the quickstart from a clean checkout.** Use one canonical install path, exact prerequisites, and an example that produces visible output.
7. **Fill the remaining sections** — features, usage, configuration, docs links, development, license — with the rules in [Section guide](#section-guide).
8. **Validate** the result with [`references/validation.md`](references/validation.md): run documented commands, check links and badges, confirm versions against manifests, and render the Markdown.
9. **Report outside the README.** Tell the user which claims you verified, what you changed, and what you could not verify. Do not present guesses as facts.

## The first screen

A visitor who scrolls one screen should already know three things: what this is, who it is for, and how to try it.

- **H1 is the project name** — not "Welcome", not a slogan. It is the document's top heading in GitHub's rendered view and the anchor readers scan first.
- **The description is one sentence** directly below the H1. A reliable shape is: `<Project> is a <category> for <audience> that <outcome>.`
  - Good: "`acme` is a TypeScript framework for building server-rendered web apps with file-based routing."
  - Weak: "A powerful, modern, next-generation framework for the future of the web."
- **Badges are optional; zero to four is plenty.** Use them when they answer a reader's question: is it building, what version is current, what license applies. Drop decorative badges.
- **Choose one call to action**: an install command, a quickstart block, or a real screenshot/GIF. Do not stack all three before the reader knows what the project is.
- **Hero media must be the real product**, current, compressed, and given alt text. A mockup that shows behavior the app does not have is a false claim.

## Choose the shape

| Project type | Essential sections | Usually omit |
| --- | --- | --- |
| Library | title, description, install, minimal example, API/docs link, compatibility, license | screenshots, deep architecture |
| CLI | title, description, install, one-command demo, common commands, configuration, license | long API prose |
| App (web/desktop/mobile) | title, description, screenshot/GIF, features, prerequisites, run, configuration, license | package-internal details |
| Service/API | title, description, capabilities, auth/setup, request example, endpoints or OpenAPI link, deployment, limits | UI screenshots |
| Monorepo | title, description, what's inside, package table linking each package's own README, shared setup, workspace commands; every package/module has its own README | duplicated package docs, package-specific ports/URLs |
| Plugin/skill collection | title, description, install, catalog table with links, compatibility, license | one giant tutorial |
| Template/boilerplate | title, description, "use this template", prerequisites, first-run steps, what to change | exhaustive feature lists |
| Internal tool | title, description, owner/contact, access, runbook, data handling | marketing language |

## Section guide

| Section | Include when | Rules |
| --- | --- | --- |
| Title (H1) | Always | Project or repository name. Exactly one H1. |
| Description | Always | One sentence: what it is, who it is for, what it does. No hype. |
| Badges | They add signal | 0–4; each points at its real target: workflow, registry, or `LICENSE`. |
| Demo | The product is visual | Current screenshot/GIF with alt text; no customer data. |
| Features | Users can see the capabilities | 3–6 bullets, outcome-first, specific. Not a changelog. |
| Prerequisites | Install or run needs anything | Exact runtime versions, OS caveats, external services. |
| Installation | The project is consumed or run | One canonical path first; alternatives below. Copy-pasteable. |
| Quickstart or first-run demo | Most projects | Smallest complete example that produces visible output; a CLI may use a one-command demo. |
| Usage | Common tasks exist | A few real recipes; link the full guide instead of expanding here. |
| Configuration | Users set options or env vars | Table of name, type, default, required; link the full reference. |
| Documentation | Deeper docs exist | Link the docs site, API reference, examples, migration guide. |
| Project structure | Layout is non-obvious | 3–7 key paths with one-line purposes; not a full tree. |
| Development | Contributors are expected | Build, test, lint, and hook commands; link `CONTRIBUTING.md`. |
| Compatibility | Supported versions/OS matter | Matrix or policy linked to the source of truth. |
| Status | Maturity or support window matters | alpha/beta/stable and maintenance status only; no test logs, verification notes, or WIP records. Link issues, not promises. |
| License | Always | One line and a link to `LICENSE`. Never paste the full text. |
| Acknowledgments | Credit is required | Brief third-party or sponsor credits; link `NOTICE` if present. |

Leave out of the README and link instead: contribution steps, changelog entries, code-of-conduct text, full API reference, full license text, badge walls, roadmap promises without issue links, secrets, private URLs, and project history essays.

The full decision rules for each section, monorepo README boundaries, and localization are in [`references/structure.md`](references/structure.md).

## Writing rules

- **Lead with outcomes.** Describe what the reader can do, not how the code is organized. "Validate config files before deployment" beats "a validation module."
- **Write in plain, active, second-person prose.** "Run the migration" rather than "the migration should be run."
- **Keep paragraphs to three sentences or fewer** and prefer lists for steps and tables for options.
- **Make every command copy-pasteable.** One canonical path; note alternatives after it. Explain placeholders such as `<your-token>`.
- **Show expected output** for the quickstart so readers can tell success from failure.
- **Avoid words that shift blame or add no information**: simply, just, easy, obviously, of course, powerful, seamless, blazing fast, revolutionary, next-generation.
- **Avoid time-relative claims** ("new", "recently", "soon") unless anchored to a date or issue link.
- **Use GFM deliberately**: fenced code with language tags, relative links for repository files (absolute URLs when the README is rendered on a package registry), tables with header rows, and GitHub alerts (`> [!NOTE]`) sparingly.
- **Keep secrets out.** No real tokens, private hostnames, customer data, or personal information in examples or screenshots.
- **Keep development and testing records out of the README.** Test output, commands you ran, CI logs, "not verified" notes, stub/placeholder disclosures, TODOs, and NOTES.md content are not user documentation. Put verification reports in the PR description, commit message, or a separate `NOTES.md`; document the product as users experience it. If a manifest description promises behavior the code does not implement, describe the interface rather than repeating the promise.
- **In a monorepo or workspace, every package or module gets its own README.** The root README is the map: it names each package, links its README, and covers shared setup and workspace commands. The package README owns that package's install, usage, configuration, and development details. If a package has no README, add one or flag it instead of copying its details into the root.
- **Match the project's language.** Keep one primary README language; if translations exist, link them and state whether they can lag.
- **Respect accessibility**: descriptive link text, alt text on images, sequential headings, and no meaning conveyed by color or emoji alone.

More detail: [`references/writing.md`](references/writing.md).

## Updating an existing README

Drift, not bad writing, is the usual problem. A README written at launch keeps asserting things the code no longer does.

1. **Inventory the claims.** List every verifiable statement: install commands, versions, scripts, paths, environment variables, URLs, badge targets, screenshots, counts, and feature descriptions.
2. **Verify each claim against its source of truth** — manifest, `LICENSE`, release tags, CI matrix, repository tree, `.env.example`, workflow files, and the current UI. The full source table is in [`references/updating.md`](references/updating.md#verify-claims).
3. **Choose the update mode** — surgical, refresh, rewrite, or audit-only. When the user asks to update without more detail, prefer surgical; see [`references/updating.md`](references/updating.md#choose-an-update-mode).
4. **Fix in priority order**: broken or wrong instructions first, false claims second, broken links/badges/media third, duplicated content fourth, style last.
5. **Preserve what works** and move content that belongs elsewhere into `CONTRIBUTING.md`, `CHANGELOG.md`, `docs/`, `SECURITY.md`, or the issue tracker.
6. **Update the README in the same change as the code** that invalidates it.
7. **Keep development records out.** Never move test output, command transcripts, "not verified" notes, stub disclosures, or NOTES.md content into the README. The verification report belongs in the conversation, PR, or NOTES.md.
8. **Report** what was verified, what changed, and what remains uncertain — outside the README.

Preservation rules, update triggers, and worked examples: [`references/updating.md`](references/updating.md).

## Quality gate

- [ ] One H1, a one-sentence description, and a clear audience above the fold.
- [ ] The quickstart works from a clean checkout, or its unverified steps are marked.
- [ ] Every documented command, flag, path, and version matches the repository.
- [ ] Links resolve; badges point at the right repository, workflow, and branch.
- [ ] Images are current and have alt text.
- [ ] No duplicated CONTRIBUTING, CHANGELOG, or license text.
- [ ] Configuration options and defaults match the actual configuration source.
- [ ] If the package is published, its registry page renders the README correctly (absolute images and links).
- [ ] In a monorepo, every package or module has its own README and the root links each one.
- [ ] No development or testing records: no test output, command transcripts, "not verified" notes, stub disclosures, or NOTES.md content.
- [ ] No secrets, private URLs, or personal data.
- [ ] Markdown renders correctly on GitHub: headings, tables, code fences, alerts.
- [ ] The README matches the project's language and audience.

Validation commands and tool setup: [`references/validation.md`](references/validation.md).

## Reference map

| Task | Read |
| --- | --- |
| Decide sections, README vs other docs, monorepo and secondary READMEs | [`references/structure.md`](references/structure.md) |
| Copy-paste skeletons for libraries, CLIs, apps, services, monorepos, plugins, internal tools | [`references/templates.md`](references/templates.md) |
| Voice, taglines, code samples, links, badges, media, accessibility, localization, package-registry rendering, status vs development records | [`references/writing.md`](references/writing.md) |
| Audit drift, choose an update mode, preserve content, move docs out, reporting | [`references/updating.md`](references/updating.md) |
| Link checking, linting, rendering, consistency checks, CI automation, review checklist | [`references/validation.md`](references/validation.md) |

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Install command fails | README written for a different package manager or version | Match the manifest; test from a clean checkout. |
| Visitors cannot tell what it is | No description, or buried under badges and logos | Put one sentence directly under the H1. |
| Badges are broken | Wrong owner, repository, workflow, or branch; private target | Use a badge that resolves; fix the URL. |
| Links return 404 | Renamed files, moved docs, changed headings | Run a link checker; update relative paths and anchors. |
| README contradicts the manifest | Name/version/license/runtime drift | Reconcile with the manifest; one source of truth. |
| Screenshots are outdated | UI changed after the capture | Replace or remove; stale media is worse than none. |
| README duplicates the docs site | Documentation copied into the landing page | Summarize and link. |
| Quickstart is not copy-pasteable | Placeholders, missing prerequisites, partial commands | Run it end to end and add the missing steps. |
| README reads like a development log | Test output, commands run, verification notes, or WIP status written as documentation | Move them to NOTES.md or the PR; keep only product-level status. |
| Monorepo root repeats package docs | Package-specific ports, URLs, and usage copied into the root | Link each package README; keep only shared setup and workspace commands. |
| Translation is stale | Only one language is maintained | Mark the translation status and link the current language. |
| "Coming soon" claims | Roadmap written as documentation | Link issues or milestones instead. |

## Official links

- About READMEs: <https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes>
- Basic writing and formatting: <https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax>
- GitHub Flavored Markdown spec: <https://github.github.com/gfm/>
- Make a README: <https://www.makeareadme.com/>
- Standard Readme: <https://github.com/RichardLitt/standard-readme>
- Shields.io badges: <https://shields.io/>
- lychee link checker: <https://github.com/lycheeverse/lychee>
- markdownlint: <https://github.com/DavidAnson/markdownlint>
