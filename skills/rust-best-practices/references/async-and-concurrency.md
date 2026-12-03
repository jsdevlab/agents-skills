# Async and concurrency

Async Rust is cooperative: a future makes progress only when the executor polls it. Two rules follow from that: never block the executor, and never hold a non-async lock across an `.await`. Most async bugs are violations of one of those rules.

## Contents

- [Async mental model](#async-mental-model)
- [Runtime choice](#runtime-choice)
- [Do not block the executor](#do-not-block-the-executor)
- [Locks and .await](#locks-and-await)
- [Running futures concurrently](#running-futures-concurrently)
- [Streams and bounded concurrency](#streams-and-bounded-concurrency)
- [Spawning tasks and JoinSet](#spawning-tasks-and-joinset)
- [Channels and backpressure](#channels-and-backpressure)
- [Cancellation and shutdown](#cancellation-and-shutdown)
- [Async traits](#async-traits)
- [Send, Sync, and sharing](#send-sync-and-sharing)
- [Threads, rayon, and atomics](#threads-rayon-and-atomics)
- [Common pitfalls](#common-pitfalls)
- [Checklist](#checklist)

## Async mental model

- `async fn` returns a future; the body does not run until the future is polled.
- `.await` yields control to the executor when the future is not ready.
- Futures are lazy: creating one does nothing until it is awaited, joined, spawned, or otherwise polled.
- A future may be cancelled by dropping it; cleanup that must always run belongs in a guard or a spawned task with its own shutdown path.
- Async is not automatically parallel. `join!` runs futures concurrently on one task; `spawn` creates independent tasks the runtime can schedule on multiple workers.

## Runtime choice

Use one runtime per application, typically Tokio:

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    run().await
}
```

- `#[tokio::main]` defaults to the multi-thread runtime. Use `#[tokio::main(flavor = "current_thread")]` for small tools, tests, or single-threaded workloads.
- Do not create a runtime inside a runtime; use `Handle::current()` or pass the runtime where it is needed.
- Configure worker threads deliberately for CPU-heavy services; the default is usually fine for I/O-bound work.
- Libraries should not start a runtime or assume Tokio. Expose async functions and let the application choose the runtime.

## Do not block the executor

Blocking calls stop the worker thread and stall every task scheduled on it.

| Blocking | Async replacement |
| --- | --- |
| `std::thread::sleep` | `tokio::time::sleep(...).await` |
| `std::fs` | `tokio::fs` |
| CPU-heavy computation | `tokio::task::spawn_blocking` or a dedicated worker |
| Synchronous database driver | An async driver, or `spawn_blocking` |
| Long CPU loop in async code | `spawn_blocking`, or `yield_now().await` at safe points |

```rust
async fn hash_file(path: PathBuf) -> anyhow::Result<String> {
    let digest = tokio::task::spawn_blocking(move || {
        let bytes = std::fs::read(&path)?;
        Ok::<_, std::io::Error>(blake3::hash(&bytes).to_hex().to_string())
    })
    .await??;
    Ok(digest)
}
```

`spawn_blocking` is for work that is blocking or CPU-bound, not for every function. The blocking pool has a limit; do not turn it into an unbounded thread spawner.

## Locks and .await

Never hold a `std::sync::Mutex` guard across `.await`. The guard is not `Send`, and even on a current-thread runtime it can deadlock the task:

```rust
// Bad: guard lives across the await
let mut guard = state.lock().unwrap();
let value = fetch().await?;
guard.value = value;

// Good: take what you need, drop the guard, await, then lock briefly
let current = {
    let guard = state.lock().unwrap();
    guard.value.clone()
};
let value = fetch(current).await?;
state.lock().unwrap().value = value;
```

- Prefer `std::sync::Mutex` for short critical sections that do not await.
- Use `tokio::sync::Mutex` only when the lock must be held across `.await`, and keep the critical section small.
- `RwLock` is for read-heavy shared state; it is not automatically faster than a mutex.
- If you find yourself locking across an await, consider restructuring: own the data, use a channel, or split the state.

## Running futures concurrently

```rust
// Wait for all; no early return.
let (a, b) = tokio::join!(fetch_a(), fetch_b());

// Wait for all; return the first error.
let (a, b) = tokio::try_join!(fetch_a(), fetch_b())?;

// Race: first completion wins, the rest are cancelled.
tokio::select! {
    result = fetch_a() => handle(result?),
    _ = tokio::signal::ctrl_c() => shutdown(),
}
```

- `join!` is for independent futures whose results are all needed.
- `try_join!` is for independent fallible futures; it returns early on the first error.
- `select!` is for racing and cancellation. Only use futures that are cancellation-safe; `tokio::time::sleep` and `mpsc::Receiver::recv` are, but `read_exact` and many stateful futures are not.
- If a future is not cancellation-safe and must complete, spawn it or run it in a separate task.

## Streams and bounded concurrency

- A `Stream` is the async analogue of an iterator. Use `StreamExt::next` and `while let Some(item) = stream.next().await` to consume it.
- For a collection of independent I/O operations, use `futures::stream::iter(...).map(...).buffer_unordered(n)` to keep at most `n` futures in flight. Use `try_buffer_unordered(n)` when the operations are fallible.
- `for_each_concurrent(Some(n), |item| async { ... }).await` is the concise form when result order does not matter.
- Do not use `FuturesUnordered` without a concurrency cap for unbounded input; it becomes an unbounded queue.
- Streams are lazy like iterators: an adapter does nothing until the stream is polled.

## Spawning tasks and JoinSet

```rust
let mut set = tokio::task::JoinSet::new();
for url in urls {
    set.spawn(async move { fetch(&url).await });
}

while let Some(result) = set.join_next().await {
    let value = result??;
    handle(value);
}
```

- `tokio::spawn` requires the future to be `Send + 'static`; borrow only owned data or `Arc` handles.
- Clone the `Arc`, not the data behind it, before moving it into a task.
- Use `JoinSet` for a dynamic collection of tasks; it joins, cancels, and reports panics.
- A spawned task that panics does not crash the runtime; the panic is returned by the join handle. Handle it.
- Do not spawn a task for work that must finish before the response; await it directly.

## Channels and backpressure

| Pattern | Channel |
| --- | --- |
| Work queue / multiple producers | `tokio::sync::mpsc::channel(capacity)` |
| Request-response | `tokio::sync::oneshot` |
| Publish-subscribe to all subscribers | `tokio::sync::broadcast` |
| Latest value for many observers | `tokio::sync::watch` |

- Use bounded `mpsc` channels by default; an unbounded queue converts overload into unbounded memory growth.
- Decide the overload policy explicitly: block the producer, drop the oldest item, reject with an error, or shed load.
- `broadcast` reports `Lagged` when a subscriber falls behind; handle it instead of ignoring it.
- `watch` is for state that is overwritten, not for a sequence of events.
- Close channels by dropping senders so receivers terminate their loops.

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel(64);

tokio::spawn(async move {
    while let Some(job) = rx.recv().await {
        process(job).await;
    }
});
```

## Cancellation and shutdown

- Dropping a future cancels it. Cleanup that must run belongs in a `Drop` guard or an explicitly spawned shutdown path.
- Use `tokio_util::sync::CancellationToken` (the `tokio-util` crate with the `sync` feature) for cooperative shutdown across tasks:

```rust
let token = CancellationToken::new();
let child = token.clone();

tokio::spawn(async move {
    tokio::select! {
        _ = child.cancelled() => { /* clean shutdown */ }
        result = serve() => result?,
    }
});

// Later
token.cancel();
```

- Propagate shutdown to child tasks; do not rely on the runtime dropping everything at process exit.
- Give shutdown a deadline. A task that ignores cancellation can hang the graceful path.
- Use `tokio::signal::ctrl_c()` or the platform signal stream at the application boundary.

## Async traits

- Native `async fn` in traits is stable (Rust 1.75+). Prefer it over `async_trait` when you do not need `dyn` compatibility.
- For async closures, use `AsyncFn`/`AsyncFnMut`/`AsyncFnOnce` bounds (Rust 1.85+) instead of `F: Fn() -> Fut, Fut: Future`.
- For `dyn`-compatible async traits, either use the `async_trait` crate or return `Pin<Box<dyn Future<Output = T> + Send + '_>>` explicitly.
- Document whether a trait's futures are `Send`; spawned callers depend on it.

## Send, Sync, and sharing

- `Send` means a type can move across threads; `Sync` means a reference can be shared across threads.
- `tokio::spawn` requires `Send + 'static` futures. Borrowed data must be owned or shared through `Arc`.
- `Rc`/`RefCell` are not `Send`; use `Arc`/`Mutex` for cross-thread sharing.
- Public futures should be `Send` when the intended runtime spawns them. Assert it in a test so a later change cannot silently break callers.
- Do not implement `Send`/`Sync` manually unless you can state and maintain the safety invariants; prefer letting the compiler derive them.

## Threads, rayon, and atomics

- Use `std::thread::scope` to borrow stack data across threads without `Arc`:

```rust
let mut data = vec![1, 2, 3];
std::thread::scope(|scope| {
    for item in &mut data {
        scope.spawn(move || *item += 1);
    }
});
```

- Use `rayon::par_iter()` for CPU-bound data parallelism over collections.
- Use atomics for small shared flags and counters, not for complex state. Prefer a lock or a channel when the invariant spans multiple values.
- Choose the weakest correct `Ordering`: `Relaxed` when no synchronization is needed, `Acquire`/`Release` for publication and consumption, `SeqCst` when unsure. Do not use `SeqCst` as a blanket default without understanding the cost.
- Prefer `thread_local!` with `Cell`/`RefCell` over `static mut`.

## Common pitfalls

- **Holding a `std::sync::Mutex` guard across `.await`.** It may deadlock or fail to compile with `Send` bounds.
- **Blocking the executor with `std::fs`, `std::thread::sleep`, or CPU-heavy code.**
- **Unbounded channels.** They hide overload and eventually exhaust memory.
- **Ignoring `select!` cancellation safety.** A partially completed future may lose data or leave state inconsistent.
- **Spawning tasks that outlive their borrowed data.** Use owned data or `Arc`.
- **Treating `join!` as parallelism.** It is concurrency on one task; `spawn` is what uses multiple workers.
- **Assuming dropping a task runs async cleanup.** Drop is synchronous; use guards or explicit shutdown.
- **Creating a runtime per request.** Create one at the application boundary.

## Checklist

- [ ] No blocking calls on the async executor; CPU-heavy work uses `spawn_blocking`.
- [ ] No `std::sync` lock guard is held across `.await`.
- [ ] Channels are bounded and the overload policy is explicit.
- [ ] Futures used in `select!` are cancellation-safe, or they are spawned.
- [ ] Shutdown is cooperative and has a deadline.
- [ ] Spawned futures are `Send + 'static` and own their data.
- [ ] Async traits document whether their futures are `Send`.
- [ ] Atomics use the weakest correct ordering and do not encode complex state.
