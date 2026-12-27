# Agent Skills

A collection of [skills.sh](https://skills.sh)-compatible skills for AI coding
agents. Each skill lives in `skills/<name>/` and can be installed individually or
as a group.

## Install

### All skills

```bash
npx skills add jsdevlab/agents-skills
```

### A specific skill

```bash
npx skills add jsdevlab/agents-skills --skill api-designer
npx skills add jsdevlab/agents-skills --skill changelog-generator
npx skills add jsdevlab/agents-skills --skill changesets
npx skills add jsdevlab/agents-skills --skill editorconfig
npx skills add jsdevlab/agents-skills --skill gh
npx skills add jsdevlab/agents-skills --skill git-workflow
npx skills add jsdevlab/agents-skills --skill github-dependabot
npx skills add jsdevlab/agents-skills --skill github-issue-templates
npx skills add jsdevlab/agents-skills --skill github-labels
npx skills add jsdevlab/agents-skills --skill github-pr-templates
npx skills add jsdevlab/agents-skills --skill license
npx skills add jsdevlab/agents-skills --skill readme
npx skills add jsdevlab/agents-skills --skill release-plz
npx skills add jsdevlab/agents-skills --skill rust-best-practices
npx skills add jsdevlab/agents-skills --skill rust-license-compliance
npx skills add jsdevlab/agents-skills --skill seaorm-2
npx skills add jsdevlab/agents-skills --skill tauri-v2
npx skills add jsdevlab/agents-skills --skill testcontainers-go
npx skills add jsdevlab/agents-skills --skill testcontainers-node
npx skills add jsdevlab/agents-skills --skill testcontainers-python
npx skills add jsdevlab/agents-skills --skill testcontainers-rust
```

The CLI discovers every skill under `skills/`, then lets you choose the skills and
target agents (Claude Code, Cursor, Codex, and others).

### From a local checkout

```bash
npx skills add ./skills                    # all skills
npx skills add ./skills --skill changesets # one skill
```

### As a Claude Code plugin

This repository is also a Claude Code plugin. All twenty-one skills under `skills/`
are auto-discovered.

```bash
/plugin marketplace add jsdevlab/agents-skills
/plugin install agents-skills@agents-skills
```

For local plugin development:

```bash
claude --plugin-dir .
```

### Manual install

Copy a skill directory into one of:

- `~/.claude/skills/<name>/` — available in all projects
- `<your-project>/.claude/skills/<name>/` — available in that project

## CI version policy

CI examples pin every action to a full 40-character commit SHA with a
`# vX.Y.Z` comment, and use a supported Node LTS. GitHub-hosted runners removed
Node 20 on 2026-09-23; do not use Node 20 or action majors that still declare
`runs.using: node20`. JavaScript actions must run on Node 24 or newer.

The pins correspond to current releases, including `actions/checkout` v7.0.1,
`actions/setup-node` v7.1.0, `actions/setup-go` v7.1.0,
`actions/setup-python` v7.1.0, `actions/setup-java` v6.3.0,
`pnpm/setup` v3.2.0 (pnpm 11+), `actions/create-github-app-token` v3.4.0, and
`EndBug/add-and-commit` v11.1.1. `dtolnay/rust-toolchain` is pinned to the
`stable` branch commit; its default `toolchain` input remains `stable`, so it
still installs the latest stable Rust.

## Skills

| Skill | What it does | Requirements |
| --- | --- | --- |
| [`api-designer`](skills/api-designer/SKILL.md) | Design, standardize, review, and evolve REST/JSON API data structures: field naming and casing, IDs, timestamps, money, enums, nullability, request/response schemas, pagination, RFC 9457 errors, versioning, and OpenAPI 3.1 contracts. | An API surface or OpenAPI document to review; optional Redocly/Spectral/Prism and oasdiff for validation |
| [`changelog-generator`](skills/changelog-generator/SKILL.md) | Generate and update changelogs, release notes, and release handover summaries from git commits, merged PRs, diffs, tags, or a change list: Keep a Changelog structure, Conventional Commits classification, SemVer bumps, breaking-change and deprecation entries, known issues and deferred work, and append-only history. | Git history to read; optional `gh` CLI for merged PRs, issues, and GitHub Releases |
| [`changesets`](skills/changesets/SKILL.md) | Create, version, and publish npm packages with Changesets: semver bumps, changelogs, `changeset version` / `changeset publish`, `changesets/action@v2` CI with npm trusted publishing, prereleases, and snapshots. | Node.js 22.11+, 24, or 26+; `@changesets/cli` v3; pnpm `>=10`, npm `>=10.9`, or yarn `>=4.5.2` |
| [`editorconfig`](skills/editorconfig/SKILL.md) | Create and maintain `.editorconfig` files that match a repository's languages and formatters: indentation, line endings, charset, trailing whitespace, final newlines, glob sections, monorepo overrides, Markdown/Makefile/Go exceptions, and alignment with Prettier, rustfmt, gofmt, and Black. Includes `editorconfig-checker` CI/pre-commit validation. | A repository whose editors or formatters need a shared baseline; optional `editorconfig-checker` v4 and Go/Docker for CI |
| [`gh`](skills/gh/SKILL.md) | Use the GitHub CLI for GitHub-side work: prefer `gh` over `git`/web for cloning, forking, syncing, PRs, issues, reviews, comments, releases, Actions, search, and API calls; structured `--json`/`--jq` output, pagination, templates, auth, GHES, and troubleshooting. | `gh` installed and authenticated; a GitHub remote; optional `GH_TOKEN` for automation |
| [`git-workflow`](skills/git-workflow/SKILL.md) | Run a disciplined Git workflow: detect the default branch, never develop on `main`/`master`, create short-lived branches, write Conventional Commits, follow PR and issue templates wherever the repository keeps them, keep commit/PR/issue/review text English, sync and rebase safely, resolve conflicts, review, merge, and clean up. | Git 2.23+; a repository with a protected default branch; optional `gh` CLI and PR/issue templates |
| [`github-dependabot`](skills/github-dependabot/SKILL.md) | Configure and operate GitHub Dependabot: `.github/dependabot.yml`, version and security updates, grouped and multi-ecosystem updates, schedules and cooldowns, monorepo directories, private registries, PR customization, and comment commands. | A GitHub repository with dependency manifests; repository settings access to enable alerts and security updates |
| [`github-issue-templates`](skills/github-issue-templates/SKILL.md) | Build GitHub issue forms and classic templates from project context: `bug_report.yml`, `feature_request.yml`, `config.yml`, validation, project-specific version/platform/log fields, and label references that match the repository. Pairs with `github-labels`. | A GitHub repository with Issues enabled; YAML parser for local validation |
| [`github-labels`](skills/github-labels/SKILL.md) | Design and sync GitHub labels as code: type/status/priority/area taxonomy, colors and descriptions, `gh label` commands, `.github/labels.yml`, and a pinned label-sync workflow with dry-run and safe deletion rules. Pairs with `github-issue-templates`. | GitHub repository write access; optional `gh` CLI; GitHub Actions for automatic sync |
| [`github-pr-templates`](skills/github-pr-templates/SKILL.md) | Design GitHub pull request templates from the repository's review workflow: a default `pull_request_template.md`, multiple templates under `.github/PULL_REQUEST_TEMPLATE/`, query-parameter links, project-specific test plans, issue links, breaking-change notes, and honest handling of labels and checkboxes. Pairs with `github-issue-templates`, `github-labels`, `changesets`, and `release-plz`. | A GitHub repository with pull requests enabled |
| [`license`](skills/license/SKILL.md) | Check and fix license headers and audit dependency licenses with Apache SkyWalking Eyes (`license-eye`): `.licenserc.yaml` configuration, `header check/fix/diff`, `dependency resolve/check`, LICENSE summaries, and GitHub Actions integration. | `license-eye` binary (release archive, `go install`, Homebrew, or Docker); Go 1.27+ if installing from source; Go, Maven, Node/npm/pnpm, Cargo, or Ruby toolchains for dependency checks |
| [`readme`](skills/readme/SKILL.md) | Write, rewrite, audit, beautify, and maintain project READMEs: choose sections by project type, write a clear tagline and copy-pasteable quickstart, polish presentation with badges, centered headers or heroes, gitmoji/emoji section markers, tables of contents, and GitHub-safe visuals, keep monorepo package READMEs linked rather than duplicated, remove stale badges and development records, and verify commands, links, versions, and screenshots. | A repository with manifests, source, and CI to check claims against; optional `lychee` and `markdownlint-cli2` for validation |
| [`release-plz`](skills/release-plz/SKILL.md) | Automate Rust releases with release-plz: release PRs from conventional commits, version bumps, changelogs, `cargo publish`, git tags, and GitHub/GitLab/Gitea releases. Covers `release-plz.toml`, release strategies, and CI setup with the GitHub Action or GitLab CI component. | release-plz 0.4.3+; Rust toolchain; GitHub Actions or GitLab CI; a cargo registry token for publishing |
| [`rust-best-practices`](skills/rust-best-practices/SKILL.md) | Write, review, refactor, and diagnose idiomatic Rust: ownership and borrowing, lifetimes, error handling, type-driven API design, traits and dispatch, closures, macros/const, async/Tokio and concurrency, performance and memory, numeric safety, unsafe/FFI, testing and docs, observability, Cargo/workspace layout, lints, and MSRV. Includes a severity-ranked review table and validation commands. | Rust toolchain with rustfmt and clippy; optional nightly Miri, cargo-deny, cargo-llvm-cov, criterion, proptest, mockall, rstest, insta, and Tokio |
| [`rust-license-compliance`](skills/rust-license-compliance/SKILL.md) | Audit Rust dependency licenses with cargo-deny (`deny.toml`), generate a project LICENSE and per-crate third-party NOTICE files with cargo-about (`about.toml`), keep the two configs aligned, and automate checks plus push-triggered regeneration PRs in CI. Covers workspace-wide LICENSE/NOTICE propagation, dual licenses, Apache NOTICE merging, permissive-only defaults, and advisory schedules. | cargo-deny 0.22+; cargo-about 0.9.3+ with the `cli` feature; bash 4.4+ and jq for the generation script; GitHub Actions with `taiki-e/install-action` for CI |
| [`seaorm-2`](skills/seaorm-2/SKILL.md) | Build Rust database applications with SeaORM 2: dense entities, relations, strongly typed `COLUMN`, CRUD and ActiveModel, nested saves, Entity Loader, transactions, errors, migrations and entity-first schema sync, SQLite/mock testing, and 1.0-to-2.0 changes. | Rust 1.94+; PostgreSQL, MySQL/MariaDB, or SQLite; `sea-orm-cli` 2.x for migrations and entity generation |
| [`tauri-v2`](skills/tauri-v2/SKILL.md) | Build Tauri 2 desktop and mobile apps: Rust commands and IPC, state, windows, `tauri.conf.json`, capabilities/permissions/CSP, official and custom plugins, installers, signing, app stores, auto-updates, GitHub Actions CI, and Learn recipes such as splashscreen, tray, menus, and sidecars. Includes split frontend/Tauri-shell layouts for teams that do not use the official template. | Rust 1.90+ for the updater plugin; Node.js LTS for JavaScript frontends; platform WebView/build toolchain (WebKitGTK 4.1, MSVC/WebView2, or Xcode); Android Studio/Xcode for mobile |
| [`testcontainers-go`](skills/testcontainers-go/SKILL.md) | Write Go integration tests with Testcontainers: postgres/redis/kafka modules, generic containers, Dockerfile builds, wait strategies, networks, `CleanupContainer`/Ryuk, TestMain, build tags, and CI. | Docker or Podman; a Go toolchain matching the module's `go` directive; optional testify |
| [`testcontainers-node`](skills/testcontainers-node/SKILL.md) | Write Node.js/TypeScript integration tests with Testcontainers: PostgreSQL/Redis modules, `GenericContainer`, Dockerfile builds, wait strategies, networks, Docker Compose, cleanup/reuse, and CI. | Docker or Podman; Node.js 22.22+ for the current package; a test runner such as Jest or Vitest |
| [`testcontainers-python`](skills/testcontainers-python/SKILL.md) | Write Python integration tests with Testcontainers: `PostgresContainer`/`RedisContainer`, `DockerContainer`, `DockerImage` builds, structured wait strategies, networks, Docker Compose, pytest fixtures, Ryuk, and CI. | Docker or Podman; Python 3.10+; `testcontainers` with the module extras |
| [`testcontainers-rust`](skills/testcontainers-rust/SKILL.md) | Write Rust integration tests with Testcontainers: `testcontainers-modules`, `GenericImage`/`GenericBuildableImage`, async/blocking runners, structured wait strategies, networks, Docker Compose, RAII cleanup, and CI. | Docker or Podman; Rust 1.89+; `testcontainers` plus `testcontainers-modules` features |

## Repository layout

The Claude Code plugin manifest lives in `.claude-plugin/`:

```text
.claude-plugin/
├── plugin.json
└── marketplace.json
```

The skills themselves remain under `skills/`:

```text
skills/
├── api-designer/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── data-modeling.md
│       ├── request-response.md
│       ├── pagination-filtering.md
│       ├── errors.md
│       ├── versioning-evolution.md
│       └── openapi-contracts.md
├── changelog-generator/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── format.md
│       ├── writing.md
│       ├── versioning.md
│       ├── sources.md
│       └── tooling.md
├── changesets/
│   ├── SKILL.md
│   └── references/
│       ├── cli.md
│       ├── config.md
│       ├── ci-automation.md
│       ├── prereleases-and-snapshots.md
│       └── troubleshooting.md
├── editorconfig/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── syntax.md
│       ├── recipes.md
│       └── validation.md
├── gh/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── commands.md
│       ├── pr-workflow.md
│       ├── issues-and-content.md
│       ├── output-and-api.md
│       ├── auth-and-enterprise.md
│       └── troubleshooting.md
├── git-workflow/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── branching-and-sync.md
│       ├── commits.md
│       ├── pr-and-issues.md
│       ├── review-merge-release.md
│       └── safety-and-recovery.md
├── github-dependabot/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── configuration.md
│       ├── recipes.md
│       └── operations.md
├── github-issue-templates/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── forms.md
│       ├── classic-and-config.md
│       ├── design.md
│       └── troubleshooting.md
├── github-labels/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── taxonomy.md
│       ├── cli-and-api.md
│       ├── sync-action.md
│       └── template-integration.md
├── github-pr-templates/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── design.md
│       ├── layout-and-selection.md
│       ├── examples.md
│       └── troubleshooting.md
├── license/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── configuration.md
│       ├── cli.md
│       ├── dependency-licenses.md
│       ├── ci.md
│       └── troubleshooting.md
├── readme/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── structure.md
│       ├── templates.md
│       ├── writing.md
│       ├── updating.md
│       └── validation.md
├── release-plz/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── configuration.md
│       ├── cli.md
│       ├── github-actions.md
│       ├── gitlab-ci.md
│       ├── changelog-and-semver.md
│       └── troubleshooting.md
├── rust-best-practices/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── ownership-and-borrowing.md
│       ├── types-and-api-design.md
│       ├── error-handling.md
│       ├── async-and-concurrency.md
│       ├── performance-and-memory.md
│       ├── testing-and-documentation.md
│       ├── project-layout-and-tooling.md
│       └── unsafe-and-ffi.md
├── rust-license-compliance/
│   ├── SKILL.md
│   ├── assets/
│   │   ├── about.toml
│   │   ├── deny.toml
│   │   ├── LICENSE-dual.txt
│   │   └── licenses/
│   │       ├── Apache-2.0.txt
│   │       ├── BSD-2-Clause.txt
│   │       ├── BSD-3-Clause.txt
│   │       ├── ISC.txt
│   │       ├── MIT.txt
│   │       └── MPL-2.0.txt
│   ├── evals/
│   │   └── evals.json
│   ├── references/
│   │   ├── cargo-deny.md
│   │   ├── cargo-about.md
│   │   ├── workspace-artifacts.md
│   │   ├── ci.md
│   │   └── troubleshooting.md
│   └── scripts/
│       └── rust-license-files.sh
├── seaorm-2/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── entities-and-relations.md
│       ├── crud-and-queries.md
│       ├── transactions-errors-testing.md
│       ├── migrations-and-schema.md
│       └── features-and-seaorm2.md
├── tauri-v2/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── development.md
│       ├── configuration.md
│       ├── security.md
│       ├── plugin-usage.md
│       ├── plugin-development.md
│       ├── distribution.md
│       ├── ci.md
│       ├── tutorials.md
│       └── troubleshooting.md
├── testcontainers-go/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── modules.md
│       ├── containers-and-waiting.md
│       ├── networking-and-compose.md
│       └── ci-and-troubleshooting.md
├── testcontainers-node/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── modules.md
│       ├── containers-and-waiting.md
│       ├── networking-and-compose.md
│       └── ci-and-troubleshooting.md
├── testcontainers-python/
│   ├── SKILL.md
│   ├── evals/
│   │   └── evals.json
│   └── references/
│       ├── modules.md
│       ├── containers-and-waiting.md
│       ├── networking-and-compose.md
│       └── ci-and-troubleshooting.md
└── testcontainers-rust/
    ├── SKILL.md
    ├── evals/
    │   └── evals.json
    └── references/
        ├── modules.md
        ├── containers-and-waiting.md
        ├── networking-and-compose.md
        └── ci-and-troubleshooting.md
```

Packaged `.skill` artifacts and other build output under `dist/` are local only and
are git-ignored.

## Adding a new skill

1. Create `skills/<name>/SKILL.md` with the required frontmatter:

   ```markdown
   ---
   name: <name>
   description: What this skill does and when to use it
   ---
   ```

2. Put deeper documentation in `skills/<name>/references/` so `SKILL.md` stays focused.
3. Keep the skill name lowercase and hyphenated.
4. Verify discovery:

   ```bash
   npx skills add ./skills --list
   ```

5. The Claude Code plugin discovers the same `skills/` tree. After adding or
   renaming a skill, run `claude plugin validate .`.

## Publishing checklist

- [ ] Commit and push `.claude-plugin/` and `README.md` to `jsdevlab/agents-skills` on GitHub
- [ ] Verify `npx skills add ./skills --list` lists every skill
- [ ] Run `claude plugin validate .` and resolve any errors
- [ ] Keep the version in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` in sync
- [x] Include the MIT `LICENSE`
- [ ] Optionally add the skills.sh badge:
      `[![skills.sh](https://skills.sh/b/jsdevlab/agents-skills)](https://skills.sh/jsdevlab/agents-skills)`

## License

[MIT](LICENSE) © 2026 jsdevlab
