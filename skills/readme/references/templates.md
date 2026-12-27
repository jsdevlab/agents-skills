# README templates

Copy the skeleton closest to the project type, delete sections that do not apply, and replace every placeholder. These are starting points, not a required order: a small library can drop most of the section headings, and a complex app may need extra ones. The skeletons target repository-hosted READMEs; if the file is also shown on a package registry, check [READMEs on package registries](writing.md#readmes-on-package-registries).

The skeletons are plain by design. To add a centered header, consistent gitmoji or emoji section headings, a badge row, a table of contents, or real visuals, read [`beautifying.md`](beautifying.md) and use the [Beautified README](#beautified-readme) layer.

## Contents

- [Library](#library)
- [CLI](#cli)
- [Web, desktop, or mobile app](#web-desktop-or-mobile-app)
- [Service or API](#service-or-api)
- [Monorepo root](#monorepo-root)
- [Package README in a monorepo](#package-readme-in-a-monorepo)
- [Skill collection or plugin](#skill-collection-or-plugin)
- [Template or boilerplate](#template-or-boilerplate)
- [Internal tool](#internal-tool)
- [Beautified README](#beautified-readme)

## Library

````markdown
# package-name

A small, dependency-free parser for <format> that turns <input> into <output>.

[![npm version](https://img.shields.io/npm/v/package-name.svg)](https://www.npmjs.com/package/package-name)
[![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Installation

```bash
npm install package-name
```

## Quick start

```ts
import { parse } from "package-name";

const result = parse("input");
console.log(result); // { ... }
```

## Documentation

- [API reference](https://example.com/docs)
- [Examples](examples/)

## Compatibility

- Node.js 22 or newer (see `engines` in `package.json`)
- ESM and CommonJS

## Development

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
npm install
npm test
```

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
````

## CLI

````markdown
# tool-name

A single-binary CLI that validates <thing> before deployment.

```console
$ tool-name check ./data
✓ 12 files checked, 0 problems
```

## Installation

```bash
brew install OWNER/tap/tool-name
```

Or build from source with Rust 1.85+:

```bash
cargo install tool-name
```

## Usage

```bash
tool-name check ./data
tool-name fmt ./data --write
```

| Command | What it does |
| --- | --- |
| `tool-name check <path>` | Report problems without modifying files |
| `tool-name fmt <path> [--write]` | Rewrite files in place |
| `tool-name --help` | List every command and flag |

## Configuration

| Option | Default | Description |
| --- | --- | --- |
| `--config <path>` | `tool.config.json` | Configuration file |
| `NO_COLOR` | unset | Disable colored output |

See [docs/configuration.md](docs/configuration.md) for the full reference.

## License

[MIT](LICENSE)
````

## Web, desktop, or mobile app

````markdown
# App name

A <web/desktop/mobile> app for <audience> to <outcome>.

![Screenshot of the dashboard](docs/screenshot.png)

## Features

- <Outcome one>
- <Outcome two>
- <Outcome three>

## Requirements

- Node.js 22 or newer
- pnpm 10 or newer
- Docker 27+ (optional, for containerized runs)

## Run locally

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
cp .env.example .env
pnpm install
pnpm dev
```

Open <http://localhost:3000> and sign in with the seeded development account.

## Configuration

Copy `.env.example` to `.env` and fill in the values. See [docs/configuration.md](docs/configuration.md).

## Documentation

- [User guide](docs/guide.md)
- [Architecture](docs/architecture.md)

## License

[MIT](LICENSE)
````

## Service or API

````markdown
# Service name

A hosted API that <capability> for <audience>.

## Quick start

```bash
export API_KEY="<your-key>"
curl -s https://api.example.com/v1/items \
  -H "Authorization: Bearer $API_KEY"
```

```json
{"items": [], "next_cursor": null}
```

## Authentication

Create a key in the dashboard and send it as a bearer token. Keys are scoped per environment; see [docs/auth.md](docs/auth.md).

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/v1/items` | List items |
| `POST` | `/v1/items` | Create an item |
| `GET` | `/v1/items/{id}` | Fetch one item |

The full schema lives in [openapi.yaml](openapi.yaml).

## Limits and support

- 100 requests per second per key
- 30-day retention for request logs
- Support: <https://example.com/support>

## License

[MIT](LICENSE)
````

## Monorepo root

````markdown
# Repository name

A monorepo for <product>: a web dashboard, an API, and shared packages.

## What's inside

<!-- Every package has its own README. Link it here; keep package-specific ports, URLs, and usage in that README. -->

| Path | Description | README |
| --- | --- | --- |
| [`apps/web`](apps/web) | Customer dashboard | [README](apps/web/README.md) |
| [`apps/api`](apps/api) | Public API and background jobs | [README](apps/api/README.md) |
| [`packages/ui`](packages/ui) | Shared React components | [README](packages/ui/README.md) |
| [`packages/config`](packages/config) | Shared lint, TypeScript, and build config | [README](packages/config/README.md) |

## Requirements

- Node.js 22 or newer
- pnpm 10 or newer

## Setup

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
pnpm install
pnpm build
```

## Common commands

```bash
pnpm dev        # run all apps in development
pnpm test       # run every package's tests
pnpm lint       # lint the workspace
pnpm --filter @scope/web dev  # run one package
```

## Documentation

- [Architecture](docs/architecture.md)
- [Contributing](CONTRIBUTING.md)

## License

[MIT](LICENSE)
````

## Package README in a monorepo

Every package or module gets its own README. The root README links it; this file owns the package-specific details.

````markdown
# @scope/package-name

One sentence: what this package does and who uses it.

## Installation

```bash
pnpm add @scope/package-name
```

## Usage

```ts
import { thing } from "@scope/package-name";
```

## Development

```bash
pnpm --filter @scope/package-name test
```

Package-specific ports, URLs, and commands belong here, not in the root README.

See the [repository README](../../README.md) for workspace setup and shared prerequisites.

## License

[MIT](../../LICENSE)
````

## Skill collection or plugin

````markdown
# Collection name

A collection of <thing> for <audience>, installable individually or as a group.

## Installation

<!-- Use the collection's real installation method: skills.sh, a plugin marketplace, a package manager, etc. This example uses skills.sh. -->

```bash
npx skills add OWNER/REPO
```

Install one item:

```bash
npx skills add OWNER/REPO --skill name
```

## Contents

| Item | What it does |
| --- | --- |
| [`name`](skills/name/SKILL.md) | <One phrase describing the outcome> |
| [`other`](skills/other/SKILL.md) | <One phrase describing the outcome> |

## Requirements

- <Runtime or tool version>
- <Optional external tool used by some items>

## License

[MIT](LICENSE)
````

## Template or boilerplate

````markdown
# Template name

A starter for <kind of project> with <what is already wired up>.

## Use this template

1. Click **Use this template** on GitHub, or clone the repository.
2. Rename the package in `package.json` (and any other manifest).
3. Replace this README with one for your project.

```bash
git clone https://github.com/OWNER/REPO.git my-project
cd my-project
npm install
npm run dev
```

## What's included

- <Included capability>
- <Included capability>
- <Included capability>

## Requirements

- Node.js 22 or newer

## First steps

- [ ] Update the package name and description
- [ ] Replace the placeholder page content
- [ ] Configure CI secrets
- [ ] Review the license

## License

[MIT](LICENSE)
````

## Internal tool

````markdown
# Tool name

An internal tool that <outcome> for <team or audience>.

## Owner

- Team: <team name>
- Contact: <channel or on-call link>

## Access

- VPN or network requirement: <requirement>
- Credentials: <where to request them>

## Run

```bash
<command>
```

## Data handling

<What the tool reads, stores, and logs; retention; redaction rules.>

## Runbook

- [Incident runbook](docs/runbook.md)
- [Dashboard](https://example.com/dashboard)

## License

Internal use only.
````

## Beautified README

Apply this visual layer on top of the template that fits the project. Keep only what the repository can support: every badge points at a real target, every screenshot shows the current product, and every claim is verified. Delete any element the project cannot back up.

````markdown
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

## 📖 Table of contents

- [✨ Features](#-features)
- [📦 Installation](#-installation)
- [🚀 Quick start](#-quick-start)
- [🔧 Configuration](#-configuration)
- [📄 License](#-license)

## ✨ Features

- ⚡ **Handles large specs without buffering.** Streams a 1 GB spec in under 2 s on a 2-core VM.
- 🔒 **Validates before generating.** Fails on schema errors instead of writing a broken client.
- 🎨 **Readable output.** Deterministic formatting keeps generated types diff-friendly.

## 📦 Installation

```bash
npm install -D acme
```

## 🚀 Quick start

```bash
npx acme generate openapi.yaml --out src/api
```

Expected output:

```text
Generated src/api/client.ts (312 lines)
```

## 🔧 Configuration

| Option | Default | Description |
| --- | --- | --- |
| `--out <dir>` | `src/api` | Output directory |
| `--strict` | off | Fail on schema warnings |

> [!TIP]
> Run `npx acme check openapi.yaml` in CI to catch schema problems before generating.

## 📄 License

[MIT](LICENSE)
````

Notes:

- The header uses HTML for centering; keep one H1 and keep the description in text.
- Emoji headings produce leading-hyphen anchors (`#-features`); run a fragment link checker on the TOC.
- The TOC is optional for short READMEs; GitHub already shows an outline.
- Replace the example claims, numbers, badges, and hero with real, verified project facts. Remove the hero when there is no project-native visual.
