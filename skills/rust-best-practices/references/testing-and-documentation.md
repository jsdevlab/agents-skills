# Testing and documentation

Tests and docs are not overhead; they are the executable and readable parts of the API contract. A public item without a test and a doc comment is unfinished, and a test that restates the implementation is worse than no test.

## Contents

- [TDD cycle](#tdd-cycle)
- [Test layers](#test-layers)
- [Unit tests](#unit-tests)
- [Integration tests](#integration-tests)
- [Doc tests](#doc-tests)
- [Async tests](#async-tests)
- [Error and panic tests](#error-and-panic-tests)
- [Property-based tests](#property-based-tests)
- [Mocking](#mocking)
- [Fixtures and cleanup](#fixtures-and-cleanup)
- [Benchmarks](#benchmarks)
- [Coverage](#coverage)
- [Documentation comments](#documentation-comments)
- [Rustdoc sections](#rustdoc-sections)
- [README and crate docs](#readme-and-crate-docs)
- [CI](#ci)
- [Anti-patterns](#anti-patterns)
- [Checklist](#checklist)

## TDD cycle

1. **Red** — write a test that describes the desired behavior and fails for the right reason.
2. **Green** — write the minimum code that makes the test pass.
3. **Refactor** — improve the design while keeping every test green.

Tests are part of the specification. Do not weaken or delete an existing test to make an implementation pass; fix the implementation or, with explicit agreement, correct an outdated test.

## Test layers

| Layer | Location | Purpose |
| --- | --- | --- |
| Unit | `#[cfg(test)] mod tests` in the module | Private behavior and edge cases |
| Integration | `tests/*.rs` | Public API as an external user |
| Doc | `///` examples | Compile and run the documented usage |
| Property | `proptest!` | Invariants over generated inputs |
| Benchmark | `benches/*.rs` | Performance regression, not correctness |

Use the smallest layer that proves the behavior. Unit tests are fast and precise; integration tests catch API and wiring problems; doc tests keep examples honest.

## Unit tests

```rust
pub fn parse_port(input: &str) -> Result<u16, ParsePortError> {
    input.parse::<u16>().map_err(|_| ParsePortError)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parses_a_valid_port() {
        assert_eq!(parse_port("8080").unwrap(), 8080);
    }

    #[test]
    fn rejects_a_non_numeric_port() {
        assert!(matches!(parse_port("http"), Err(ParsePortError)));
    }
}
```

Guidelines:

- Put unit tests next to the code in a `#[cfg(test)]` module; use `use super::*;`.
- Name tests by behavior, not by method name: `rejects_a_non_numeric_port`, not `test_parse_2`.
- Use Arrange–Act–Assert structure when a test has setup.
- Prefer `assert_eq!` over `assert!` for equality; it prints both values.
- One behavior per test. Multiple assertions are fine when they verify the same behavior.
- Test error paths, boundaries, empty inputs, and the case that used to be a bug.

## Integration tests

Integration tests in `tests/` compile against the public API as a separate crate:

```rust
// tests/api.rs
use my_crate::{parse_port, ParsePortError};

#[test]
fn public_api_reports_invalid_ports() {
    assert!(matches!(parse_port("0"), Err(ParsePortError)));
}
```

- Each file in `tests/` is a separate test binary; shared helpers go in `tests/common/mod.rs`.
- Integration tests can only use the public API; if something is hard to test, consider whether the public surface is too narrow.
- Use integration tests for CLI behavior, HTTP handlers, database wiring, and serialization boundaries.

## Doc tests

Doc tests compile and run examples in documentation:

```rust
/// Adds two numbers.
///
/// # Examples
///
/// ```
/// use my_crate::add;
///
/// assert_eq!(add(2, 3), 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

- Use `# ` at the start of a line to hide setup code from the rendered docs while keeping it executable.
- Use `no_run` when the example should compile but not execute (network, files, long-running).
- Use `ignore` only when the example cannot compile in the current environment; explain why.
- Use `?` instead of `unwrap()` in examples that teach fallible APIs; the doc test can return `Result`.
- Doc tests are the best place to prove that the documented usage still compiles.

## Async tests

```rust
#[tokio::test]
async fn returns_the_expected_value() {
    let client = TestClient::new().await;
    assert_eq!(client.get("/health").await.unwrap().status, 200);
}
```

- Use `#[tokio::test]` for Tokio code; configure `flavor = "multi_thread"` only when the test needs multiple threads.
- Avoid `sleep` in tests. Use channels, barriers, or `tokio::time::pause()` (requires Tokio's `test-util` feature and a current-thread runtime) to control time.
- Test timeouts with `tokio::time::timeout`; assert that the operation completes or fails within the bound.
- For concurrency primitives, use `loom` to explore interleavings.

## Error and panic tests

```rust
#[test]
fn invalid_input_returns_a_typed_error() {
    let error = parse("}{").unwrap_err();
    assert!(matches!(error, ParseError::Syntax { .. }));
}

#[test]
#[should_panic(expected = "index out of bounds")]
fn indexing_past_the_end_panics() {
    let values: Vec<i32> = vec![];
    let _ = values[0];
}
```

- Prefer asserting on `Result` variants over `#[should_panic]`; a typed error is a contract.
- Use `#[should_panic(expected = "...")]` to pin the message when the panic is the documented behavior.
- Test that errors preserve their source chain when the chain is part of the contract.

## Property-based tests

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn encode_decode_roundtrips(input in ".*") {
        let encoded = encode(&input);
        let decoded = decode(&encoded).unwrap();
        assert_eq!(decoded, input);
    }

    #[test]
    fn sort_preserves_length(mut values in prop::collection::vec(any::<i32>(), 0..100)) {
        let len = values.len();
        values.sort();
        assert_eq!(values.len(), len);
    }
}
```

- Use property tests for parsers, codecs, sorting, arithmetic, and any invariant that should hold for all inputs.
- Write custom strategies for valid domain values (emails, IDs, configs) rather than generating raw strings.
- Keep the property independent of the implementation; "the output equals what the function returns" is tautological.

## Mocking

```rust
#[mockall::automock]
trait UserRepository {
    fn find(&self, id: UserId) -> Option<User>;
}

#[test]
fn service_returns_the_repository_result() {
    let mut repo = MockUserRepository::new();
    repo.expect_find()
        .with(mockall::predicate::eq(UserId::new(7)))
        .times(1)
        .returning(|_| Some(User::fixture()));

    let service = UserService::new(repo);
    assert!(service.get(UserId::new(7)).is_some());
}
```

- Mock at trait boundaries, not at every function. A mock that mirrors the implementation tests nothing.
- Prefer integration tests with real dependencies when they are cheap and deterministic.
- Keep mocks in test code or behind a `test-util` feature; do not expose mock-only APIs in production.
- Use `rstest` for parameterized cases and fixtures when the table of cases is the clearest specification.

## Fixtures and cleanup

- Use RAII guards for temporary files, databases, and servers; cleanup runs on `Drop` even when the test panics.
- Use unique temporary paths per test; never share a fixed path across parallel tests.
- Keep fixture data small and readable; prefer a builder or a helper function over a large inline blob.
- Use `insta` for snapshot tests of serialized output, rendered text, or CLI output; review snapshot changes in PRs.

## Benchmarks

```toml
[[bench]]
name = "parse"
harness = false
```

```rust
use criterion::{criterion_group, criterion_main, Criterion};
use std::hint::black_box;

fn bench_parse(c: &mut Criterion) {
    let input = std::fs::read_to_string("fixtures/large.json").unwrap();
    c.bench_function("parse large", |b| {
        b.iter(|| black_box(serde_json::from_str::<serde_json::Value>(black_box(&input))));
    });
}

criterion_group!(benches, bench_parse);
criterion_main!(benches);
```

- Benchmarks check performance, not correctness; keep correctness tests separate.
- Use `black_box`, release mode, and realistic inputs.
- Keep a baseline and compare distributions across runs.

## Coverage

```bash
cargo llvm-cov                     # summary
cargo llvm-cov --html              # HTML report
cargo llvm-cov --fail-under-lines 80
```

Coverage shows what was executed, not what was verified. Aim high on critical logic and error paths; do not chase a percentage on generated code or trivial getters.

## Documentation comments

- `///` documents the item that follows; `//!` documents the enclosing module or crate.
- The first sentence is a short summary (about one line) that appears in search results and item lists.
- Document **what** the item does and **how to use it**, not the implementation history.
- Use `//` comments for non-obvious *why*: safety, workarounds, invariants, and links to issues.
- Every public item should have a doc comment; enable `#![warn(missing_docs)]` or `#![deny(missing_docs)]` for libraries.

## Rustdoc sections

Use the conventional sections where they apply:

- `# Examples` — runnable usage, usually a doc test.
- `# Errors` — every failure condition for a fallible function; link the error variants.
- `# Panics` — the conditions that cause a panic.
- `# Safety` — the invariants the caller must uphold for an `unsafe fn`.
- `# Arguments` / `# Returns` — only when the signature is not self-explanatory.

```rust
/// Loads a configuration file.
///
/// # Errors
///
/// Returns [`ConfigError::Read`] if the file cannot be read, and
/// [`ConfigError::Parse`] if the contents are not valid TOML.
///
/// # Examples
///
/// ```no_run
/// use my_crate::load_config;
///
/// let config = load_config("app.toml")?;
/// # Ok::<(), my_crate::ConfigError>(())
/// ```
pub fn load_config(path: &str) -> Result<Config, ConfigError> {
    // ...
}
```

Use intra-doc links such as [`ConfigError::Read`] and [`load_config`]; `cargo doc` warns when they break. Add `#[doc(alias = "...")]` when users are likely to search for a different name.

## README and crate docs

- Keep one source of truth. For a crate whose README is the crate-level documentation, include it:

```rust
#![doc = include_str!("../README.md")]
```

- Alternatively, put the crate-level overview in `//!` and link the README. Do not maintain two divergent introductions.
- Document the MSRV, feature flags, and any platform-specific behavior in the crate docs or README.
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` must pass; plain `cargo doc` does not fail on rustdoc warnings, and broken links are user-facing defects.

## CI

At minimum, CI should run:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features
cargo test --doc
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
```

Add `cargo llvm-cov`, `cargo miri test`, `cargo bench`, or `cargo deny check` when the project has unsafe code, benchmarks, or a license policy. Pin third-party actions to a full commit SHA when the repository requires it.

## Anti-patterns

- **Tautological tests.** A test that reimplements the function and compares the two is not a test.
- **Testing implementation details.** Tests should survive a refactor that preserves behavior.
- **`sleep` in tests.** It makes tests slow and flaky; use synchronization or paused time.
- **Mocking everything.** It tests the mock wiring, not the behavior.
- **Ignoring flaky tests.** A flaky test erodes trust; fix the race or quarantine it with an owner.
- **Doc examples that do not compile.** Run `cargo test --doc` in CI.
- **Missing `# Errors`/`# Panics`/`# Safety` sections.** Users cannot see the failure contract.
- **`#[allow(missing_docs)]` on a public crate.** It hides the gap instead of filling it.

## Checklist

- [ ] New behavior has a test that failed before the implementation.
- [ ] Error paths, boundaries, and empty inputs are tested.
- [ ] Public APIs have integration or doc tests.
- [ ] Async tests do not rely on `sleep`.
- [ ] Property tests cover invariants, not implementation details.
- [ ] Public items have doc comments and the conventional sections.
- [ ] `cargo test --doc` and `cargo doc --no-deps` pass.
- [ ] CI runs fmt, clippy, tests, and docs.
