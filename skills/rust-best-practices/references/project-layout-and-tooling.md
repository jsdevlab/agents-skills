# Project layout and tooling

A Rust project's structure is part of its API. Crate boundaries, visibility, features, MSRV, and lint policy determine what users can depend on and what the compiler will catch. Set these deliberately before the codebase grows.

## Contents

- [Crates and modules](#crates-and-modules)
- [lib and main](#lib-and-main)
- [Module layout](#module-layout)
- [Visibility](#visibility)
- [Workspaces](#workspaces)
- [Features](#features)
- [MSRV](#msrv)
- [Cargo metadata](#cargo-metadata)
- [Lints](#lints)
- [CI](#ci)
- [Supply chain](#supply-chain)
- [Observability](#observability)
- [Release and semver](#release-and-semver)
- [Checklist](#checklist)

## Crates and modules

Use modules by default. Split into separate crates when you need:

- independent versioning or publishing;
- a hard compile-time boundary;
- feature isolation that must not leak across the whole project;
- reuse by another project without pulling in the application.

Do not split a small project into many crates "for cleanliness". Every crate boundary adds a public API, a version, and a dependency edge.

## lib and main

Keep `main.rs` thin: parse arguments, initialize telemetry, call into `lib.rs`, and map errors to an exit code.

```rust
// src/main.rs
fn main() -> anyhow::Result<()> {
    my_app::run()
}
```

```rust
// src/lib.rs
pub fn run() -> anyhow::Result<()> {
    // application logic, testable without a process
    Ok(())
}
```

Benefits: the application logic is testable as a library, integration tests can call it, and the binary stays small.

## Module layout

Organize by domain or feature, not by type:

```text
src/
├── lib.rs
├── main.rs
├── auth/
│   ├── mod.rs
│   ├── token.rs
│   └── middleware.rs
├── orders/
│   ├── mod.rs
│   ├── model.rs
│   └── service.rs
└── config.rs
```

- A module owns its types, functions, and tests.
- Keep `lib.rs` as the public facade: declare modules and re-export the intended API.
- For a multi-file module, either `auth/mod.rs` or `auth.rs` plus `auth/` works; pick one style and stay consistent.
- Put multiple binaries in `src/bin/`; each gets its own `main`.
- Keep `build.rs` minimal, deterministic, and idempotent; it runs on every build.

## Visibility

- Private by default.
- `pub(crate)` for internal sharing across modules.
- `pub(super)` for parent-only access.
- `pub` only for the actual public API.
- Re-export intentionally:

```rust
pub mod auth;
pub use auth::AuthMiddleware;
```

- Avoid `pub use module::*`; explicit re-exports keep the public surface auditable.
- A `prelude` module is useful for a large library with many common imports; keep it small and documented.

## Workspaces

Use a workspace for multiple related crates:

```toml
[workspace]
members = ["crates/*"]
resolver = "3" # MSRV-aware resolution; use the resolver that matches your edition

[workspace.package]
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"
repository = "https://github.com/OWNER/REPO"

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

A member opts in:

```toml
[package]
name = "my-crate"
version = "0.1.0"
edition.workspace = true
rust-version.workspace = true
license.workspace = true
repository.workspace = true

[dependencies]
serde.workspace = true
```

Workspace dependencies keep versions consistent without forcing every crate to upgrade at once. Workspace lints keep the lint policy consistent.

## Features

- Features are additive: enabling a feature must not remove or break existing behavior.
- Do not create mutually exclusive features that silently change semantics; use separate crates or explicit configuration instead.
- Make optional integrations (`serde`, `tracing`, TLS backends) opt-in.
- Use `dep:` to avoid implicit features when the dependency name should not be a public feature:

```toml
[features]
default = []
serde = ["dep:serde"]
test-util = []
```

- Feature-gate test utilities and mocks behind `test-util`; do not expose them in production builds.
- Test the feature matrix in CI (`--all-features` and `--no-default-features` at minimum).
- Document each feature in the crate docs or README.

## MSRV

Declare the minimum supported Rust version:

```toml
[package]
rust-version = "1.85"
```

- Test the MSRV in CI with `cargo +1.85 check --all-features`.
- Use the MSRV-aware resolver (`resolver = "3"` for 2024-edition workspaces) so dependency resolution respects `rust-version`.
- Do not use a newer language or library feature without raising the MSRV and documenting the change.
- Raising the MSRV is a semver-relevant change for a library; announce it in the release notes.

## Cargo metadata

For a publishable crate, fill the fields users and registries rely on:

```toml
[package]
name = "my-crate"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "One sentence describing what the crate does"
license = "MIT OR Apache-2.0"
repository = "https://github.com/OWNER/REPO"
readme = "README.md"
keywords = ["parser", "config"]
categories = ["parser-implementations"]
```

- Use a standard SPDX license expression.
- Keep the description a single sentence; it appears in search results.
- Add `documentation`, `homepage`, and `authors` only when they add value.
- Run `cargo package --list` and `cargo publish --dry-run` before publishing.

## Lints

Configure lints once at the workspace level and enforce them in CI:

```toml
[workspace.lints.rust]
unsafe_op_in_unsafe_fn = "deny"
missing_docs = "warn"

[workspace.lints.clippy]
all = "warn"
pedantic = { level = "warn", priority = -1 }
```

A member opts in:

```toml
[lints]
workspace = true
```

Guidelines:

- Keep Clippy's default groups on. `correctness` should be deny; `suspicious`, `style`, `complexity`, and `perf` should be warn, and CI should fail on warnings.
- Enable `pedantic` selectively. The whole group is noisy; use it to find real issues, not to force a style.
- Use `#[expect(lint, reason = "...")]` for a local, documented suppression. Prefer it to `#[allow]`; the compiler warns when the lint stops firing.
- Enable `unexpected_cfgs` to catch feature-gate typos.
- Deny warnings in CI. Use `[build] rustflags = ["-D", "warnings"]` sparingly; it applies to all crates, including dependencies. Prefer `cargo clippy -- -D warnings` for the local workspace.
- For a library, `missing_docs` should be warn or deny.

## CI

A reliable baseline:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features
cargo test --no-default-features
cargo test --doc
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
cargo +1.85 check --all-features   # MSRV, if declared
```

Add as needed:

```bash
cargo +nightly miri test           # pure-Rust unsafe subset; Miri cannot run real FFI calls
cargo llvm-cov --fail-under-lines 80
cargo deny check                   # licenses, advisories, sources
cargo semver-checks                # published crates
cargo audit                        # advisory database
```

Pin third-party actions to a full commit SHA when the repository requires it, set minimal `permissions`, and cache the toolchain and registry. Keep CI fast enough that contributors run it before pushing.

## Supply chain

- Run `cargo audit` or `cargo deny check advisories` on a schedule and on dependency changes.
- Use `cargo tree -d` to find duplicate versions that may bloat the binary or split types.
- Review new dependencies for maintenance, license, and unsafe usage; a small dependency can still be a large risk.
- Use your dependency bot's cooldown (for example, Renovate's `minimumReleaseAge`) to avoid adopting brand-new releases before they have been tested by others.
- Commit `Cargo.lock` for binaries and applications; libraries may omit it, but CI should test with `--locked` when a lockfile exists.

## Observability

- Use `tracing` for structured, span-aware diagnostics in services and libraries; avoid `println!` and bare `log` in production paths.
- Libraries emit through the `tracing`/`log` facade and never install a subscriber; the application decides the subscriber, format, and filters.
- Record structured key-value fields rather than interpolating values into the message string.
- Use `#[tracing::instrument]` or explicit spans to attach request/task context, especially across `.await`.
- Use levels meaningfully and filter with `EnvFilter`/`RUST_LOG`.
- Log an error once, at the boundary that handles it, with its full source chain. Do not log and return at every layer.
- Redact secrets and personal data before they reach a log; never log tokens, passwords, or full request bodies.
- Keep hot paths cheap: avoid one event per item in inner loops and avoid allocating per event when a static message suffices.

## Release and semver

- Use `cargo semver-checks` to catch accidental breaking changes in public APIs.
- Treat public types, traits, error variants, feature names, and MSRV as part of the contract.
- `#[non_exhaustive]` gives you room to add enum variants and struct fields.
- Sealed traits prevent downstream implementations from becoming a semver liability.
- Write release notes that name breaking changes, MSRV changes, and new features.
- Test the packaged crate (`cargo package`, `cargo publish --dry-run`) before publishing.

## Checklist

- [ ] `main.rs` is thin; application logic lives in `lib.rs` or a library crate.
- [ ] Modules are organized by domain, and the public surface is intentionally re-exported.
- [ ] Internal items use `pub(crate)` or `pub(super)`, not `pub`.
- [ ] Workspace dependencies and lints are shared where a workspace exists.
- [ ] Features are additive and tested in CI.
- [ ] MSRV is declared and tested.
- [ ] Cargo metadata is complete for publishable crates.
- [ ] Clippy, rustfmt, tests, docs, and MSRV checks run in CI.
- [ ] Dependency and license policy is automated.
