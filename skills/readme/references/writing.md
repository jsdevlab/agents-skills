# Writing a README

README prose has a job: help a reader decide and then succeed. Every style choice should serve that job. Personality is welcome; ambiguity and hype are not.

## Contents

- [The tagline](#the-tagline)
- [Features and proof](#features-and-proof)
- [Voice and tone](#voice-and-tone)
- [Sentences, paragraphs, and headings](#sentences-paragraphs-and-headings)
- [Lists and tables](#lists-and-tables)
- [Code samples](#code-samples)
- [Links](#links)
- [Emoji and icons](#emoji-and-icons)
- [Badges](#badges)
- [Images and media](#images-and-media)
- [READMEs on package registries](#readmes-on-package-registries)
- [Development records and status](#development-records-and-status)
- [Alerts and disclosure](#alerts-and-disclosure)
- [Accessibility](#accessibility)
- [Localization](#localization)
- [Words to avoid](#words-to-avoid)
- [Before and after](#before-and-after)

## The tagline

The one-sentence description under the H1 is the most-read line in the document. Name the category, the audience, and the outcome.

Formula: `<Project> is a <category> for <audience> that <outcome>.`

Examples:

- "`acme` is a TypeScript framework for building server-rendered web apps with file-based routing."
- "`fastcheck` is a Rust library that validates configuration files without allocating."
- "`deployctl` is a CLI for shipping static sites to any S3-compatible bucket in one command."

The formula is a scaffold, not a straitjacket. What matters is that a reader outside the project can tell whether it applies to them.

Avoid descriptions that could belong to any project: "powerful", "modern", "next-generation", "the future of X". If the sentence survives being copied to a different repository unchanged, it says nothing.

## Features and proof

Each feature bullet should describe a user-visible outcome, a constraint, or a trade-off. Three to six bullets is usually enough; more turns into a changelog.

Weak:

- Fast
- Secure
- Easy to use
- Highly configurable

Strong:

- "Streams responses with backpressure, so multi-gigabyte downloads do not buffer in memory."
- "Signs session cookies with a rotating key and rejects unsigned requests by default."
- "Runs on a single binary; no runtime, package manager, or daemon required."

Quantities are persuasive only when they are real and reproducible. "Handles 10k requests per second on a 2-core VM" is a claim that needs a benchmark link. "Blazing fast" is a claim that cannot be checked.

## Voice and tone

- Use second person: "you", "your project". It puts the reader in the sentence.
- Use active voice and present tense: "The command writes a report" rather than "a report will be written".
- Be direct. "This is required" beats "it should be noted that this is required."
- Be confident without overselling. State what the project does; let the reader decide whether it is exciting.
- Contractions are fine; jargon is fine only when the audience shares it. Define a term the first time it appears.
- No exclamation marks. No jokes that depend on the reader belonging to an in-group.
- Avoid "we" when the README is for users; it blurs whether "we" is the maintainers, the company, or the reader.

## Sentences, paragraphs, and headings

- Front-load the point. The first sentence of a paragraph carries the most weight.
- Keep paragraphs to three sentences or fewer. README readers scan; dense blocks get skipped.
- Keep most sentences under roughly 25 words. Split long ones with a period instead of a semicolon pile-up.
- Use sentence case for headings: "Run locally", not "Run Locally" or "RUN LOCALLY".
- Make headings descriptive and searchable: "Configure SSO", not "Misc" or "Other".
- Keep heading levels sequential. One H1, H2s for sections, H3s for subsections. Do not skip from H1 to H3.
- Do not make a heading a link; it reads like navigation and can confuse assistive technology.

## Lists and tables

- Use ordered lists for sequences where order matters: install, configure, run.
- Use unordered lists for sets of parallel items.
- Keep list items grammatically parallel. If one starts with a verb, all should.
- Use tables for options, compatibility matrices, and command references. Do not put paragraphs in table cells.
- Always include a header row; tables without headers are hard to parse visually and for assistive technology.
- Do not nest lists more than two levels deep. If you need three, the content probably belongs in docs.

## Code samples

- Fence every block and add a language tag: `bash`, `console`, `ts`, `rust`, `json`, `yaml`, `text`.
- For commands users copy, omit the `$` prompt. Use a `console` block with `$` only when showing command output together.
- Put one command per line, in the order it must run. Include `cd` steps and environment setup.
- Mark placeholders clearly and explain them: `<your-token>`, `YOUR_API_KEY`, `OWNER/REPO`. Use angle brackets or all caps consistently.
- Show expected output in a separate block. A quickstart without an observable result is hard to verify.
- Note platform differences when commands differ: "Windows PowerShell: `$env:API_KEY = 'value'`".
- Pin a version only when the project requires it. If you pin, keep it consistent with the manifest and update it with releases.
- Do not use screenshots of terminal commands; they cannot be copied, searched, or read by screen readers.
- Never put real credentials, private hostnames, or customer data in an example.

## Links

- Use descriptive link text: "Read the configuration guide", not "click here" or "this link".
- Use relative links for repository files and absolute URLs for external resources.
- Link to the canonical page, not a search result, a redirect chain, or a version-specific URL that will rot.
- Prefer linking to a file over an in-page anchor; anchors break whenever a heading is renamed.
- Keep link text short and put the destination context around it. Do not hide qualifications behind the link.
- Check links before publishing; see [validation.md](validation.md).
- If a link may require authentication, say so next to it.

## Emoji and icons

Emoji give readers visual anchors for scanning headings and feature lists. They are decoration and orientation, never information.

- Use one consistent set, chosen by meaning from the [gitmoji](https://gitmoji.dev/) palette or the repository's existing style. Do not rotate through arbitrary emoji.
- Use Unicode emoji in README files for portability. Save `:shortcode:` forms for commit messages and systems that render them.
- Put at most one leading emoji on a section heading (`## ✨ Features`) and keep the heading text intact. Emoji on every heading or bullet turn the page into noise.
- Feature bullets may carry an emoji when each one maps to a meaning (⚡️ performance, 🔒 security, 🎨 UI, ♿️ accessibility, 🌐 localization). Keep most prose emoji-free.
- Never use emoji as the only carrier of a status or category; pair it with a text label ("✅ Supported", "❌ Not supported") in a table with headers. Screen readers announce emoji names.
- Keep emoji out of commands, code spans, file paths, link text, and alt text.
- Match the project's register. Internal tools, security documents, and formal specs often read better plain. Do not add emoji during a surgical update; when beautifying, apply the scheme consistently.
- Emoji become part of GitHub heading anchors: the emoji is stripped and the space after it becomes a leading hyphen (`## ✨ Features` becomes `#-features`). Update TOC links and check fragments after adding emoji.

Section-by-section picks and visual direction are in [`beautifying.md`](beautifying.md#gitmoji-and-emoji).

## Badges

A badge is a small, live status claim. Use it only when the status is one the reader cares about.

Common targets:

| Badge | URL pattern |
| --- | --- |
| GitHub Actions status | `https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg?branch=main` |
| npm version | `https://img.shields.io/npm/v/package-name.svg` |
| crates.io version | `https://img.shields.io/crates/v/crate-name.svg` |
| PyPI version | `https://img.shields.io/pypi/v/package-name.svg` |
| License | `https://img.shields.io/github/license/OWNER/REPO` |
| Static license | `https://img.shields.io/badge/License-MIT-yellow.svg` |

Rules:

- Wrap the badge image in a link to the thing it reports: workflow, registry page, or `LICENSE`.
- Give the image meaningful alt text, typically the status it reports.
- Keep one compact row, typically two to six informative badges; zero is fine when none add signal. A wall of badges pushes the description off the first screen.
- Use one consistent badge style across the row (`flat`, `flat-square`, `plastic`, or `for-the-badge`); see [beautifying.md](beautifying.md#badges).
- Prefer dynamic badges over static ones; a hard-coded version badge is stale within a release.
- Do not add badges for services the repository does not use, forks that no longer exist, or private endpoints that readers cannot open.
- If a badge needs authentication or a private token, do not put it in a public README.
- Use `?branch=main` when the default branch matters; otherwise the badge may follow an unexpected branch.

## Images and media

- Store screenshots in `docs/` or `assets/` and reference them with a relative path so they travel with the repository.
- Write alt text that states what the image shows, not "image" or "screenshot".
- Use the real product at its current version. Replace or delete stale media; it is a false claim with a long shelf life.
- Redact customer names, account identifiers, email addresses, tokens, and internal URLs.
- Compress images. Animated GIFs grow quickly; keep them short, trim the frame rate, and avoid full-screen captures when a focused area is enough.
- For dark mode, GitHub supports `<picture>` with `media="(prefers-color-scheme: dark)"`; use it only when one image does not read well in both themes.
- Avoid huge media above the fold; it delays the information readers need and can dominate mobile screens.
- Do not use an image where text or a code block would be searchable and accessible.
- For hero headers, visual direction, showcase composition, SVG canvas limits, and dark-mode assets, see [`beautifying.md`](beautifying.md).

## READMEs on package registries

npm, PyPI, and crates.io publish the README outside the repository, on a page whose URL and file layout differ from GitHub. A file that renders perfectly in the repository can show broken images and dead links on the registry.

- Use absolute URLs for images and for links to repository files that must resolve on the registry page. Relative paths are resolved against the registry page, not the repository root.
- Keep the install command and the documentation link in plain Markdown. Registries sanitize or strip HTML, scripts, iframes, and sometimes `<details>` or `<picture>`.
- Badges usually work because their image URLs are absolute; verify the badge target, not just the image.
- Do not rely on GitHub-only alert syntax or repository-relative anchor links on the registry page. Repeat a critical warning as plain text if it matters.
- Keep the README understandable without repository context: a registry visitor may never see the repository tree.
- Test the published page after the first release. Open the npm, PyPI, or crates.io project page and check the install command, images, and links. For PyPI, `twine check dist/*` validates the rendered long description during upload.

## Development records and status

A README documents the product for users, not the development process. Keep these out:

- test output, command transcripts, CI logs, and benchmark runs;
- "not verified", "could not test", or "tests were not run" notes;
- stub, placeholder, or implementation-caveat disclosures;
- TODO, WIP, and internal milestone notes;
- NOTES.md content or claim-by-claim verification tables.

Put verification and development records in the pull request, commit message, issue tracker, or a separate NOTES.md. A product-level maturity label is fine: "Alpha; interfaces may change before 1.0" is status. "Tests were not run; the source is a stub" is a development record and does not belong here.

If the implementation is incomplete, omit the unimplemented features rather than describing the gap. Document what users can actually do. Use the manifest description only when the source supports it: if it promises behavior the code does not implement, describe the interface instead ("exposes check and fmt commands") rather than repeating the promise or narrating the stub.

## Alerts and disclosure

GitHub renders blockquote alerts:

```markdown
> [!NOTE]
> This command is safe to re-run.

> [!WARNING]
> Deleting the volume also deletes its snapshots.
```

Supported types are `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, and `CAUTION`. Use them for information that would be missed or dangerous to miss, and use them sparingly; a page full of alerts has no emphasis left.

`<details>` can hide long optional content such as a full flag list or platform-specific setup. Never hide installation, prerequisites, or safety warnings behind a disclosure: many readers never open it.

## Accessibility

- Keep exactly one H1 and sequential heading levels; screen readers use headings as the outline.
- Write alt text for every meaningful image. Decorative images can use empty alt text.
- Use descriptive link text; "read more" links are indistinguishable when read out of context.
- Do not convey status or meaning with color or emoji alone; pair it with a text label.
- Use real tables with header rows, not aligned spaces or images of tables.
- Keep line lengths and table widths manageable; wide tables scroll horizontally on mobile.
- Avoid ALL CAPS for emphasis; use bold or a short sentence.
- Expand acronyms on first use when the audience may not know them.

## Localization

- Keep one authoritative README. Add translations as separate files with clear names and a language switcher near the top.
- Translate explanations, not identifiers: package names, commands, flags, environment variables, and file paths stay as written.
- Do not translate error messages unless the product actually localizes them.
- Mark translations that may lag, or keep them in sync. A stale translation is a claim in a language the maintainer may not be able to verify.
- Match the language the project's audience expects. A Chinese-language request does not automatically mean a Chinese README for an international open-source project; check the existing docs and the project's convention.

## Words to avoid

| Word or phrase | Why | Use instead |
| --- | --- | --- |
| simply, just, easy, obviously, of course | Assumes knowledge and blames the reader when a step fails | Describe the step or the prerequisite |
| powerful, robust, seamless, cutting-edge | Unverifiable; every project claims it | A specific capability or measurement |
| blazing fast, high-performance | Needs a benchmark and a baseline | "Parses 1 GB in 4 s on a 2-core VM (benchmark)" |
| revolutionary, next-generation | Marketing; says nothing about behavior | What it replaces and why the difference matters |
| new, recently, soon, currently | Goes stale silently | A date, version, or issue link |
| etc. | Ambiguous; hides what is omitted | List the items or link the reference |
| please note | Filler | State the note |
| supports X | Vague about depth | "works with X", "reads X", "exports to X" |
| verified, not tested, WIP, TODO, stub | Development-record markers that date quickly and do not help users | Move to NOTES.md or the PR; state product maturity instead |

## Before and after

**Example 1 — description**

Before:

> We're excited to announce our brand-new, next-generation, blazing-fast framework that revolutionizes how developers build applications!

After:

> `acme` is a TypeScript framework for building server-rendered web apps with file-based routing.

**Example 2 — instruction**

Before:

> Simply just run the command below to easily get started!

After:

> Start the development server:

**Example 3 — features**

Before:

> - Fast
> - Secure
> - Scalable
> - Easy to use

After:

> - Streams responses with backpressure, so large downloads do not buffer in memory.
> - Rejects unsigned session cookies by default.
> - Runs as a single binary with no external runtime.
> - Ships with a `--dry-run` flag for every destructive command.

**Example 4 — status**

Before:

> A new version is coming soon with many exciting features!

After:

> Version 2 is in development. Track progress in [milestone 3](https://github.com/OWNER/REPO/milestone/3); version 1 remains supported until 2027-06-30.

**Example 5 — development records**

Before:

> Note: verified with `cargo metadata`; tests were not run; the implementation is a stub.

After: remove it from the README and put it in NOTES.md or the pull request. If maturity matters, state a product fact:

> **Status:** alpha. Interfaces may change before 1.0.
