# Ownership, borrowing, and lifetimes

Ownership is the foundation of Rust's safety guarantees. The goal is not to memorize borrow-checker workarounds; it is to make the data flow explicit: who owns a value, who borrows it, how long the borrow lives, and who may mutate it.

## Contents

- [The mental model](#the-mental-model)
- [Choosing a parameter type](#choosing-a-parameter-type)
- [Borrow instead of clone](#borrow-instead-of-clone)
- [Cow: conditional ownership](#cow-conditional-ownership)
- [Lifetimes](#lifetimes)
- [Smart pointers and interior mutability](#smart-pointers-and-interior-mutability)
- [Moves, drop, and take/replace](#moves-drop-and-takereplace)
- [Borrow-checker fixes](#borrow-checker-fixes)
- [Pin and self-referential data](#pin-and-self-referential-data)
- [Checklist](#checklist)

## The mental model

- Each value has one owner. When the owner goes out of scope, the value is dropped.
- A borrow is a temporary reference: `&T` is shared, `&mut T` is exclusive.
- You may have many shared borrows or exactly one mutable borrow, never both at once.
- A borrow cannot outlive its owner. Lifetimes describe that relationship; they do not change runtime behavior.
- Moving transfers ownership; the original binding becomes invalid.

The borrow checker is checking a data-flow design. When it rejects code, the usual question is not "how do I silence it?" but "who should own this value, and for how long?"

## Choosing a parameter type

| You need | Take | Why |
| --- | --- | --- |
| Read a string | `&str` | Accepts `String` and string literals through deref coercion |
| Read a slice | `&[T]` | Accepts `Vec<T>`, arrays, and slices |
| Read a path | `&Path` or `impl AsRef<Path>` | Accepts `Path`, `PathBuf`, `&str`, and `String` |
| Store a string | `String` or `impl Into<String>` | The callee needs an owned value |
| Mutate in place | `&mut T` | Exclusive borrow |
| Consume a value | `T` | The callee takes ownership |
| Accept a flexible borrowed form | `impl AsRef<T>` / `impl Borrow<T>` | Avoids exposing a concrete container |

Avoid `&String`, `&Vec<T>`, and `&PathBuf` in public signatures unless you need the container's extra API. Use `&str`, `&[T]`, and `&Path`:

```rust
use std::path::Path;

fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

fn sum(values: &[i64]) -> i64 {
    values.iter().sum()
}

fn load(path: impl AsRef<Path>) -> std::io::Result<String> {
    std::fs::read_to_string(path)
}
```

When the callee needs to keep the string, take ownership:
```rust
#[derive(Debug)]
struct Name(String);

impl Name {
    fn new(value: impl Into<String>) -> Self {
        Self(value.into())
    }
}
```

## Borrow instead of clone

Clone when:

- the result must outlive the borrow or be stored;
- the value crosses a thread or task boundary;
- the caller and callee need independent mutation;
- the value is a deliberate snapshot or cache.

Do not clone when:

- you only read the value;
- the value is passed to a function that borrows;
- a temporary transformation can be done through a reference;
- the clone exists only to quiet the borrow checker.

A clone that exists to satisfy the borrow checker usually hides a design problem. Before adding it, try:

1. Shortening the borrow's scope.
2. Splitting a borrow into disjoint fields.
3. Using `iter()`/`iter_mut()` instead of consuming the collection.
4. Returning owned data from the function that creates it.
5. Using `Cow` when ownership is conditional.

`to_owned()`, `to_string()`, and `.clone()` all allocate for `String` and `Vec`; they are not free just because the syntax is short.

## Cow: conditional ownership

`Cow<'a, T>` (clone-on-write) borrows when the input does not need changing and owns only when it does:

```rust
use std::borrow::Cow;

fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input)
    }
}
```

Use `Cow` for parsers, normalizers, configuration values, and functions that often return the input unchanged. Do not use it when the value is always mutated or always stored; a plain `String` is simpler.

## Lifetimes

Lifetime elision covers most functions:

1. Each elided input reference gets its own lifetime parameter.
2. If there is exactly one input lifetime, it is assigned to all elided output references.
3. If one input is `&self` or `&mut self`, its lifetime is assigned to elided output references.

Only annotate lifetimes when elision cannot express the relationship:

```rust
fn longest<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() { left } else { right }
}
```

A struct that borrows data must carry a lifetime:
```rust
struct Parser<'a> {
    input: &'a str,
    position: usize,
}

impl<'a> Parser<'a> {
    fn new(input: &'a str) -> Self {
        Self { input, position: 0 }
    }
}
```

Guidelines:

- Prefer owned data in long-lived structs unless borrowing is a measured win.
- Use `'_` when a lifetime is inferable and does not need a name.
- `'static` means "lives for the entire program", not "is a global". String literals are `&'static str`; `Box::leak` produces one but leaks memory.
- Lifetimes on public APIs are part of the contract. Changing them can be a semver-relevant change.
- Higher-ranked bounds such as `for<'a> Fn(&'a str)` are for generic closures over references; use them only when the simpler bound does not work.

## Smart pointers and interior mutability

| Type | Use when | Thread-safe |
| --- | --- | --- |
| `Box<T>` | Indirection, recursive types, trait objects, large values | Yes if `T: Send` |
| `Rc<T>` | Shared immutable ownership in one thread | No |
| `Arc<T>` | Shared immutable ownership across threads | Yes if `T: Send + Sync` |
| `Cell<T>` | Copy values with interior mutability, one thread | No |
| `RefCell<T>` | Interior mutability with runtime borrow checks, one thread | No |
| `Mutex<T>` | Shared mutable state across threads | Yes |
| `RwLock<T>` | Many readers, few writers across threads | Yes |
| `OnceLock<T>` / `LazyLock<T>` | One-time initialization of shared state | Yes |

Rules:

- `Rc` and `RefCell` are single-threaded. Do not use them in async tasks that may move across threads or in `Send` types.
- `Arc` alone gives shared immutable access. Use `Arc<Mutex<T>>` or `Arc<RwLock<T>>` for shared mutation.
- Keep mutex critical sections short and never hold a guard across `.await`.
- Prefer message passing over shared mutable state when the ownership is naturally partitioned.
- `RefCell` borrow panics at runtime; treat a borrow conflict as a design bug, not a control-flow tool.

## Moves, drop, and take/replace

Moving a value transfers ownership. To move a value out of a `&mut` without cloning, use `mem::take` or `mem::replace`:

```rust
use std::mem;

fn take_payload(buffer: &mut Vec<u8>) -> Vec<u8> {
    mem::take(buffer) // leaves an empty Vec in place
}

fn replace_state(state: &mut Option<String>) -> Option<String> {
    state.take() // same idea for Option
}
```

Drop order:

- Struct fields drop in declaration order, top to bottom.
- Local variables drop in reverse declaration order.
- Do not rely on drop order for correctness; use explicit scopes, RAII guards, or `drop()` when the order matters.

`Clone` versus `Copy`:

- Implement `Copy` only for small, simple types where bitwise copying is valid and cheap (commonly up to a few machine words).
- Implement `Clone` for types where copying has a real cost; callers should see the cost in the type system.
- `clone_from` can reuse an existing allocation; use it when repeatedly overwriting a large value.

## Borrow-checker fixes

| Symptom | Try |
| --- | --- |
| "cannot borrow as mutable more than once" | Split fields, scope the borrows, use `split_at_mut`, or `iter_mut` |
| "returns a value referencing a local" | Return owned data, or take the owner as a parameter |
| "borrowed value does not live long enough" | Extend the owner's scope, store owned data, or add a lifetime parameter |
| "cannot move out of borrowed content" | `mem::take`, `Option::take`, or clone if ownership is genuinely required |
| Closure captures a borrowed value | Use `move`, clone before the move, or share through `Arc` |
| Async block holds a borrow across `.await` | Own or clone the data before the await; re-borrow afterwards |
| Iterator borrows a collection while it is mutated | Collect indices/keys first, use `retain`/`drain`, or split the borrow |

Do not use `unsafe` to bypass the borrow checker. If the safe version seems impossible, the design usually needs to change: own the data, split the state, or introduce a synchronization boundary.

## Pin and self-referential data

`Pin<P>` guarantees that the pointee will not move. It is required for self-referential structs and for async futures that hold references across suspension points.

- Application code rarely needs `Pin` directly.
- Use `Box::pin(value)` to pin a future on the heap.
- When implementing `Future`, use `Pin<&mut Self>` and be careful with structural pinning.
- Do not add `Pin` to a type "just in case"; it complicates the API and is usually unnecessary.

## Checklist

- [ ] Parameters use `&str`, `&[T]`, and `&Path` where a borrow is enough.
- [ ] Every `.clone()` has a reason: store, send, share, or snapshot.
- [ ] Lifetimes are explicit only where elision cannot express the contract.
- [ ] `Rc`/`Arc`/`RefCell`/`Mutex` are chosen for the actual threading model.
- [ ] Lock guards are dropped before `.await` or long-running work.
- [ ] Moves out of `&mut` use `mem::take`/`replace` instead of cloning.
- [ ] No `unsafe` is used to silence the borrow checker.
