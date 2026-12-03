# Unsafe and FFI

`unsafe` does not mean "dangerous"; it means "the compiler cannot check this, so the programmer must uphold a stated invariant." A safe wrapper around `unsafe` code must be sound for every possible input, not just the inputs the author had in mind.

## Contents

- [When unsafe is justified](#when-unsafe-is-justified)
- [The safety contract](#the-safety-contract)
- [Sound abstractions](#sound-abstractions)
- [MaybeUninit and initialization](#maybeuninit-and-initialization)
- [Send and Sync](#send-and-sync)
- [Rust 2024 unsafe syntax](#rust-2024-unsafe-syntax)
- [FFI patterns](#ffi-patterns)
- [Verification](#verification)
- [Review checklist](#review-checklist)

## When unsafe is justified

Use `unsafe` only when:

- calling an FFI function or exposing a Rust function to another language;
- implementing a low-level abstraction the standard library does not provide;
- a profiled hot path needs an operation the safe API cannot express, and you can prove the invariant.

Do not use `unsafe` to:

- bypass the borrow checker because a design is inconvenient;
- avoid an allocation or a bounds check without a measurement;
- suppress a warning;
- "just try it" and see whether tests pass.

If you cannot state the invariant in one precise sentence, you are not ready to write the block.

## The safety contract

Every `unsafe` block gets a `// SAFETY:` comment explaining why the operation is valid at that point:

```rust
/// Returns the element at `index` without a bounds check.
///
/// # Safety
///
/// `index` must be less than `slice.len()`.
pub unsafe fn get_unchecked_str(slice: &[&str], index: usize) -> &str {
    // SAFETY: the caller guarantees index < slice.len().
    unsafe { *slice.get_unchecked(index) }
}
```

Rules:

- Put `// SAFETY:` directly above the `unsafe` block or operation.
- For an `unsafe fn`, write a `# Safety` section in the rustdoc comment that lists every caller obligation.
- State the invariant, not the history ("the caller checked it earlier" is not an invariant).
- Keep the block as small as possible; mark only the operation that requires unsafety.
- If a safe function contains an `unsafe` block, the function must be sound for all safe inputs. A safe function that can cause UB is a bug, even if it is documented.

## Sound abstractions

A safe wrapper is sound when no sequence of safe calls can cause undefined behavior.

- Check every input the wrapper receives from safe code.
- Do not expose a constructor that can create an invalid value unless it is `unsafe` and documents the requirement.
- Do not let a safe method produce a dangling pointer, aliased `&mut`, or uninitialized value.
- Keep internal invariants in private fields; validate at construction and after every mutation.
- Prefer existing safe abstractions (`Vec`, `Option`, `MaybeUninit` helpers) over hand-rolled memory management.

## MaybeUninit and initialization

`MaybeUninit<T>` represents memory that may not be initialized yet:

```rust
use std::mem::MaybeUninit;

let mut value = MaybeUninit::<u32>::uninit();
value.write(42);
// SAFETY: the value was initialized with write immediately above.
let value = unsafe { value.assume_init() };
assert_eq!(value, 42);
```

Rules:

- `assume_init()` requires the value to be fully initialized and valid for `T`.
- `mem::zeroed()` is valid only when all-zero bytes are a valid value of `T` (not for references, `NonZero*`, or enums with invalid discriminants).
- `mem::uninitialized()` is deprecated and unsound for most types; use `MaybeUninit`.
- For arrays and buffers, track how many elements are initialized; do not call `assume_init` on the whole buffer before every element is written.
- For arrays, use `[const { MaybeUninit::uninit() }; N]` and convert back with `MaybeUninit::<[T; N]>::from(array).assume_init()` once every element is initialized (stable since Rust 1.95). `array_assume_init` remains nightly-only.

## Send and Sync

`Send` and `Sync` are unsafe traits. Implement them manually only when you can guarantee the invariant:

```rust
use std::sync::{Arc, Mutex};

struct SharedBuffer {
    data: Arc<Mutex<Vec<u8>>>,
}
// No manual impl: Arc<Mutex<Vec<u8>>> is already Send + Sync.
```

- Prefer a type the compiler already knows is `Send`/`Sync`; manual impls are a red flag that deserves review.
- If you write an `unsafe impl`, the invariant must be enforced by the type's own fields and methods. "There is a mutex somewhere" is not an invariant; the mutex must be part of the type and guard every access that needs it.
- A raw pointer is not automatically `Send`/`Sync`; wrapping it does not make it safe.
- If the type contains a non-thread-safe field, fix the design instead of asserting thread safety. Use `PhantomData<*const T>` when the correct behavior is to opt out of `Send`/`Sync`.

## Rust 2024 unsafe syntax

Rust 2024 requires `unsafe` in more places so the obligations are visible:

```rust
unsafe extern "C" {
    fn c_function(value: i32) -> i32;
}

#[unsafe(no_mangle)]
pub extern "C" fn rust_function(value: i32) -> i32 {
    value + 1
}
```

- Wrap `extern` blocks in `unsafe extern`. Items are unsafe by default; mark the ones that are safe to call with `safe`.
- Use `#[unsafe(no_mangle)]`, `#[unsafe(export_name = "...")]`, and `#[unsafe(link_section = "...")]` in 2024-edition code.
- For older editions, the bare attribute forms are still accepted, but new code should follow the edition's syntax.
- `unsafe_op_in_unsafe_fn` is warn-by-default in Rust 2024; deny it and write explicit inner `unsafe` blocks.

## FFI patterns

- Use `#[repr(C)]` for structs passed across an FFI boundary; use `#[repr(transparent)]` for newtypes that must have the same ABI as their inner type.
- Keep FFI types simple: integers, pointers, and `#[repr(C)]` structs. Do not pass `String`, `Vec`, or trait objects across the boundary.
- Define ownership clearly: who allocates, who frees, and which function does each.
- Provide explicit `*_free` functions for values allocated in Rust and returned to C.
- Do not let a panic cross an `extern "C"` boundary. Catch it and translate it to an error code:

```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

#[unsafe(no_mangle)]
pub extern "C" fn safe_entry(value: i32) -> i32 {
    match catch_unwind(AssertUnwindSafe(|| rust_entry(value))) {
        Ok(result) => result,
        Err(_) => -1,
    }
}
```

- Use `extern "C-unwind"` only when both sides support unwinding and the ABI is documented; otherwise abort or catch.
- Document the lifetime and ownership contract for every pointer, and check null and alignment before dereferencing. Rust cannot validate a foreign pointer's lifetime at runtime.
- Use `bindgen` for C headers and `cbindgen` for generating C headers from Rust, but review the generated surface.
- Document thread-safety requirements at the boundary.

## Verification

- Run `cargo +nightly miri test` on the pure-Rust unsafe subset. Miri catches many UB patterns that tests miss, but it cannot execute arbitrary foreign functions; real FFI calls fail unless they are shimmed. Test the actual FFI boundary with C-side tests, sanitizers (ASan/TSan/UBSan), or integration tests against a real library.
- Add `cargo fuzz` targets for parsers, codecs, and FFI boundaries.
- Use `loom` for lock-free and concurrent data structures; Miri alone does not explore all interleavings.
- Run tests under different optimization levels; UB can be latent at `-O0` and visible at `-O3`.
- Review `unsafe` blocks in PRs with the `# Safety` contract in hand; a block without a stated invariant is not reviewable.

## Review checklist

- [ ] Every `unsafe` block has a `// SAFETY:` comment stating why it is valid.
- [ ] Every `unsafe fn` has a `# Safety` rustdoc section listing caller obligations.
- [ ] Safe wrappers are sound for all safe inputs; no safe API can cause UB.
- [ ] `unsafe` blocks are as small as possible.
- [ ] `MaybeUninit` values are fully initialized before `assume_init`.
- [ ] Manual `Send`/`Sync` impls have a documented invariant and a strong justification.
- [ ] Rust 2024 unsafe syntax is used for `extern`, `no_mangle`, and related attributes.
- [ ] FFI ownership, nullability, alignment, and panic behavior are documented and tested.
- [ ] Miri (and fuzzing/loom where applicable) runs in CI.
