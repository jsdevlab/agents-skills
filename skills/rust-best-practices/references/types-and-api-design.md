# Types and API design

Rust's type system is the cheapest place to prevent bugs. A well-designed API makes the valid use obvious and the invalid use hard or impossible. The goal is not maximal genericity; it is a small, precise surface that is hard to misuse.

## Contents

- [Start concrete](#start-concrete)
- [Newtypes](#newtypes)
- [Validated types and parse-don't-validate](#validated-types-and-parse-dont-validate)
- [Enums and state](#enums-and-state)
- [Pattern matching](#pattern-matching)
- [Option and Result in types](#option-and-result-in-types)
- [Typestate](#typestate)
- [Builders](#builders)
- [Traits and dispatch](#traits-and-dispatch)
- [Closures and callbacks](#closures-and-callbacks)
- [Conversions](#conversions)
- [Numeric safety](#numeric-safety)
- [Standard traits](#standard-traits)
- [Public API rules](#public-api-rules)
- [Naming conventions](#naming-conventions)
- [Macros and compile-time](#macros-and-compile-time)
- [Serde at the boundary](#serde-at-the-boundary)
- [Semver](#semver)
- [Checklist](#checklist)

## Start concrete

Write the concrete version first. Add a generic parameter, trait, or builder only when a second real use case appears. Premature abstraction makes the common case harder to read and can freeze an API before its requirements are known.

Symptoms of over-abstraction:

- a trait with one implementation and no plan for a second;
- generic bounds on a function that only ever receives one type;
- a builder for a struct with two fields;
- a type parameter used only to pass a value that could be a field.

## Newtypes

Wrap primitive values when they carry domain meaning. Newtypes prevent argument swaps and make invalid values hard to construct:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct UserId(u64);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct OrderId(u64);

pub fn find_order(user: UserId, order: OrderId) -> Option<Order> {
    // The compiler now rejects swapped arguments.
    todo!()
}
```

Newtypes also work for units, currencies, durations, file paths, and external IDs. Derive only the traits that make sense; a `UserId` usually should not implement `Default` if zero is not a valid ID.

## Validated types and parse-don't-validate

Validate once at the boundary and carry the proof in the type:

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Email(String);

#[derive(Debug, thiserror::Error)]
#[error("invalid email address")]
pub struct InvalidEmail;

impl Email {
    pub fn as_str(&self) -> &str {
        &self.0
    }
}

impl TryFrom<&str> for Email {
    type Error = InvalidEmail;

    fn try_from(value: &str) -> Result<Self, Self::Error> {
        if value.contains('@') && !value.starts_with('@') {
            Ok(Self(value.to_owned()))
        } else {
            Err(InvalidEmail)
        }
    }
}

impl std::str::FromStr for Email {
    type Err = InvalidEmail;

    fn from_str(value: &str) -> Result<Self, Self::Err> {
        Self::try_from(value)
    }
}
```

Private fields plus a fallible constructor mean every `Email` in the program is valid. Downstream code does not need to re-check the format.

## Enums and state

Use an enum for a closed set of states, not a `bool` plus a comment:

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ConnectionState {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: String },
    Failed { reason: String, retries: u32 },
}
```

Match business-critical enums exhaustively. A catch-all `_` hides new variants and turns a compile-time reminder into a runtime bug:

```rust
fn handle(state: ConnectionState) {
    match state {
        ConnectionState::Disconnected => connect(),
        ConnectionState::Connecting { attempt } if attempt > 3 => abort(),
        ConnectionState::Connecting { .. } => wait(),
        ConnectionState::Connected { session_id } => use_session(session_id),
        ConnectionState::Failed { retries, .. } if retries < 5 => retry(),
        ConnectionState::Failed { reason, .. } => log_failure(reason),
    }
}
```

Use `#[non_exhaustive]` on public enums that may grow; downstream crates then need a wildcard arm, which is a deliberate semver escape hatch.

## Pattern matching

Patterns are how Rust makes states and failures explicit. Use them to keep invalid states out of the main path.

- Use `let ... else` for early-return extraction:

```rust
let Some(user) = users.get(&id) else {
    return Err(Error::NotFound { id });
};
```

- Use `matches!` for a boolean test that does not bind values:

```rust
if matches!(state, State::Ready | State::Running) {
    schedule();
}
```

- Use `@` bindings to capture a value while also matching it:

```rust
match value {
    n @ 1..=9 => single_digit(n),
    n @ 10..=99 => double_digit(n),
    _ => other(),
}
```

- Use `if let` chains where the edition supports them to combine a pattern and a condition without nesting.
- Match business enums exhaustively; a wildcard `_` hides new variants. Use `#[non_exhaustive]` on public enums that may grow, and handle the unknown arm at the boundary.
- Do not use a pattern as an implicit validation layer for user input; parse into a validated type at the boundary.

## Option and Result in types

- Use `Option<T>` for absence that is not an error.
- Use `Result<T, E>` for operations that can fail and where the caller can act on the failure.
- Do not use a sentinel value (`-1`, empty string, `0`) to mean absence; encode it in the type.
- Do not return `Option<Result<T, E>>` when a single `Result<Option<T>, E>` expresses the same thing more clearly.
- Prefer combinators (`map`, `and_then`, `ok_or`, `?`) over deeply nested `match` when the control flow is simple.

## Typestate

Typestate encodes a state machine in the type system so invalid transitions do not compile:

```rust
use std::marker::PhantomData;

pub struct Disconnected;
pub struct Connected;

pub struct Connection<State> {
    socket: Socket,
    _state: PhantomData<State>,
}

impl Connection<Disconnected> {
    pub fn connect(self) -> std::io::Result<Connection<Connected>> {
        let socket = self.socket.connect()?;
        Ok(Connection { socket, _state: PhantomData })
    }
}

impl Connection<Connected> {
    pub fn send(&mut self, data: &[u8]) -> std::io::Result<()> {
        self.socket.write_all(data)
    }
}
```

Use typestate only when the state transitions are real, the invalid transition is a plausible bug, and the extra type parameter does not make the API hard to use. Do not typestate every struct.

## Builders

Use a builder when a struct has many optional fields, when construction can fail, or when field order would be unclear:

```rust
#[derive(Debug, Clone)]
pub struct ServerConfig {
    host: String,
    port: u16,
    max_connections: usize,
}

#[derive(Debug, Clone)]
pub struct ServerConfigBuilder {
    host: String,
    port: u16,
    max_connections: usize,
}

impl ServerConfig {
    pub fn builder(host: impl Into<String>, port: u16) -> ServerConfigBuilder {
        ServerConfigBuilder {
            host: host.into(),
            port,
            max_connections: 100,
        }
    }
}

impl ServerConfigBuilder {
    #[must_use]
    pub fn max_connections(mut self, value: usize) -> Self {
        self.max_connections = value;
        self
    }

    pub fn build(self) -> ServerConfig {
        ServerConfig {
            host: self.host,
            port: self.port,
            max_connections: self.max_connections,
        }
    }
}
```

Mark builder methods `#[must_use]` so a silently dropped builder is a warning. Validate in `build()` if the combination of fields can be invalid.

## Traits and dispatch

| Need | Use |
| --- | --- |
| One concrete type, maximum performance | Generic parameter or `impl Trait` |
| Heterogeneous collection or runtime choice | `dyn Trait` |
| Each implementation has exactly one output type | Associated type |
| A type can implement the trait for many input types | Generic parameter |
| Add methods to an external type | Extension trait |
| Prevent downstream implementations | Sealed trait |
| Give behavior to every type satisfying a bound | Blanket impl |

Default to generics and `impl Trait`; reach for `dyn Trait` at plugin boundaries, in collections of mixed types, or when code size matters more than inlining.

Trait design rules:

- Keep required methods few; build convenience on top with default methods.
- Use `where` clauses for readability when bounds are long.
- Mark methods that return a value and should not be ignored with `#[must_use]`.
- Keep a trait object-safe if you intend to use `dyn Trait`: methods with generic parameters or returning `Self` need `where Self: Sized`.
- Seal traits whose implementations are not part of the public contract:

```rust
mod private {
    pub trait Sealed {}
}

pub trait Strategy: private::Sealed {
    fn choose(&self, input: &[u8]) -> usize;
}
```

## Closures and callbacks

- Require the least restrictive `Fn` trait the callback needs: `FnOnce` accepts the most closures, then `FnMut`, then `Fn`. A callback called once should not require `Fn`.
- Use `move` when the closure outlives the current scope. Clone the handle or data you need before the move if the original must stay usable.
- Return `impl Fn`/`impl FnMut`/`impl FnOnce` from functions that produce closures; box only when you must store the closure or choose between different closures at runtime.
- Accept `impl Fn` (generic) for hot callbacks; use `&dyn Fn` or `Box<dyn Fn>` to reduce code size or store heterogeneous callbacks.
- Edition 2021+ captures disjoint fields; capture only what the closure uses. If a closure borrows a whole struct because of one field, restructure the state.
- `async` closures use `AsyncFn`/`AsyncFnMut`/`AsyncFnOnce` bounds (Rust 1.85+); see the async reference.

## Conversions

- Implement `From<T>` for infallible conversions; `Into` comes for free.
- Implement `TryFrom<T>` for fallible conversions; return a typed error.
- Implement `FromStr` so `str::parse` works.
- Use `AsRef<T>` for cheap borrowed conversions; use `Borrow<T>` when a type can be used as a key in a map.
- Accept `impl Into<T>` at API boundaries when an owned value is needed.
- Do not implement `Deref` for domain types; reserve it for smart pointers and transparent wrappers.
- Use `as` only for lossless or intentionally truncating numeric casts; use `From`/`TryFrom` otherwise.

## Numeric safety

Numeric bugs are correctness bugs. Make the intended behavior explicit instead of relying on debug/release differences.

- Use `checked_add`/`checked_mul`/... when overflow is an error.
- Use `saturating_*` when clamping at the type's bounds is the intended behavior.
- Use `wrapping_*` only for hashing, checksums, and algorithms that specify modular arithmetic.
- Use `overflowing_*` when you need both the wrapped value and the overflow flag.
- In debug builds, integer overflow panics; in release builds it wraps unless `overflow-checks = true`. Do not let the build mode define behavior.
- Convert with `From` when widening and `TryFrom` when narrowing; use `as` only for lossless or intentionally truncating conversions, and comment the truncation.
- Use `NonZero*` types for values that must not be zero; they also enable niche optimizations.
- Compare computed floats with a tolerance or `total_cmp`; `==` on computed floating-point values is almost always wrong. Use `clamp` to bound values.

## Standard traits

For public types, implement the traits users expect when they are meaningful:

- `Debug` for nearly every type.
- `Clone`, `Copy` only when copying is valid and cheap.
- `PartialEq`, `Eq`, `Hash` for value types.
- `Default` when a sensible default exists.
- `Display` for user-facing output; `Debug` for diagnostics.
- `Error` for error types.
- `Send`/`Sync` are auto-derived unless a type contains non-thread-safe state; do not implement them manually without a safety argument.

Do not implement a trait just because it is derivable. `Default` on an ID, `Ord` on a type without a total order, or `Hash` on a type with mutable identity are all bugs waiting to happen.

## Public API rules

- Keep the public surface minimal: `pub` only for what users need, `pub(crate)` for internal sharing, private otherwise.
- Re-export intentionally from `lib.rs`; avoid `pub use module::*`.
- Add `#[non_exhaustive]` to public enums and structs that may gain variants or fields.
- Mark fallible or stateful return values with `#[must_use]`.
- Do not leak third-party types in public APIs unless they are part of the value proposition (for example, a `serde` type in a serialization crate).
- Make `serde` optional behind a feature flag for library crates.
- Make public futures and types `Send` when the runtime expects it; assert it in tests so it stays true.
- Document every public item; enable `#![warn(missing_docs)]` or `#![deny(missing_docs)]`.

## Naming conventions

| Item | Convention | Example |
| --- | --- | --- |
| Types, traits, enum variants | `UpperCamelCase` | `HttpClient`, `OrderStatus` |
| Functions, methods, variables, modules | `snake_case` | `parse_config`, `retry_count` |
| Constants and statics | `SCREAMING_SNAKE_CASE` | `MAX_RETRIES` |
| Type parameters | single uppercase letter | `T`, `E`, `K`, `V` |
| Lifetimes | short, conventional | `'a`, `'de`, `'src` |
| Cheap borrowed conversion | `as_` prefix | `as_str()` |
| Expensive conversion | `to_` prefix | `to_string()` |
| Ownership-consuming conversion | `into_` prefix | `into_bytes()` |
| Boolean getter | `is_`/`has_`/`can_` | `is_empty()`, `has_next()` |
| Simple getter | no `get_` prefix | `len()`, not `get_len()` |
| Iterator methods | `iter`, `iter_mut`, `into_iter` | Implement `IntoIterator` for all three forms |

Treat acronyms as words: `HttpServer`, not `HTTPServer`. Name crates for what they do, without `-rs` or `-rust` suffixes.

## Macros and compile-time

- Reach for a function, generic, or trait before a macro. A macro is justified when it must capture syntax, generate names, or provide a domain-specific form that a function cannot express.
- In `macro_rules!`, use `$crate` for paths into your crate and precise fragment specifiers (`expr`, `ty`, `pat`, `ident`) rather than raw `tt` where possible. Rely on hygiene instead of generating caller-visible names.
- Export public macros with `#[macro_export]`; put generated helper items in a `#[doc(hidden)] pub mod __private` module so they do not become part of the documented API.
- Put procedural macros in a separate `proc-macro = true` crate and re-export them from the facade crate. Use `syn`, `quote`, and `proc-macro2`; report errors with spans instead of panicking. Pin the companion crate to the same version as the facade (`=x.y.z`).
- Use `const fn`, inline `const { }` blocks, and const generics for compile-time invariants and array sizes. A `const` is inlined; a `static` is a single addressed instance.
- Do not move runtime logic into macros just to reduce typing; it makes errors harder to read and tooling harder to support.

## Serde at the boundary

Serde types are part of the public contract when they cross a network or file boundary.

- Match the external naming convention with `#[serde(rename_all = "camelCase")]` (or the convention the API uses).
- Use `#[serde(default)]` for optional and backward-compatible fields.
- Use `#[serde(skip_serializing_if = "Option::is_none")]` to omit empty fields when the schema allows it.
- Use `#[serde(deny_unknown_fields)]` for strict input; leave it off when forward compatibility matters more.
- Choose the enum representation deliberately: externally tagged (default), internally tagged (`tag = "type"`), adjacently tagged (`tag`, `content`), or untagged.
- Use `#[serde(flatten)]` to inline a nested struct or capture extra keys; note that it interacts with `deny_unknown_fields` and can make error messages less precise.
- Use `#[serde(with = "...")]`, `serialize_with`, or `deserialize_with` for custom field formats; keep the helper module documented when the field is public.
- Validate during deserialization with `#[serde(try_from = "RawType")]` when the public type has invariants.
- Do not make `serde` a hard dependency of a library unless serialization is the library's purpose; put it behind a feature.

## Semver

- Adding a new top-level public item is usually a minor change.
- Removing or renaming a public item is a major change.
- Adding a required trait bound to a public generic function can break downstream code.
- Adding a variant to a public enum is breaking unless the enum is `#[non_exhaustive]`; adding a public field to a struct is breaking unless the field is private or the struct is `#[non_exhaustive]`.
- Changing an error type or its variants can be breaking even when the function signature looks the same.
- Use `cargo semver-checks` in CI for published crates.

## Checklist

- [ ] Domain values are newtypes, enums, or validated types, not bare primitives.
- [ ] Invalid states are unrepresentable or rejected at construction.
- [ ] The public surface is minimal and intentionally re-exported.
- [ ] `#[non_exhaustive]` and `#[must_use]` are applied where growth or discard is a risk.
- [ ] Traits are used only when there is a real abstraction boundary.
- [ ] Conversions use `From`/`TryFrom`/`FromStr`, not ad-hoc functions.
- [ ] Standard traits are implemented only when their semantics hold.
- [ ] Serde behavior is deliberate and feature-gated for libraries.
- [ ] The change is checked for semver impact.
