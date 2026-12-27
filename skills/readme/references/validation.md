# Validating a README

A README is executable documentation only if its commands run. Validation has levels: reading for consistency, executing the commands, checking links and rendering, and following the README from a clean checkout. Do as many levels as the environment allows, and say which ones you skipped.

## Contents

- [Verification levels](#verification-levels)
- [Clean-checkout test](#clean-checkout-test)
- [Command audit](#command-audit)
- [Link checking](#link-checking)
- [Markdown linting](#markdown-linting)
- [Rendering check](#rendering-check)
- [Consistency checks](#consistency-checks)
- [Privacy scan](#privacy-scan)
- [Development-record scan](#development-record-scan)
- [CI automation](#ci-automation)
- [Review checklist](#review-checklist)
- [What cannot be automated](#what-cannot-be-automated)

## Verification levels

| Level | What it proves | Cost |
| --- | --- | --- |
| Static | Names, versions, paths, links, and code blocks are internally consistent | Low |
| Executed | The documented commands work in this environment | Medium |
| Rendered | The Markdown displays correctly on GitHub | Low |
| Fresh | A new user can follow the README from a clean checkout | High |

Static checks catch most drift. The clean-checkout test catches the failures that matter most to users. When time is limited, run the clean-checkout test on the quickstart first.

## Clean-checkout test

Clone into a temporary directory and follow the README exactly, in a fresh shell without relying on existing caches, global packages, or configuration.

```bash
tmpdir="$(mktemp -d)"
git clone --depth 1 <repo-url> "$tmpdir/repo"
cd "$tmpdir/repo"
```

PowerShell:

```powershell
$tmp = Join-Path $env:TEMP ("readme-check-" + [guid]::NewGuid())
git clone --depth 1 <repo-url> $tmp
Set-Location $tmp
```

Rules:

- Run every step in the README's order. Do not skip a step because you know a shortcut.
- Note the first step that fails or is ambiguous, and the missing prerequisite that caused it.
- If a step needs credentials or an external service, verify everything up to that point and mark the rest unverified.
- Record how long the quickstart takes. If first success takes more than about ten minutes for a small project, the quickstart is too heavy.
- Delete the temporary checkout when done, unless the user wants to inspect it.

## Command audit

List every fenced block and classify it:

| Type | Action |
| --- | --- |
| Runnable | Execute it. Includes install, build, test, and CLI examples. |
| Illustrative | Check that the flags, paths, and API names exist in the source or `--help` output. |
| Placeholder | Check that the placeholder is explained and the command shape is correct. |
| Output | Compare with real output; update the sample if it is misleading. |

For CLIs, run `--help`, `--version`, and each documented subcommand. For libraries, compile or run the smallest example in a scratch file. For configuration, load the sample config through the real parser.

A command that only works because of a local environment variable, a globally installed tool, or a previously built artifact is not verified.

## Link checking

Use a link checker that handles both remote URLs and local files:

```bash
# Install one of:
brew install lychee
cargo install lychee
# or download a release binary from https://github.com/lycheeverse/lychee

lychee README.md
```

Useful modes:

```bash
lychee --offline README.md            # local file links only
lychee --include-fragments README.md  # check heading anchors too
lychee --max-concurrency 4 README.md  # be gentle with remote servers
```

`markdown-link-check` is a Node-based alternative:

```bash
npx markdown-link-check README.md
```

Rules:

- Relative links resolve from the directory containing the README: root README links are relative to the repository root, and package README links are relative to the package directory. Verify the target path exists at the current commit.
- GitHub heading anchors are generated from the heading text: lowercase, spaces to hyphens, most punctuation removed, and duplicate headings get `-1`, `-2`, and so on. Emoji are stripped, leaving a leading hyphen when a heading starts with an emoji (`## ✨ Features` becomes `#-features`). Prefer linking to a file when the anchor is likely to change.
- Follow redirects and prefer the canonical destination.
- Treat external failures carefully: a timeout is not proof that a link is dead. Retry before changing it, and do not silently remove a working link because a server was briefly down.
- If an external resource requires authentication, say so next to the link rather than removing it.
- Check images as well as hyperlinks; a missing image path renders as a broken image.

## Markdown linting

Run the repository's linter if it has one; otherwise use markdownlint:

```bash
npx markdownlint-cli2 "README.md"
```

Apply safe fixes only when the user asked for formatting changes:

```bash
npx markdownlint-cli2 --fix "README.md"
```

Rules that matter for READMEs:

| Rule | Why it matters |
| --- | --- |
| MD001 heading-increment | Skipped levels break the document outline |
| MD025 single-title | More than one H1 confuses navigation and anchors |
| MD040 fenced-code-language | Untagged blocks lose syntax highlighting |
| MD041 first-line-heading | Ensures the document starts with a title rather than frontmatter or badges |
| MD051 link-fragments | Catches anchors that no longer match a heading |
| MD033 no-inline-html | Too much raw HTML hurts portability and accessibility | Beautified READMEs legitimately use small HTML blocks (`<p align="center">`, `<details>`, `<picture>`); allow those elements in the linter config instead of dropping the visual layer |
| MD034 no-bare-urls | Bare URLs may not link consistently and are poor link text |
| MD013 line-length | Often disabled for READMEs; prose lines are fine long, code lines are not |

If the repository uses Prettier for Markdown:

```bash
npx prettier --check README.md
```

Prettier normalizes tables and can wrap prose when configured; run it only when the repository already enforces it, and review the diff rather than applying it blindly.

## Rendering check

- Open the file on GitHub, in a pull request preview, or in the editor's Markdown preview.
- Check the first screen: title, description, badges, and the first call to action.
- Check narrow width: long commands, wide tables, and images should not force horizontal scrolling.
- Check that code blocks show a copy button and that copying yields a runnable command.
- Check that tables render with header rows and that alerts render as alerts.
- Check that relative links and images resolve in the rendered view.
- If the package is published, open its registry page and repeat the image and link checks; relative paths that work on GitHub often break there.
- Check dark mode when the project supports it, especially screenshots and badges.
- Check the visual layer: centered header and badge row render, badges resolve in light and dark mode, and the description and first action stay above the fold on desktop and mobile.
- Check every emoji renders (no tofu boxes), carries no meaning alone, and does not break heading anchors or TOC links.
- Check SVG/PNG assets at GitHub content width (~900px) and mobile width (~360px), in light and dark mode; text inside images is legible and repeated in Markdown.
- Check `<details>` and alert blocks render; nothing critical (install, prerequisites, warnings) is hidden inside a disclosure or an image.
- Check the document outline: one H1, sensible H2s, no accidental headings created by `#` inside code blocks.

## Consistency checks

Cross-check the README against the repository rather than reading it in isolation:

| Item | Compare with |
| --- | --- |
| Project name | Repository name, manifest `name`, package registry |
| Version | Manifest, latest release tag, registry |
| License | `LICENSE`, manifest `license` field |
| Runtime version | `engines`, `rust-version`, `requires-python`, CI matrix |
| Package manager | Lockfile, `packageManager`, CI install step |
| Install command | Manifest, CI, published package |
| Scripts | `package.json` scripts, `Makefile`, `justfile`, task runner |
| Paths | Repository tree |
| Environment variables | `.env.example`, config schema, source defaults |
| Ports and URLs | Compose files, development server config |
| Badges | Workflow files, release targets, license |
| Counts | The actual catalog, package list, or command list |
| Feature claims | Source, tests, CLI `--help`, release notes |
| Registry rendering | The package page on npm, PyPI, or crates.io: install command, images, and links |

A README can be internally consistent and still wrong. The comparison with the repository is what catches drift.

## Privacy scan

Search for material that must not be public:

```bash
rg -n -i "token|secret|password|api[_-]?key|BEGIN (RSA|EC|OPENSSH|PGP)? ?PRIVATE KEY" README.md docs assets
```

Treat matches as prompts for review, not automatic failures: a documented `API_KEY` variable name is fine; a value is not.

Also inspect:

- screenshots for names, email addresses, account IDs, internal hostnames, and tokens;
- example URLs for private domains or internal IP addresses;
- sample configuration files for real credentials;
- logs for personal data;
- contributor examples that include a real person's information without consent.

Replace real values with obvious placeholders and explain them.

## Development-record scan

The README should not contain development or testing records. Search for the usual markers:

```bash
rg -n -i "not (run|tested|verified)|tests? (were )?not|TODO|WIP|stub|placeholder|verified with|ran (cargo|npm|pnpm|pytest)" README.md
```

Treat matches as prompts for review. A product-level "alpha" status is fine; test output, command transcripts, "not verified" notes, and stub disclosures belong in `NOTES.md`, the pull request, or the issue tracker.

## CI automation

When the user asks to automate README checks:

- Run markdownlint and a link checker on pull requests that touch Markdown files.
- Check local file links as a blocking failure; treat remote link failures as blocking only after retries, or as warnings if the upstream is flaky.
- Keep permissions minimal, typically `contents: read`.
- Pin third-party actions to a full commit SHA in repositories that require it, and keep the version comment current. Do not paste an action reference you have not verified.
- Cache the link checker or use the repository's existing toolchain rather than adding a new runtime.
- Keep the workflow out of unrelated paths so it does not run on every push.
- Do not let a documentation check block a security fix; mark it appropriately in branch protection.

## Review checklist

Ask each reader's question:

**Newcomer**

- [ ] Can I tell what this is, who it is for, and whether it applies to me within one screen?
- [ ] Is the project's maturity and support status clear?
- [ ] Does the visual presentation help me find the value and first action, or push them below badges and banners?

**User**

- [ ] Are prerequisites exact and complete?
- [ ] Does the quickstart produce a visible result?
- [ ] Do the commands, flags, paths, and configuration keys work as written?
- [ ] Are errors and limitations documented where I will encounter them?

**Contributor**

- [ ] Can I find build, test, and lint commands?
- [ ] Is the contribution process linked rather than duplicated?
- [ ] Is the project structure explained enough to navigate?

**Maintainer**

- [ ] Will this README still be true after the next release?
- [ ] Are volatile facts linked to a source of truth instead of copied?
- [ ] Does the README contain any test output, command transcripts, "not verified" notes, stub disclosures, TODOs, or WIP records?
- [ ] If the package is published, does the registry page render the install command, images, and links correctly?
- [ ] Is there anything here that should be in another document?

## What cannot be automated

Some of the most important qualities need human judgment:

- whether the description is accurate and pitched at the right audience;
- whether the feature list reflects what matters to users;
- whether the quickstart is understandable to someone who does not know the project;
- whether screenshots are current and representative;
- whether the tone fits the community;
- whether the visual direction fits the project and emoji clarify rather than distract;
- whether a translation is accurate and current.

Do not present static checks as proof that the README is good. Report what was verified, what was not, and what still needs a maintainer's review.
