# Beautifying a README

Beauty is a reading aid: hierarchy, identity, scanning, and proof. A polished README is not a decorated one. Decoration that hides the quickstart, slows the page, or invents claims makes the README worse. Apply this guide after the facts are verified, or when the user explicitly asks to beautify or redesign a README. Accuracy and accessibility remain hard requirements.

## Contents

- [The first-screen test](#the-first-screen-test)
- [Visual-to-text division](#visual-to-text-division)
- [Choose a visual direction](#choose-a-visual-direction)
- [Header and hero](#header-and-hero)
- [Badges](#badges)
- [Gitmoji and emoji](#gitmoji-and-emoji)
- [Layout components](#layout-components)
- [Screenshots and diagrams](#screenshots-and-diagrams)
- [SVG and custom visuals](#svg-and-custom-visuals)
- [Motion and GIFs](#motion-and-gifs)
- [Accessibility and dark mode](#accessibility-and-dark-mode)
- [Package registries](#package-registries)
- [Beautification workflow](#beautification-workflow)
- [Common failures](#common-failures)

## The first-screen test

Without scrolling, a new visitor should be able to answer three questions:

1. What is this?
2. What can it do for me?
3. What should I look at next?

The header answers the first two. The next module provides proof. Use this sequence unless the repository has a stronger information need:

```text
Value → Proof → Install & first use → Core outcomes
```

Do not begin with architecture, contributor instructions, a command, or a long table of contents when the project is unfamiliar.

## Visual-to-text division

Use visuals for hierarchy, identity, comparison, sequence, and proof. Keep explanations, commands, API details, links, compatibility, and contribution instructions in Markdown.

- If a sentence needs to be copied, searched, translated, or updated often, keep it out of an image or SVG.
- Never put install commands, prerequisites, or safety warnings only inside an image. Images fail to load, are invisible to search, and break translations.
- The README must still work when every image fails: headings, commands, links, and alt text carry the content.

## Choose a visual direction

Choose the visual system in this order:

1. Real product semantics: what the repository actually helps people do.
2. Existing identity: logo, UI tokens, screenshots, diagrams, code style, and documentation tone.
3. Audience expectation: technical trust, creative energy, research clarity, or operational confidence.
4. Visual finish: palette, type scale, material, motif, and composition.

Do not start with a fashionable template and force the project into it.

Before producing assets, settle five decisions:

- **Palette**: 3–5 colors with explicit hex values and clear roles (background, foreground, primary, accent, muted).
- **Typography**: system font stack; one display scale, one section scale, one body scale.
- **Shape**: one radius family, one stroke weight, one spacing unit.
- **Motif**: one small recurring project-specific cue, such as a terminal prompt and cursor for a CLI, keylines for an icon system, or coordinates and annotations for a research project.
- **Density**: sparse editorial, compact technical, or expressive gallery.

| Repository type | Useful visual cues | Avoid |
| --- | --- | --- |
| CLI / developer tool | terminal rhythm, cursor, monospace accents, logs, precise grids | fake code, neon overload |
| AI product | relationships, transformations, evidence, input/output contrast | generic glowing brain imagery |
| Design resource | keylines, material samples, artboards, crop marks, specimens | portfolio decoration with no proof |
| Data / research | coordinates, annotations, charts, source labels, measured spacing | dashboard clichés unrelated to the data |
| Library / framework | modules, composition, API flow, dependency structure | pretending documentation is a marketing site |
| Creator project | voice, editorial imagery, sequences, human scale | generic SaaS landing-page sections |

For infrastructure, security, research, systems, and hardware repositories, consider a monochrome technical direction before adding brand color: black, warm white, two neutral grays, a strict grid, thin rules, large numbers, mono metadata, and restrained diagrams. Avoid gradients, glossy materials, playful rounded tiles, and ornamental shadows. Monochrome still comes from the project: a security repository can emphasize boundaries and permissions, hardware can show dimensions and interfaces, and research can show methods, results, and limits.

Useful composition patterns, when the project has the material for them:

- **Artifact wall**: several real screenshots or outputs, slightly rotated around a shared axis.
- **Before / after**: the transformation when the mechanism matters.
- **System map**: one source feeding several components or outputs.
- **Annotated specimen**: one enlarged real artifact with labels for the decisions that matter.
- **Sequence strip**: three to six dependent stages.

Prefer one strong composition over several small decorative graphics.

Restraint rules:

- Use shadow only to separate overlapping artifacts; keep it soft and low-opacity.
- Do not add a top border to every screenshot or card.
- Keep decorative dots, grids, and lines subordinate to content.
- If several modules compete for attention, remove one before shrinking everything.
- A README should feel designed at GitHub's content width, not like a full-screen website squeezed into Markdown.
- Keep framing flat and open; avoid nesting cards inside outer bordered containers.

## Header and hero

A centered header is the smallest high-impact beautification. Keep one H1, one sentence of description, and one compact badge row.

```html
<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="acme turns OpenAPI specs into typed TypeScript clients">
</p>

<h1 align="center">acme</h1>

<p align="center">
  A CLI that turns OpenAPI specs into typed TypeScript clients.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/acme"><img alt="npm version" src="https://img.shields.io/npm/v/acme.svg?style=flat-square"></a>
  <a href="https://github.com/OWNER/REPO/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square"></a>
</p>
```

A text-only header works when there is a logo but no hero artwork:

```html
<p align="center">
  <img src="./assets/logo.svg" width="120" alt="acme logo">
</p>

<h1 align="center">acme</h1>

<p align="center">A CLI that turns OpenAPI specs into typed TypeScript clients.</p>
```

Rules:

- A hero or banner is optional. Use it only when the project is visual or the hero does real work. For a CLI or library, a clean centered title, badges, and a terminal demo often beat a banner.
- Make the hero project-native: derive its material from real product outputs, screenshots, diagrams, code, or artifacts. If removing the repository name makes the hero fit a different project, it is generic decoration.
- Prefer proof. When a screenshot, output, or demo is more legible outside the hero, place it immediately below the header.
- Keep the one-sentence description as text directly under the H1. Readers, search, screen readers, and package registries need it outside the image.
- Alt text restates what the visual communicates, not "banner" or "screenshot".
- `<h1 align="center">` still counts as the document's one H1. Markdown linters may flag inline HTML or a non-Markdown first heading; configure allowed HTML or keep a Markdown H1 in repositories with strict lint rules.
- For hero and banner asset constraints, see [SVG and custom visuals](#svg-and-custom-visuals).

## Badges

Badges are compact, live claims and part of the visual identity. Treat them as a summary row, not a trophy wall.

- Keep one compact row, typically two to six badges. Zero is fine when no claim helps the reader.
- Pick claims readers actually ask: is the build green, what version is current, what license applies, which runtime is required, is the package published.
- Use one badge style and tone across the row: `flat`, `flat-square`, `plastic`, or `for-the-badge`. Add `?style=flat-square` to shields.io URLs or pick provider badges that share the look.
- Wrap every badge image in a link to its source of truth: workflow, registry page, or `LICENSE`.
- Give every badge image alt text that states the claim, such as `alt="npm version"` or `alt="CI status"`.
- Prefer dynamic badges over static ones. A hard-coded version badge is stale within a release.
- For static shields.io badges, use the badge builder or escape `-` as `--` and `_` as `__` in the message text.
- Check badges in light and dark mode; a badge with a fixed light background can disappear on a dark page.
- Remove badges for services the repository does not use, dead forks, private endpoints, and branches that no longer exist.

The URL patterns for common badges are in [`writing.md`](writing.md#badges).

## Gitmoji and emoji

Emoji give headings and feature lists a visual anchor so readers can scan structure faster. They are orientation and decoration, never information. If every emoji is removed, the README must still be completely understandable.

Rules:

- **One consistent set.** Pick emoji by meaning from the [gitmoji](https://gitmoji.dev/) palette (or the repository's existing emoji style) and use the same emoji for the same kind of section throughout. Do not mix random emoji that only look pretty.
- **Use Unicode emoji in README files.** They render on GitHub, package registries, editors, and terminals. `:shortcode:` forms belong in commit messages and systems that render them; elsewhere they can appear as raw text. Copy the full emoji including variation selectors (`⚡️`, `♿️`, `🛠️`).
- **One emoji per section heading**, placed before the heading text with one space: `## ✨ Features`. Keep the heading text intact and descriptive.
- **Feature bullets may carry emoji when each maps to a meaning** (`⚡️`, `🔒`, `🎨`, `♿️`, `🌐`), but keep prose plain. Do not put emoji on every bullet, sentence, table cell, or command.
- **Never use emoji alone for status or meaning.** Pair with text: "✅ Supported" and "❌ Not supported" in a table with headers. Screen readers announce emoji names, and emoji-only coding fails accessibility.
- **Keep emoji out of commands, code spans, file paths, link text, and alt text.** They are awkward to copy and to hear read aloud.
- **Anchor impact.** GitHub generates heading anchors after stripping emoji, so `## ✨ Features` becomes `#-features` (a leading hyphen). Update TOC links and verify them with a fragment checker, or keep headings emoji-free when the README has no maintained TOC.
- **Match the project's register.** Internal tools, security documents, and formal specs often read better plain. Do not add emoji during a surgical update; when asked to beautify, apply the scheme consistently across the file.

Section picks, chosen by meaning:

| Section | Emoji | Note |
| --- | --- | --- |
| Features | ✨ | New capabilities |
| Installation | 📦 | Package install |
| Quick start, demo | 🚀 | Launch and first run |
| Usage, development | 🛠️ | Tools and scripts |
| Configuration | 🔧 | Configuration files |
| Documentation | 📖 or 📝 | Guides and notes |
| Testing | 🧪 or ✅ | Test suites |
| Security | 🔒 | Security posture and reporting |
| Performance | ⚡️ | Measured performance claims only |
| Accessibility | ♿️ | Accessibility support |
| Localization | 🌐 | Languages and locales |
| Architecture | 🏗️ | System structure |
| FAQ | ❓ | Recurring questions |
| Known issues, troubleshooting | 🐛 | Bugs and workarounds |
| Roadmap, status | 🚧 | Only with real, linked plans |
| Contributing | 🤝 | Community rules and PRs |
| Contributors | 👥 | Credits |
| License | 📄 | License and credits |
| Releases | 🔖 | Version history links |

Most of these come from the official gitmoji set. `📖`, `❓`, and `🤝` are common README conventions outside it; prefer the gitmoji equivalent (`📝`, `💬`, `👥`) when strict gitmoji fidelity matters.

Feature-bullet picks when each item has a meaning:

| Emoji | Meaning |
| --- | --- |
| ⚡️ | Performance, speed, low memory |
| 🔒 | Security, privacy |
| 🎨 | UI, theming, visual quality |
| ♿️ | Accessibility |
| 🌐 | Languages, internationalization |
| 🧪 | Tests, verification |
| 🔧 | Configurability |
| 🧑‍💻 | Developer experience |
| 📱 | Responsive or mobile support |
| 🩺 | Health checks, diagnostics |
| 🦺 | Validation and safety |
| ✈️ | Offline support |
| 🦖 | Backwards compatibility |
| 🧵 | Concurrency |
| 💫 | Motion and transitions |
| 🚩 | Feature flags |

Keep feature lists to three to six items. If an emoji does not add meaning, leave the bullet plain.

## Layout components

| Component | Markdown | Use when |
| --- | --- | --- |
| Centered header | HTML `<p align="center">` with `<h1>` and description | Beautifying any README |
| Table of contents | Short bullet list of anchor links | README has many sections or exceeds roughly 150 lines; GitHub's outline is otherwise enough |
| Alert | `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]` | Information readers must not miss; use sparingly, never as decoration |
| Collapsible content | `<details><summary>...</summary> ... </details>` | Long optional content such as a full flag list, platform variants, or a long FAQ |
| Divider | `---` | Between major modules, sparingly |
| Language switcher | `[English](README.md) \| [简体中文](README.zh-CN.md)` | Translations exist |
| Dark-mode image | `<picture>` with `prefers-color-scheme` | One image cannot read well in both themes |

A compact table of contents for emoji headings:

```markdown
## 📖 Table of contents

- [✨ Features](#-features)
- [📦 Installation](#-installation)
- [🚀 Quick start](#-quick-start)
- [🔧 Configuration](#-configuration)
- [📄 License](#-license)
```

Keep the TOC short (about five to eight entries) and below the value proposition and proof. Verify every anchor with a fragment link checker after headings or emoji change.

An alert, a detail block, and a dark-mode image:

```markdown
> [!TIP]
> Run `acme check openapi.yaml` in CI to catch schema problems before generating.
```

```markdown
<details>
<summary>All configuration options</summary>

| Option | Default | Description |
| --- | --- | --- |
| `--out <dir>` | `src/api` | Output directory |

</details>
```

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
  <img src="./assets/readme/hero-light.svg" alt="acme turns OpenAPI specs into typed TypeScript clients">
</picture>
```

Rules:

- Never hide installation, prerequisites, the quickstart, or safety warnings inside `<details>` or an image.
- Use dividers and alerts sparingly; a page full of emphasis has none left.
- Do not use flag emoji for languages; they represent countries and have accessibility issues. Use text language names.
- Do not build a TOC above the value proposition on a short README. It delays the answer to "what is this?".

## Screenshots and diagrams

- Use real proof: a screenshot, real output, or a diagram from the current product version. Replace stale media; a mockup that shows behavior the app does not have is a false claim.
- Redact customer names, account identifiers, email addresses, tokens, and internal hostnames before committing media.
- Compress images. Crop to the relevant area and control display width with HTML (`<img src="..." width="720" alt="...">`) or by preparing the file at a sensible size. Avoid huge media above the fold.
- Store README visuals under `assets/readme/` with lowercase hyphenated names. Keep generated sources separate from published assets:

  ```text
  assets/readme/
  ├── hero.svg
  ├── screenshot.png
  ├── workflow.svg
  └── source/
      ├── hero-layout.svg
      └── hero-subject.png
  ```

- Reference local assets with relative paths in the repository; published packages need absolute URLs (see [Package registries](#package-registries)).
- For showcase modules, use real artifacts with controlled scale, overlap, rotation, and whitespace; keep reading order obvious. Do not use stock imagery or fake UI as proof.
- Diagrams should explain a relationship, flow, or capability that prose alone makes slow to grasp. GitHub renders Mermaid code fences; use them for short flow, sequence, or entity diagrams, but pair them with a one-sentence explanation because package registries and some renderers show the raw Mermaid code.
- Keep labels in diagrams large and few. Do not draw a diagram that only restates the section title.

## SVG and custom visuals

Custom SVG, PNG, or WebP visuals are optional polish. Create them only when they carry a real communication job: identity, proof, hierarchy, or explanation. If the user wants Markdown-level beautification in a repository with no visual identity or proof, skip custom assets and use the centered header, badges, emoji, and typography.

Before creating an SVG hero, banner, or diagram:

- Derive the palette, motif, and material from the repository itself. Never reuse one template across unrelated projects.
- Use a `1200`-unit-wide `viewBox` for full-width modules. Typical heights are hero `300–420`, section banner `120–170`, and visual explainer `320–760`. Embed with `width="100%"`.
- Include `<title>` and `<desc>` for major visual modules.
- Use a system font stack such as `-apple-system, BlinkMacSystemFont, Segoe UI, PingFang SC, sans-serif`. Do not load external fonts.
- Size type by its rendered size, not by the raw coordinate. GitHub renders full-width content at roughly `900` CSS pixels on desktop, so essential diagram text should be at least `20` SVG units (about `15px`), supporting labels at least `18`, and section titles at least `40`. Check at `360px` mobile width: if required labels fail there, simplify, split the visual, or move detail into Markdown.
- Keep important content away from edges and use one consistent corner radius.
- Supply the visual's own background so it remains readable on GitHub light and dark themes.
- Write alt text that communicates the purpose or value proposition, not "banner".

A minimal project-native hero:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 360" role="img" aria-labelledby="hero-title hero-desc">
  <title id="hero-title">acme</title>
  <desc id="hero-desc">acme turns OpenAPI specs into typed TypeScript clients.</desc>
  <rect width="1200" height="360" rx="24" fill="#0f172a"/>
  <text x="80" y="170" fill="#f8fafc" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, sans-serif" font-size="88" font-weight="700">acme</text>
  <text x="80" y="238" fill="#94a3b8" font-family="-apple-system, BlinkMacSystemFont, Segoe UI, sans-serif" font-size="32">OpenAPI specs in. Typed TypeScript clients out.</text>
</svg>
```

Avoid fragile SVG features that break or disappear on GitHub:

- `<script>` and `foreignObject`
- external stylesheets or web fonts
- essential hover states or animation
- remote image URLs inside the SVG
- filters that create very large or dirty shadows

GitHub does not play animation embedded inside SVG. Keep SVG static and export motion as a GIF instead (see [Motion and GIFs](#motion-and-gifs)).

For hybrid visuals that combine SVG layout with raster material, publish the final composed PNG or WebP instead of an SVG with relative raster references or a massive base64 layer. Keep the editable layout SVG and transparent subject under `assets/readme/source/`.

## Motion and GIFs

Motion is opt-in, never the default. If the user has not asked for animation, stay static.

- GitHub plays GIF animation in READMEs but not animation inside SVG. Keep a static SVG or PNG fallback.
- Make the GIF short (a few seconds), trim the frame rate, and compress it. A heavy GIF above the fold delays the information readers need.
- Motion must communicate behavior, not decorate. Never make essential instructions depend on animation.
- Verify the entry, hold, exit, and loop boundary, and provide the same meaning in alt text and nearby Markdown.

## Accessibility and dark mode

- Keep exactly one H1 and sequential heading levels, even when headings start with emoji.
- Write alt text for every meaningful image; decorative images use empty alt text.
- Emoji and color never carry meaning alone. Pair them with text labels.
- Check contrast on GitHub light and dark page backgrounds. Full-width SVG should bring its own background; screenshots and badges should stay readable in both themes.
- Keep text in images large enough to read at mobile width. Keep commands, warnings, and installation steps in Markdown.
- Avoid ALL CAPS and heavy formatting for emphasis; use headings, bold sparingly, or a short sentence.
- Use text labels for languages, not flag emoji.

## Package registries

Beautification that relies on GitHub HTML may render differently or be stripped on npm, PyPI, and crates.io.

- Keep the description, install command, quickstart, and critical warnings in plain Markdown.
- `<p align="center">`, `<details>`, `<picture>`, GitHub alerts, and some emoji may be stripped or misrendered on registry pages. Verify the live package page after release.
- Use absolute image URLs for images that must appear on a registry page; relative paths break outside the repository.
- Badges usually work because their image URLs are absolute; verify the badge target, not just the image.

See [READMEs on package registries](writing.md#readmes-on-package-registries).

## Beautification workflow

1. **Confirm the scope.** Whole README beautification, or only a visual asset? If the user wants only a hero, banner, or diagram, create the asset under `assets/readme/` and do not reorder README text, embeds, or links without new approval. If the scope is unclear, ask one short question.
2. **Verify the facts first.** Run the normal README workflow: claims, commands, links, versions. Beautification never licenses a new claim. State the audience, one-sentence value, primary proof, first successful action, and visual theme before designing. Never invent adoption, benchmarks, compatibility, testimonials, or product screenshots.
3. **Inspect existing material.** Read the current README, logo, screenshots, examples, design tokens, outputs, and documentation tone. Existing brand identity outranks a new palette.
4. **Choose the smallest effective change.** For an accurate but flat README, start with a centered header, a compact badge row, consistent emoji section markers, a TOC if the file is long, and one piece of real proof. Add a custom SVG or banner only when it has a clear job. Preserve verified content and section order unless the structure fails the first-screen test.
5. **Apply in order.** Header, description, and badges; emoji headings and TOC; proof media; alerts, details, and dividers; optional SVG or GIF. One visual direction throughout.
6. **Preview and verify.** Check the first screen at desktop (~900px) and mobile (~360px) widths, in light and dark mode. Check headings, TOC anchors, image paths, alt text, and links. Run markdownlint (configure allowed HTML) and a link checker with fragment support. If the package is published, check the registry page. Remove decoration that hurts readability or load time.
7. **Report.** State what changed visually, what stayed plain, and what remains unverified. Keep verification notes in `NOTES.md`, the pull request, or the chat, never in the README.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Emoji overload | Emoji on every heading, bullet, and table cell | One emoji per section heading and only meaningful feature bullets; keep prose plain |
| Badge wall pushes description off-screen | Too many static or decorative badges | One compact row of two to six linked, informative, live badges |
| Hero fits any project | A template chosen before understanding the product | Derive motif, palette, and material from real project content; run the remove-the-name test |
| Text unreadable on mobile or dark mode | Tiny SVG type, dense labels, no own background | Use a `1200` viewBox with type sized for a `900px` render, supply a background, and check `360px` and both themes |
| TOC links return 404 | Emoji heading anchors or renamed headings | GitHub strips emoji into a leading hyphen (`#-features`); fix anchors and run a fragment link checker |
| Install command hidden or uncopyable | Command placed in a banner or screenshot | Keep commands in fenced Markdown code blocks |
| Registry page strips the header or media | GitHub-only HTML or relative image URLs | Keep critical content in plain Markdown, use absolute image URLs, and test the registry page |
| Slow or broken media | Oversized PNG/GIF, hotlinked assets, heavy SVG filters | Compress assets, store them under `assets/readme/`, use relative paths in the repository, and avoid heavy filters |
| Fake proof | Stock images, invented metrics, or logos | Use real outputs and verified claims only; remove what cannot be sourced |
| Setup hidden inside `<details>` | Collapsible used for essential content | Keep install, prerequisites, and warnings visible; collapse only long optional reference material |
