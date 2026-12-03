# Error handling

Rust makes failure explicit in the type system. The design question is not "how do I get rid of the error?" but "who can act on this failure, and what context do they need?"

## Contents

- [Error or panic](#error-or-panic)
- [Libraries and applications](#libraries-and-applications)
- [Typed errors with thiserror](#typed-errors-with-thiserror)
- [Application errors with anyhow](#application-errors-with-anyhow)
- [Context and source chains](#context-and-source-chains)
- [The ? operator and From](#the--operator-and-from)
- [unwrap, expect, and panic](#unwrap-expect-and-panic)
- [Option handling](#option-handling)
- [Error messages](#error-messages)
- [main, tests, and FFI](#main-tests-and-ffi)
- [Anti-patterns](#anti-patterns)
- [Checklist](#checklist)

## Error or panic

Return `Result<T, E>` when the caller can recover, retry, report, or choose a different path. Panic when the program has reached a state that should be impossible, or when continuing would violate a safety invariant.

Use `Result` for:

- invalid user input;
- missing files or records;
- network, database, and I/O failures;
- permission and authentication failures;
- parsing and validation at a boundary.

Panic for:

- violated internal invariants (an index that cannot be out of bounds by construction);
- unreachable states in a match where the type system cannot express the impossibility;
- tests and examples where a panic is the correct failure signal;
- a startup configuration error when the process cannot run at all (and a clear message is printed).

Do not panic for expected input. A malformed request should produce a `400`, not abort the server process.

## Libraries and applications

| Context | Error type | Why |
| --- | --- | --- |
| Library public API | A typed enum with `thiserror` | Callers can match variants and handle failures |
| Application top level | `anyhow::Result<T>` | The application usually reports and exits; context matters more than a public enum |
| Internal application layer | A typed error if callers branch on it; `anyhow` if they only propagate | Match the decision the caller makes |
| Tests | `anyhow` or `Box<dyn Error>` is fine | Tests only need to fail with a useful message |
| FFI boundary | An error code plus out-parameters | Panics and Rust types cannot cross the boundary safely |

A library that returns `Box<dyn Error>` forces callers to downcast and gives them no stable contract. Return a concrete error type instead.

## Typed errors with thiserror

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("failed to read config at {path}")]
    Read {
        path: String,
        #[source]
        source: std::io::Error,
    },

    #[error("invalid config: {0}")]
    Parse(#[from] toml::de::Error),

    #[error("port {port} is outside the allowed range")]
    PortOutOfRange { port: u16 },
}

pub fn load_config(path: &str) -> Result<Config, ConfigError> {
    let text = std::fs::read_to_string(path).map_err(|source| ConfigError::Read {
        path: path.to_owned(),
        source,
    })?;
    let config = toml::from_str(&text)?;
    if config.port < 1024 {
        return Err(ConfigError::PortOutOfRange { port: config.port });
    }
    Ok(config)
}
```

Guidelines:

- Use one error enum per domain or module, not one per function.
- Add `#[from]` only when the conversion is obvious and lossless; otherwise use `map_err` with context.
- Preserve the source chain with `#[source]` or `#[from]`; tools and logs can then print the full cause.
- Use `#[error(transparent)]` when wrapping an error without adding information.
- Keep variants meaningful; callers should be able to match on the cases they can handle.

## Application errors with anyhow

```rust
use anyhow::{bail, Context, Result};

fn run() -> Result<()> {
    let config = std::fs::read_to_string("app.toml")
        .context("read app.toml")?;
    let config: Config = toml::from_str(&config)
        .context("parse app.toml")?;

    if config.workers == 0 {
        bail!("workers must be greater than zero");
    }

    Ok(())
}

fn main() -> Result<()> {
    run()
}
```

`anyhow` is for applications and binaries, not for library public APIs. It preserves context and source chains and makes `?` ergonomic when the caller only needs to report the failure.

## Context and source chains

Add context at the layer that knows what operation failed:

```rust
let bytes = std::fs::read(&path)
    .with_context(|| format!("read manifest at {}", path.display()))?;
```

- Add context once per layer, not at every `?`.
- Do not replace the source; attach context to it.
- Do not log an error and also return it at every level; log once at the boundary that decides to handle it.
- Include values that identify the failure (path, ID, operation), but never secrets or personal data.

## The ? operator and From

`?` converts the error using `From`:

```rust
#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    #[error("parse error: {0}")]
    Parse(#[from] serde_json::Error),
}

fn load(path: &str) -> Result<Value, AppError> {
    let text = std::fs::read_to_string(path)?; // io::Error -> AppError via From
    let value = serde_json::from_str(&text)?;  // serde_json::Error -> AppError via From
    Ok(value)
}
```

Implement `From<E>` for error conversions when the mapping is unambiguous. If two variants could come from the same source type, do not implement `From`; use `map_err` to choose the variant explicitly.

## unwrap, expect, and panic

- `unwrap()` is acceptable in tests, examples, and code where the invariant is local and obvious.
- `expect("...")` documents the invariant; use it when a panic is intentional and the message explains why it cannot happen.
- In production request paths, neither is acceptable for I/O, parsing, network, or user input.
- Prefer `?` for propagation and `let ... else` for extraction:

```rust
let Some(user) = users.get(&id) else {
    return Err(Error::NotFound { id });
};
```

- Do not use `panic!` for validation that a caller can fix.
- Do not use `unwrap()` to avoid designing an error type; that is a design decision deferred to the worst possible moment.

## Option handling

Use combinators when the control flow is a simple transformation:

```rust
fn user_email(users: &[User], id: UserId) -> Option<String> {
    users
        .iter()
        .find(|user| user.id == id)
        .map(|user| user.email.clone())
}
```

Use `ok_or`/`ok_or_else` to convert absence into a typed error:

```rust
let user = users.get(&id).ok_or(Error::NotFound { id })?;
```

Avoid `Option<Option<T>>` and deep `match` nesting. If you need to distinguish "missing" from "present but invalid", use a `Result`.

## Error messages

- Start with a lowercase word; no trailing period (Rust's standard style).
- State what failed and, when useful, the value that identifies the failure.
- Do not include secrets, tokens, passwords, or personal data.
- Make the message actionable: "port 70000 is outside 1..=65535" is better than "invalid port".
- Keep the `Display` message user-facing and the debug representation detailed.
- Do not use error messages as a control-flow API; callers should match variants, not parse strings.

## main, tests, and FFI

`main` can return `Result`:

```rust
fn main() -> anyhow::Result<()> {
    run()?;
    Ok(())
}
```

Tests can use `Result` to propagate:

```rust
#[test]
fn parses_valid_config() -> Result<(), Box<dyn std::error::Error>> {
    let config = load_config("tests/fixtures/app.toml")?;
    assert_eq!(config.port, 8080);
    Ok(())
}
```

At an FFI boundary:

- Never let a panic unwind across `extern "C"`.
- Catch panics with `std::panic::catch_unwind` and translate them to an error code.
- Return an integer status and write results through out-parameters.
- Document the ownership of every pointer the caller passes in or receives out.

## Anti-patterns

- **`Box<dyn Error>` in a library API.** Callers lose the ability to match on failures.
- **Stringly typed errors.** `Err("failed".into())` cannot be handled programmatically.
- **Losing the source.** Replacing an I/O error with a new string destroys the cause chain.
- **Logging and returning at every layer.** The same error is reported multiple times.
- **Panicking on user input.** A bad request should be a `Result`, not a process abort.
- **Empty catch blocks.** Handle, propagate, or explicitly discard with a comment explaining why.
- **`expect()` with no message.** It hides the invariant the caller was supposed to uphold.
- **Using `?` with `Option` in a function that should explain why the value is missing.** Convert to a typed error at the boundary.

## Checklist

- [ ] Recoverable failures return `Result`; panics are reserved for bugs and unrecoverable states.
- [ ] Libraries expose typed errors; applications may use `anyhow`.
- [ ] Every error preserves its source chain and adds useful context.
- [ ] `?` and `From` are used where the mapping is unambiguous.
- [ ] `unwrap`/`expect` do not appear on production I/O, parsing, or user input.
- [ ] Error messages are lowercase, actionable, and free of secrets.
- [ ] FFI boundaries catch panics and use error codes.
