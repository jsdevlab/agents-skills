---
name: rust-best-practices
description: >-
  Use this skill to write, review, refactor, test, and diagnose idiomatic Rust: ownership and borrowing, lifetimes, error handling with Result/thiserror/anyhow, type-driven API design, traits and dispatch, closures, macros and const evaluation, async/Tokio and concurrency, performance and memory, numeric safety, unsafe/FFI, testing and documentation, observability, Cargo/workspace layout, lints, and MSRV. Trigger it when the user mentions Rust, Cargo, .rs files, borrow-checker or lifetime errors, Send/Sync, async Rust or Tokio, Clippy, unsafe, FFI, crate API design, Rust performance, Rust testing/TDD, Rust macros, Rust refactoring, or a Rust code review. Chinese cues for Rust-related requests — Rust, Rust 最佳实践, Rust 规范, 所有权, 借用, 生命周期, 借用检查, 错误处理, 异步, 并发, unsafe, FFI, Clippy, 性能优化, API 设计, 代码审查, crate 结构, 测试, 重构, 宏, 闭包, 序列化, 日志, 可观测性, MSRV. Apply these cues only when the task is about Rust or Cargo; skip generic API-design, performance, testing, or review requests in other languages, and build failures caused purely by missing toolchains or dependencies.
---

# Rust best practices

Rust's compiler is a design collaborator, not an obstacle. Ownership, lifetimes, and the type system exist to make invalid states unrepresentable and to move whole classes of bugs to compile time. Good Rust is therefore not "code that compiles"; it is code whose types, error paths, and ownership boundaries express the domain.

This skill is a decision guide for writing, reviewing, and refactoring Rust. It prioritizes correctness and API stability over micro-optimization, and it prefers the smallest change that makes the code obviously right.

## Core principles

1. **Model the domain in types.** Use newtypes for identifiers and validated values, enums for mutually exclusive states, and `Option`/`Result` for absence and failure. Parse unstructured input once at the boundary instead of validating it everywhere.
2. **Borrow by default; clone with a reason.** Take `&T`, `&str`, `&[T]`, and `&Path` when you only read. Clone to store, to send across threads, or when ownership is genuinely needed. Every `.clone()` should have an answer to "why not borrow?".
3. **Errors are values; panics are bugs.** Return `Result<T, E>` for recoverable failure. Reserve `panic!`, `unwrap`, and `expect` for violated invariants and unrecoverable states. Libraries expose typed errors; applications may use `anyhow`.
4. **Prefer static dispatch; use `dyn` at boundaries.** Generics and `impl Trait` keep monomorphization and inlining. Use `dyn Trait` for heterogeneous collections, runtime selection, or plugin boundaries.
5. **Async must not block.** Never hold a lock across `.await`, never run CPU-heavy work on the executor, and use bounded channels so backpressure exists.
6. **Unsafe is a contract.** Every `unsafe` block needs a `// SAFETY:` justification, every `unsafe fn` needs a `# Safety` doc section, and every safe wrapper must be sound for all inputs.
7. **Measure before optimizing.** Profile a realistic workload, then fix allocations, data layout, and hot-path branching in that order. Micro-optimizations without a measurement are guesses.
8. **Tests, docs, lints, and MSRV are part of the API.** A public item without tests, rustdoc, and a lint-clean build is incomplete; a crate without a declared MSRV is a compatibility bug waiting to happen.

## Workflow

### Writing new Rust code

1. **Clarify ownership and lifetimes first.** Decide what each function owns, borrows, or returns. If the signature needs a lifetime, the data flow usually needs one too.
2. **Design the types before the implementation.** Newtypes, enums, and validated constructors; make illegal states impossible rather than checking for them later.
3. **Choose the error strategy.** A library returns a typed error (`thiserror`); an application may use `anyhow` with context. Decide what is a panic (a bug) and what is a `Result`.
4. **Write the failing test first, then the smallest correct implementation.** For behavior changes, follow red-green-refactor. Prefer standard traits, iterators, and existing crates over custom machinery. Add abstraction only when a second real use case appears.
5. **Validate.** Run the commands in [Validation](#validation); add unit, integration, and doc tests; check rustdoc with warnings denied.

### Reviewing Rust code

1. **Read `Cargo.toml` and the public API first.** Edition, MSRV, features, lints, dependencies, and the `pub` surface set the constraints.
2. **Scan for symptoms, then read the code around them.** Use [Review by symptom](#review-by-symptom) as a checklist; do not dump every rule.
3. **Classify by severity.** Correctness and soundness first, then API/semver, then async/concurrency hazards, then performance, then style.
4. **Propose the smallest fix that preserves behavior.** Prefer a borrow over a clone, a typed error over a panic, a bounded channel over an unbounded one.
5. **Verify the fix.** Compile, run tests, run Clippy, and state what was not verified.

### Debugging borrow-checker and lifetime errors

1. **Identify the ownership need.** Is the value borrowed, moved, or shared across threads? The error usually names the conflicting borrow.
2. **Try the least invasive fix first.** Shorten the borrow, split a borrow into disjoint fields, use `iter()` instead of `into_iter()`, or reorder the code.
3. **Restructure ownership when borrowing cannot work.** Return owned data, take `&mut` where mutation is needed, or use `Cow` for conditional ownership.
4. **Reach for shared ownership only with a reason.** `Rc` for single-threaded sharing, `Arc` for cross-thread sharing, `RefCell`/`Mutex`/`RwLock` for interior mutability.
5. **Do not reach for `unsafe` to silence the borrow checker.** If the safe version is impossible, state why and document the invariant.

### Async, concurrency, and unsafe work

- For async: identify the runtime, blocking operations, lock scopes, cancellation paths, and channel bounds before changing code.
- For concurrency: establish which data is shared, whether it is `Send`/`Sync`, and what the memory-ordering requirement is.
- For unsafe: write the safety contract first, then the smallest `unsafe` block that satisfies it, then run Miri.

### Performance work

1. **Profile first** under a realistic workload; record a baseline.
2. **Fix algorithmic and allocation problems before micro-optimizations.** Remove redundant clones, intermediate `collect()` calls, and `format!` in hot loops.
3. **Improve data layout and allocation strategy** (capacity, reuse, `SmallVec`, boxing large enum variants) only where the profile points.
4. **Benchmark again** with `black_box`, in release mode, and compare distributions rather than single runs.

## Severity order

| Severity | Examples | Fix first |
| --- | --- | --- |
| Critical | unsound `unsafe`, data races, `panic!`/`unwrap` on user input in a server, incorrect `Send`/`Sync`, FFI UB | Yes |
| High | API/semver breakage, lost error sources, lock held across `.await`, unbounded queues, blocking the executor | Yes |
| Medium | unnecessary clones, `&String`/`&Vec<T>` parameters, `Box<dyn Trait>` where generics fit, missing `#[must_use]` | After critical/high |
| Low | naming, formatting, module layout, doc wording | Last |

When rules conflict, correctness wins over performance, and public API stability wins over internal convenience.

## Review by symptom

| Symptom | Fix | Read |
| --- | --- | --- |
| `.unwrap()` on I/O, network, parsing, or user input | Propagate with `?`; use `expect()` only for documented invariants | [error-handling](references/error-handling.md) |
| `.clone()` added to quiet the borrow checker | Borrow, split the borrow, or restructure ownership; clone only to store/send/share | [ownership](references/ownership-and-borrowing.md) |
| `&String`, `&Vec<T>`, `&PathBuf` parameters | Take `&str`, `&[T]`, `&Path` (or `impl AsRef<...>`) | [ownership](references/ownership-and-borrowing.md) |
| Lock guard alive across `.await` | Take what you need, drop the guard, await, then re-lock briefly | [async](references/async-and-concurrency.md) |
| Blocking call inside `async` | `spawn_blocking`, `tokio::fs`, or a dedicated worker | [async](references/async-and-concurrency.md) |
| Unbounded channel between producer and consumer | Bounded channel with backpressure; decide the overload policy | [async](references/async-and-concurrency.md) |
| `Box<dyn Error>` in a library API | Typed error enum with `thiserror`; keep `anyhow` for binaries | [errors](references/error-handling.md) |
| `Box<dyn Trait>` where one concrete type is used | Generics or `impl Trait`; use `dyn` for heterogeneity or runtime choice | [API design](references/types-and-api-design.md) |
| Strings or bools standing in for a fixed set of states | Enum (or validated newtype); parse once at the boundary | [API design](references/types-and-api-design.md) |
| `as` casts truncate or arithmetic can overflow | `From` for widening, `TryFrom` for narrowing; `checked_*`/`saturating_*` for arithmetic | [types](references/types-and-api-design.md) |
| Index loop where an iterator fits | `iter()`/`iter_mut()`/`zip` and adapters; avoid bounds checks | [performance](references/performance-and-memory.md) |
| `println!` or bare `log` in a service | Use `tracing` with structured fields and spans; libraries use the facade | [project](references/project-layout-and-tooling.md) |
| `format!` in a hot loop | Reuse a buffer with `write!`, or return `&'static str` | [performance](references/performance-and-memory.md) |
| `unsafe` without a safety justification | Add `// SAFETY:` and a `# Safety` doc section; shrink the block | [unsafe](references/unsafe-and-ffi.md) |
| `#[allow(...)]` suppressing a lint | Fix the lint, or use `#[expect(lint, reason = "...")]` | [project](references/project-layout-and-tooling.md) |
| Public item without docs or tests | Add rustdoc sections and tests; enable `missing_docs` | [testing/docs](references/testing-and-documentation.md) |
| Everything is `pub` | Narrow to `pub(crate)`/private, re-export intentionally | [project](references/project-layout-and-tooling.md) |

## Quick reference: idioms

| Idiom | Use |
| --- | --- |
| Borrow, don't clone | `&T`/`&str`/`&[T]` unless ownership is required |
| `Cow<'a, T>` | Conditional ownership: borrow when unchanged, own when modified |
| Newtype | Distinguish IDs and enforce validation at construction |
| Enum states | Make illegal states unrepresentable |
| Parse, don't validate | Convert raw input into validated types at the boundary |
| `?` | Propagate errors and preserve source chains |
| `#[must_use]` | Results, builders, and values whose discard is a bug |
| `#[non_exhaustive]` | Public enums/structs that may grow |
| `impl Trait` in argument position | Accept any implementation without naming it |
| `impl Trait` in return position | Return an opaque iterator/closure without boxing |
| `dyn Trait` | Heterogeneous collections and runtime selection |
| `Arc<Mutex<T>>` | Shared mutable state across threads (short critical sections) |
| `OnceLock`/`LazyLock` | One-time initialization of shared state |
| `mem::take`/`mem::replace` | Move a value out of `&mut` without cloning |
| `with_capacity` | Pre-size collections when the size is known |
| `entry` API | Insert-or-update map operations without double lookup |
| `let ... else` | Early-return extraction at the top of a function |
| `impl Fn`/`FnMut`/`FnOnce` | Least restrictive callback bound; return `impl Fn` instead of boxing |
| `const fn`/`const {}` | Compile-time evaluation and invariant checks |
| `#[expect(lint, reason = "...")]` | Local, documented lint suppression |

## Validation

Run the checks that apply to the project; a clean `clippy` run with tests is the minimum.

```bash
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-features
cargo test --no-default-features   # when the crate has feature flags
cargo test --doc
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
cargo +nightly miri test           # pure-Rust unsafe subset; Miri cannot run real FFI calls
cargo +1.85 check --all-features   # replace 1.85 with the project's MSRV
cargo deny check                   # optional: licenses, advisories, sources
```

PowerShell equivalents: `$env:RUSTDOCFLAGS = "-D warnings"; cargo doc --no-deps` and `$env:RUSTFLAGS` where needed.

If a command cannot run, say so; do not report a check as passing when it was skipped.

## Reference map

| Task | Read |
| --- | --- |
| Ownership, borrowing, lifetimes, smart pointers, interior mutability, `Cow`, drop | [`references/ownership-and-borrowing.md`](references/ownership-and-borrowing.md) |
| Newtypes, enums, typestate, builders, traits, generics vs `dyn`, closures, macros/const, pattern matching, numeric safety, conversions, serde, semver | [`references/types-and-api-design.md`](references/types-and-api-design.md) |
| `Result` vs panic, `thiserror`/`anyhow`, context, source chains, error messages | [`references/error-handling.md`](references/error-handling.md) |
| Tokio, blocking, locks across `.await`, channels, streams/bounded concurrency, cancellation, `Send`/`Sync`, threads, atomics | [`references/async-and-concurrency.md`](references/async-and-concurrency.md) |
| Profiling, allocations, iterators, collections, data layout, release profile, LTO/PGO | [`references/performance-and-memory.md`](references/performance-and-memory.md) |
| Unit/integration/doc tests, proptest, mockall, criterion, coverage, rustdoc sections | [`references/testing-and-documentation.md`](references/testing-and-documentation.md) |
| Cargo/workspace layout, features, MSRV, lints, CI, supply chain, observability | [`references/project-layout-and-tooling.md`](references/project-layout-and-tooling.md) |
| `unsafe`, safety comments, `MaybeUninit`, `Send`/`Sync`, FFI, Miri, soundness | [`references/unsafe-and-ffi.md`](references/unsafe-and-ffi.md) |

## Common anti-patterns

- **Cloning to satisfy the borrow checker.** It compiles, but it hides the ownership design problem and can turn O(1) code into O(n).
- **`unwrap()` in a request path.** A malformed input or transient I/O error becomes a process abort.
- **Stringly typed APIs.** `&str`/`bool`/`u64` for domain values invites invalid states and argument swaps.
- **Over-abstraction.** Generics, traits, and builders added before a second real use case make the simple case harder.
- **Blocking the async executor.** `std::thread::sleep`, `std::fs`, CPU-heavy loops, and lock guards across `.await`.
- **Unbounded queues.** They hide overload until memory or latency collapses; use backpressure.
- **`unsafe` as a borrow-checker escape hatch.** If you cannot state the invariant, you cannot justify the block.
- **Optimizing without a profile.** The hot spot is usually not where intuition points.
- **Silent numeric truncation.** `as` hides overflow and sign changes; use `TryFrom` or checked arithmetic.
- **`println!` or bare `log` in production services.** It bypasses structured fields, spans, filtering, and redaction.
- **Skipping rustdoc warnings.** Broken intra-doc links and missing sections are API defects; deny warnings in CI.
- **Ignoring MSRV.** A dependency upgrade can silently raise the minimum Rust version.

## Official links

- The Rust Programming Language: <https://doc.rust-lang.org/book/>
- Rust API Guidelines: <https://rust-lang.github.io/api-guidelines/>
- The Rust Reference: <https://doc.rust-lang.org/reference/>
- The Rustonomicon: <https://doc.rust-lang.org/nomicon/>
- Rust Performance Book: <https://nnethercote.github.io/perf-book/>
- Effective Rust: <https://effective-rust.com/>
- The Cargo Book: <https://doc.rust-lang.org/cargo/>
- Clippy lints: <https://rust-lang.github.io/rust-clippy/>
- Tokio tutorial: <https://tokio.rs/tokio/tutorial>
- Miri: <https://github.com/rust-lang/miri>
