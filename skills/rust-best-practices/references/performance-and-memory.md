# Performance and memory

Rust's zero-cost abstractions are real, but they are not automatic. Performance work starts with a measurement, not a rewrite. The most common wins are algorithmic: fewer allocations, less copying, better data layout, and avoiding work that the program does not need.

## Contents

- [Profile first](#profile-first)
- [Release profile](#release-profile)
- [Allocations](#allocations)
- [Iterators and collections](#iterators-and-collections)
- [Data layout](#data-layout)
- [Inlining and codegen](#inlining-and-codegen)
- [Benchmarking](#benchmarking)
- [Common pitfalls](#common-pitfalls)
- [Checklist](#checklist)

## Profile first

1. Reproduce the slow path with a realistic workload and input size.
2. Measure wall-clock time and allocations; a profiler that only shows CPU time can miss allocation and I/O costs.
3. Optimize the measured hot spot, then re-measure.
4. Keep a benchmark or regression test for the path you optimized.

Useful tools:

- `cargo flamegraph` for CPU profiles;
- `perf` on Linux, Instruments on macOS, ETW/WPA on Windows;
- `criterion` for microbenchmarks and regression tracking;
- `dhat` or a counting allocator for allocation profiles;
- `hyperfine` for command-line wall-clock comparisons.

Do not optimize code that is not on a measured hot path. A clone in a startup path is not the same as a clone per request.

## Release profile

The default release profile is good, but production binaries often benefit from explicit settings:

```toml
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
panic = "abort"      # smaller binary; no unwinding (check catch_unwind usage)
strip = true         # remove symbols from the shipped binary
```

- `lto = "fat"` and `codegen-units = 1` improve optimization at the cost of build time.
- `panic = "abort"` reduces binary size and removes unwind tables, but it breaks `catch_unwind` and changes failure behavior. Do not enable it in a library or a process that relies on unwinding.
- `strip = true` keeps debug info out of the shipped binary; keep a separate debug build for diagnostics.
- `target-cpu=native` can improve performance but produces a binary tuned to the build machine. Use it only when the deployment CPU is known.
- PGO (profile-guided optimization) is a next step for mature, CPU-bound workloads: build with instrumentation, run a representative workload, then rebuild with the profile. It is not a substitute for algorithmic fixes.

## Allocations

Allocations are often the dominant cost after algorithms. Fix them in this order:

1. **Avoid unnecessary allocations.** Borrow instead of cloning; return `&str`/`&[T]`; use `Cow` when ownership is conditional.
2. **Reuse allocations.** `clear()` and refill a `Vec` instead of creating a new one; `clone_from` reuses the destination's capacity; `drain` moves elements out while keeping the allocation.
3. **Pre-size collections.** Use `Vec::with_capacity(n)` when the size is known or a good upper bound exists.
4. **Choose a better container.** `SmallVec`/`ArrayVec` for usually-small or fixed-capacity collections; `Box<[T]>` for fixed-size heap data; `ThinVec` for nullable collections with niche optimization.
5. **Avoid formatting in hot paths.** Use `write!` into a reused buffer or return `&'static str` when the text is fixed.

```rust
fn render(items: &[Item]) -> String {
    let mut out = String::with_capacity(items.len() * 32);
    for item in items {
        use std::fmt::Write;
        write!(out, "{}: {}\n", item.id, item.name).expect("writing to a String cannot fail");
    }
    out
}
```

`format!` allocates; `write!` writes into an existing buffer. In a loop, that difference is often measurable.

## Iterators and collections

- Prefer iterator adapters to manual index loops; they express intent and often eliminate bounds checks.
- Keep iterators lazy and collect once at the end, or not at all.
- Avoid intermediate `collect()` calls that allocate a temporary only to iterate again.
- Use the entry API for insert-or-update map operations:

```rust
let counter = counts.entry(key).or_insert(0);
*counter += 1;
```

- Use `drain` to reuse a collection's allocation, and `extend` for batch insertions.
- Match the container to the access pattern:

| Need | Container |
| --- | --- |
| Ordered sequence, push/pop, iteration | `Vec<T>` |
| Queue/deque at both ends | `VecDeque<T>` |
| Priority queue | `BinaryHeap<T>` |
| Fast unordered lookup | `HashMap<K, V>` |
| Sorted keys or range queries | `BTreeMap<K, V>` |
| Insertion order preserved | `IndexMap<K, V>` (indexmap crate) |
| Membership and dedup | `HashSet`/`BTreeSet` |

Avoid `LinkedList` unless you have measured a specific need; it has poor cache locality. Avoid linear `Vec::contains` for membership tests on large collections.

- Use a faster hasher (`ahash`, `FxHashMap`) only when the hash map is hot and DoS resistance is not required. The default `SipHash` is safer for untrusted input.
- Wrap many small reads/writes in `BufReader`/`BufWriter`; each unbuffered syscall is expensive.

## Data layout

- Use the smallest integer type that fits the domain, but do not use `u8` for a counter that can exceed 255. Convert with `TryFrom`, not `as`.
- Group fields accessed together; separate hot and cold fields if profiling shows cache misses.
- Prefer arrays of values (`Vec<T>`) over arrays of pointers (`Vec<Box<T>>`) when the values are small and owned together.
- Box large enum variants so the enum's size is not dominated by its largest variant:

```rust
enum Message {
    Small(u32),
    Large(Box<LargePayload>),
}
```

- Use `Box<[T]>` for fixed-size heap data; the length lives in the pointer, and the collection cannot grow accidentally.
- Consider struct-of-arrays layout for large numeric workloads where vectorization or cache behavior matters.

## Inlining and codegen

- Let the compiler inline by default. `#[inline]` is a hint for small functions in other crates or hot generic code; it is not a performance switch to sprinkle everywhere.
- Use `#[inline(always)]` only on a proven hot path, and document why.
- Move cold error/panic/fallback paths into `#[cold]` and `#[inline(never)]` functions so hot code stays small and instruction-cache friendly.
- Avoid `#[inline(never)]` on hot functions; it can prevent optimization across crate boundaries.
- Measure the effect. Inlining changes can make code faster, slower, or larger without moving the benchmark.

## Benchmarking

```rust
use std::hint::black_box;

fn bench_parse(c: &mut criterion::Criterion) {
    let input = std::fs::read_to_string("fixtures/large.json").unwrap();
    c.bench_function("parse large", |b| {
        b.iter(|| {
            let value: serde_json::Value = serde_json::from_str(black_box(&input)).unwrap();
            black_box(value);
        });
    });
}
```

- Benchmark in release mode with `cargo bench`.
- Use `black_box` so the optimizer does not delete the work.
- Benchmark realistic inputs and sizes; a microbenchmark with tiny inputs can mislead.
- Compare distributions over multiple runs, not a single number.
- Keep benchmarks in `benches/` with `harness = false` for Criterion.

## Common pitfalls

- **Optimizing without a profile.** The hot spot is often not where intuition points.
- **Cloning in a loop to satisfy the borrow checker.** Fix the ownership, not the symptom.
- **Collecting intermediate results.** `filter().collect::<Vec<_>>().iter().map(...)` allocates for no reason.
- **`format!` in a hot path.** Use `write!` into a reused buffer.
- **Pre-allocating wildly.** `with_capacity` with a huge upper bound can waste more than it saves.
- **Choosing a faster hasher for untrusted input.** It removes hash-flooding resistance.
- **`target-cpu=native` in a portable binary.** It can produce illegal instructions on older CPUs.
- **`panic = "abort"` without checking `catch_unwind`.** It changes behavior in ways tests may not catch.
- **Micro-optimizing a cold path.** Measure before and after; if the benchmark does not move, revert the complexity.

## Checklist

- [ ] The optimization targets a measured hot spot with a reproducible workload.
- [ ] Algorithmic and allocation fixes come before inlining or codegen flags.
- [ ] Collections are pre-sized or reused where the size is known.
- [ ] No `format!` in a measured hot loop.
- [ ] Iterators are lazy and collected once, or not at all.
- [ ] Large enum variants are boxed when the enum is hot or widely stored.
- [ ] Release profile settings are intentional and tested.
- [ ] Benchmarks use release mode, `black_box`, and realistic inputs.
