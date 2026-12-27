# README structure

A README follows the reader's decision process, not the project's module tree. Design for the reader who arrives from a search result, a package registry, or a colleague's link and gives the page one screen to earn their attention.

## Contents

- [The reading order](#the-reading-order)
- [Section catalog](#section-catalog)
- [README vs other documents](#readme-vs-other-documents)
- [Shapes by project type](#shapes-by-project-type)
- [Length and density](#length-and-density)
- [Multiple READMEs](#multiple-readmes)
- [Language and localization](#language-and-localization)

## The reading order

Most readers leave early. Put the most decisive information first:

1. **Identity** — name and one-sentence description.
2. **Proof** — a screenshot, demo, or feature list that shows why it matters.
3. **Feasibility** — prerequisites and platform support.
4. **Action** — install and quickstart.
5. **Depth** — usage, configuration, and links to docs.
6. **Contribution** — build and test instructions.
7. **Legal** — license and credits.

This is an inverted pyramid. A README that opens with architecture history and reaches installation at the bottom loses most of its audience.

## Section catalog

### Title and description

The H1 is the project name as people search for it: the repository name, the package name, or the product name. Use one H1 per document.

The description directly below it answers "what is this and who is it for" in one sentence. It should be understandable without the surrounding ecosystem.

- Good: "A zero-config CLI that turns OpenAPI specs into typed TypeScript clients."
- Weak: "Welcome to the official repository of our amazing project!"

### Badges

Badges are compact, live claims. Keep one compact row of two to six that answer real questions: is the build green, what is the current release, what license applies. Skip decorative badges, badge walls, and badges for services the project does not use. See [beautifying.md](beautifying.md#badges) for style and layout.

Each badge should link to the thing it describes. A version badge links to the registry; a CI badge links to the workflow; a license badge links to `LICENSE`.

### Demo

A screenshot or short GIF makes a visual product legible faster than any paragraph. Use the real product, from the current version, with alt text. Redact customer names, tokens, email addresses, and internal hostnames. If the media is older than the current UI, replace it or remove it. A project-native hero banner is optional polish; the first screen still answers what the project is before any decoration. See [beautifying.md](beautifying.md#header-and-hero).

### Features

Features are the "why should I care" section. Keep three to six bullets, each describing a user-visible outcome rather than an internal module. Quantify when the number is real and sourced; otherwise use concrete behavior.

- Good: "Streams responses with backpressure, so multi-gigabyte downloads do not buffer in memory."
- Weak: "Fast, secure, scalable, and easy to use."

### Prerequisites

List what must exist before installation: runtime versions, package managers, OS support, external services, credentials, and hardware. Use the exact constraints from the manifest (`engines`, `rust-version`, `requires-python`, CI matrix) and link installation instructions for anything non-obvious.

### Installation

Show one canonical path that matches how most users consume the project. Package-manager installs come first; source builds and alternatives follow. Commands must be copy-pasteable and tested from a clean checkout.

If installation requires a decision (edition, plugin, optional dependency), present the default and link the alternatives instead of listing every permutation.

### Quickstart and usage

The quickstart is the smallest complete example that produces visible output. It should include any file creation, environment setup, and the command to verify success. Show the expected output when it helps readers distinguish success from a silent failure.

Usage recipes come after the quickstart: the two or three tasks users perform most often. Link the full guide for the rest; a README is not an API reference.

### Configuration

When users must set environment variables or options, use a table with name, type, default, and whether it is required. Decode the meaning in one line each, and link the full reference for advanced options.

Never paste a full configuration file with secrets. Point to `.env.example` when one exists.

### Documentation

Link the docs site, API reference, examples, migration guides, architecture notes, and tutorials — whichever exist. Use descriptive link text, not "here". If the project has no other documentation, say what the README covers and what it does not.

### Project structure

Include a short map only when the layout is non-obvious or helps contributors find things. Three to seven entries with one-line purposes is enough. A full recursive tree is noise.

### Development

Contributors need clone, install, build, test, lint, and run commands, plus the location of the contribution guide. Keep this section operational. Move the contribution process itself into `CONTRIBUTING.md` and link it.

### Compatibility and status

State supported runtimes and platforms when they are not obvious, and link the policy that defines them. State maturity (alpha, beta, stable) and maintenance status when users must make a support decision. Avoid vague promises; link issues or milestones for planned work. Never turn this section into a development log: no test output, commands run, verification notes, stub disclosures, or work-in-progress records. Those belong in `NOTES.md`, the pull request, or the issue tracker.

### License and credits

One line — the license name, linked to `LICENSE` — is enough. Do not paste the license text. Credit third-party assets, datasets, or sponsors briefly, and link `NOTICE` if the project ships one.

### FAQ, support, and security

Add an FAQ only for questions that keep recurring; otherwise link Discussions or the support channel. Security reporting belongs in `SECURITY.md` or the repository's private advisory page, never in a public issue template.

## README vs other documents

| Document | Purpose | The README should |
| --- | --- | --- |
| `README.md` | Landing page and first run | Summarize and link |
| `CONTRIBUTING.md` | How to contribute, review, and release | Link, not restate |
| `CHANGELOG.md` | Release history | Link, not summarize every release |
| `LICENSE` | Legal terms | Name the license and link |
| `SECURITY.md` | Private vulnerability reporting | Link |
| `CODE_OF_CONDUCT.md` | Community rules | Link, optionally one line |
| `docs/` | Guides, reference, architecture | Link the most useful entry points |
| API reference | Generated or hand-written API docs | Link |
| `examples/` | Runnable examples | Show one, link the rest |
| `NOTICE` | Third-party attribution | Link when required |

Keep development and testing records out of every README. Test output, command transcripts, "not verified" notes, stub disclosures, and work-in-progress notes belong in `NOTES.md`, the pull request, or the issue tracker, not in user-facing documentation.

GitHub surfaces a README from the repository root, `.github/`, or `docs/`. Keep the root README as the canonical landing page; the other locations are fallbacks, not additional pages.

## Shapes by project type

### Library

Order: description → install → minimal example → docs link → compatibility → license. The minimal example should compile or run as written and show the import plus one meaningful call. Keep development instructions below the usage content or link them; library readers usually want the package, not the build.

### CLI

Order: description → install → one-command demo → common commands table → configuration → docs → license. Derive commands and flags from the actual parser or `--help` output. A `console` block showing a command and its output is more convincing than prose.

### App (web, desktop, mobile)

Order: description → screenshot/GIF → features → prerequisites → run locally → configuration → license. Show the fastest runnable path (installer, Docker, or development server), the URL or window to open, and the first thing to try. Keep platform-specific setup in collapsible or linked sections if it is long.

### Service or API

Order: description → capabilities → authentication and setup → request example with response → endpoints or OpenAPI link → deployment → limits and support. Show a real request and a sanitized response. State rate limits, regions, and support channels where users need them.

### Monorepo

Order: description → what is inside → package table with links → shared prerequisites → bootstrap commands → workspace commands → docs → license. The root README orients and maps the workspace; every package or module has its own README covering its install, usage, configuration, and development details. Link each package README, keep package-specific ports, URLs, and commands out of the root, and do not duplicate package install instructions. If a package lacks a README, add one or flag it.

### Plugin or skill collection

Order: description → install → catalog table with per-item links → compatibility → license. Each catalog row should say what the item does in one phrase. Show one install command for the whole collection and one for a single item; do not turn the README into a tutorial for every item.

### Template or boilerplate

Order: description → "use this template" action → what you get → prerequisites → first-run steps → what to change → license. Tell the user what to delete or rename after cloning. A template README that describes the template's own development rather than the generated project's first run is a common failure.

### Internal tool

Order: description → owner and support channel → access and credentials → run instructions → data handling → runbook links. Accuracy and access information matter more than presentation. State who to contact when something breaks.

## Length and density

- Most root READMEs fit in one to three screens. Small libraries can be 40–80 lines; complex platforms may need 200–300.
- If the README passes roughly 400 lines, move detail into `docs/` and leave links.
- Every section must earn its place. Delete empty headings and "TODO" sections before publishing.
- GitHub shows an outline for Markdown files, so a manual table of contents is optional. Add one only when the README is long and the sections are hard to find. When headings start with emoji, anchors gain a leading hyphen (`#-features`); verify TOC links.
- Prefer one strong example over five shallow ones; users generalize from a complete example.

## Multiple READMEs

- **Root README** — orientation, shared setup, package map, links. It should let someone decide whether to clone the repository.
- **Package READMEs** — every package or module should have one, with self-contained install, usage, and API links. Link back to the root for workspace setup. Registries such as npm, PyPI, and crates.io render this file outside the repository, so use absolute URLs for images and cross-references.
- **Example READMEs** — how to run that example, its prerequisites, and what it demonstrates.
- **`.github/README.md`** — a fallback GitHub displays only when there is no root README; do not rely on it as the primary landing page.
- **Profile README** (`OWNER/OWNER` repository) — a personal or organization profile, not a project README; optimize for people, not installation.

Keep shared facts in one place. Duplicating the license line is fine; duplicating setup instructions is not.

## Language and localization

- Write the primary README in the language of the project's main audience. Keep one authoritative version.
- For translations, use a clear filename such as `README.zh-CN.md` or `README.ja.md`, and put a language switcher near the top: `[English](README.md) | [简体中文](README.zh-CN.md)`. Use text language names rather than flag emoji.
- State whether translations can lag, or keep them in sync. A silently stale translation is a false claim in another language.
- Keep commands, code identifiers, and configuration keys in their original form; translate the explanation, not the syntax.
- Do not mix languages within a sentence or section.
