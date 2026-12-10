---
name: testcontainers-rust
description: >-
  Use this skill to write reliable Rust integration tests with Testcontainers for Rust: GenericImage and ready-to-use testcontainers-modules for PostgreSQL, Redis, and other services; async and blocking runners; wait strategies; exposed ports and host addresses; networking and host-port exposure; Docker Compose; RAII cleanup; and CI. Trigger it when the user mentions Testcontainers, testcontainers-rs, Rust integration tests with Docker, test databases or queues in Rust, or container-based test infrastructure in Rust. Chinese cues — Rust 集成测试, Testcontainers Rust, 容器测试, 测试数据库, PostgreSQL 测试, Redis 测试, Docker 测试, 等待策略, 测试清理, tokio. Skip non-Rust Testcontainers usage and unit tests that do not need containers.
---

# Testcontainers for Rust

Testcontainers for Rust runs real services in disposable Docker containers from `cargo test`. Containers clean themselves up through RAII when they go out of scope, so the main risks are starting before the service is ready, hardcoding a host port, and choosing the wrong runner for a sync or async test.

## Prerequisites

- Docker or Podman installed and running.
- Rust 1.89 or newer for the current `testcontainers` crate (check its `rust-version`).
- `cargo add testcontainers` for async tests, or `cargo add testcontainers --features blocking` for synchronous tests.
- `testcontainers-modules` with the module feature you need, for example `postgres` or `redis`.

## Version requirements

- Docker Compose support requires **testcontainers 0.26.0+** and the `docker-compose` feature.
- `with_exposed_host_port`/`host-port-exposure` requires **testcontainers 0.25.1+**.
- `watchdog`, `reusable-containers`, `properties-config`, and `device-requests` are opt-in features.
- Keep `testcontainers-modules` aligned with the `testcontainers` version it re-exports.

## Core rules

1. **Use a module when one exists.** `testcontainers-modules` provides `postgres::Postgres`, `redis::Redis`, and other images with sensible defaults.
2. **Pick the right runner.** Use `AsyncRunner` with `#[tokio::test]`; use `SyncRunner` with `#[test]` and the `blocking` feature.
3. **Wait for readiness.** Use `WaitFor::message_on_stdout`, `WaitFor::healthcheck`, `WaitFor::http`, or a module's defaults. Never `std::thread::sleep`.
4. **Use mapped ports.** `with_exposed_port` maps to a random host port; fetch it with `get_host_port_ipv4`.
5. **Let RAII clean up.** A container is removed when it is dropped. Set `TESTCONTAINERS_COMMAND=keep` when you need to inspect it; enable the `watchdog` feature if the test process may be killed with Ctrl+C or `kill`.
6. **Keep tests independent.** Each test gets its own container; use Docker Compose only for a multi-service stack.

## Workflow

1. **Choose a module** from `testcontainers-modules` when available; otherwise use `GenericImage`.
2. **Add the dependency and feature** (`postgres`, `redis`, `blocking`, `docker-compose`, `host-port-exposure`).
3. **Start** with `AsyncRunner` or `SyncRunner`.
4. **Wait** with the module's readiness or an explicit `with_wait_for`.
5. **Connect** using `get_host()` and `get_host_port_ipv4(...)`.
6. **Run** assertions, then let the container drop or keep it explicitly for debugging.
7. **Run** `cargo test` with Docker available.

## Quick start: async generic container

```rust
use testcontainers::{
    core::{IntoContainerPort, WaitFor},
    runners::AsyncRunner,
    GenericImage,
};

#[tokio::test]
async fn redis_works() -> Result<(), Box<dyn std::error::Error>> {
    let container = GenericImage::new("redis", "7.2.4")
        .with_exposed_port(6379.tcp())
        .with_wait_for(WaitFor::message_on_stdout("Ready to accept connections"))
        .start()
        .await?;

    let host = container.get_host()?;
    let port = container.get_host_port_ipv4(6379.tcp())?;
    let url = format!("redis://{host}:{port}");

    // Connect with your Redis client...
    let _ = url;
    Ok(())
}
```

`with_exposed_port` and `with_wait_for` are inherent `GenericImage` methods. Import `ImageExt` when you need `with_env_var`, `with_startup_timeout`, `with_network`, and the other extension methods.

## Quick start: sync module

```rust
use testcontainers_modules::{postgres, testcontainers::runners::SyncRunner};

#[test]
fn postgres_works() {
    let container = postgres::Postgres::default().start().unwrap();
    let host = container.get_host().unwrap();
    let port = container.get_host_port_ipv4(5432).unwrap();
    let url = format!("postgres://postgres:postgres@{host}:{port}/postgres");
    let _ = url;
}
```

The module re-exports `testcontainers`, so you do not need to depend on it separately when using `testcontainers-modules`. Enable the module feature (`postgres`) and, for sync tests, the `blocking` feature.

## Modules

`testcontainers-modules` provides community-maintained images. Enable only the features you need:

```bash
cargo add testcontainers --dev
cargo add testcontainers-modules --dev --features postgres,redis
```

- `postgres::Postgres::default()`
- `redis::Redis::default()`
- Other modules follow the same pattern; check the module crate's feature names and defaults.
- Override defaults with `ImageExt`: `with_tag`, `with_env_var`, `with_cmd`, `with_startup_timeout`.
- Use `ContainerRequest<Module>` when a helper returns a configured request rather than a container.

## Generic images

```rust
use testcontainers::{
    core::{IntoContainerPort, WaitFor},
    runners::SyncRunner,
    GenericImage, ImageExt,
};

#[test]
fn nginx_works() {
    let container = GenericImage::new("nginx", "1.27-alpine")
        .with_exposed_port(80.tcp())
        .with_env_var("APP_ENV", "test")
        .with_wait_for(WaitFor::http(
            testcontainers::core::wait::HttpWaitStrategy::new("/")
                .with_port(80.tcp()),
        ))
        .start()
        .unwrap();

    let host = container.get_host().unwrap();
    let port = container.get_host_port_ipv4(80.tcp()).unwrap();
    let _ = format!("http://{host}:{port}");
}
```

`WaitFor::http` requires the `http_wait_plain` feature; the module may enable it for you. Use a path the image actually serves: plain `nginx` returns 200 on `/`, not `/health`. For simple services, a stdout/stderr message or healthcheck is enough.

## Wait strategies

`WaitFor` supports:

- `message_on_stdout("...")`, `message_on_stderr("...")`, `message_on_either_std("...")`
- `healthcheck()`
- `http(HttpWaitStrategy)` (feature-gated)
- `seconds(n)`, `millis(n)` for fixed delays; use only as a last resort
- `log(LogWaitStrategy)`, `exit(ExitWaitStrategy)` for advanced cases

Set a startup timeout with `.with_startup_timeout(Duration::from_secs(60))` on the image extension. The default is usually 60 seconds.

## Networking

- `with_exposed_port(8080.tcp())` publishes the container port on a random host port.
- `with_mapped_port(host_port, container_port)` pins a host port; avoid it in parallel tests.
- `get_host()` returns the host that reaches the container; use it instead of assuming `localhost`.
- `with_network("name")` attaches the container to an **existing** named network; the crate has no network-creation API.
- `with_exposed_host_port(port)` (feature `host-port-exposure`) lets a container reach a host service via `host.testcontainers.internal`.

For multi-service stacks, prefer Docker Compose over hand-wiring several containers.

## Docker Compose

```bash
cargo add testcontainers --dev --features docker-compose
```

```rust
use testcontainers::compose::DockerCompose;

#[tokio::test]
async fn compose_stack_works() -> Result<(), Box<dyn std::error::Error>> {
    let mut compose = DockerCompose::with_local_client(&["tests/docker-compose.yml"]);
    compose.up().await?;

    let redis = compose.service("redis").expect("redis service");
    let host = redis.get_host().await?;
    let port = redis.get_host_port_ipv4(6379).await?;
    let _ = format!("redis://{host}:{port}");

    compose.down().await?;
    Ok(())
}
```

- Compose support is async-only in the current crate.
- `DockerCompose::with_local_client` uses the local `docker compose` CLI; `with_containerised_client` runs compose in a container.
- `up()` uses Docker Compose's `--wait` behavior; define health checks in the compose file.
- `down()` consumes the compose value and removes the stack; dropping it cleans up automatically.

## Build images and copy files

```rust
use testcontainers::{
    core::{BuildImageOptions, WaitFor},
    runners::AsyncRunner,
    GenericBuildableImage,
};

let image = GenericBuildableImage::new("myapp", "test")
    .with_dockerfile("./Dockerfile")
    .build_image_with(BuildImageOptions::new().with_skip_if_exists(true))
    .await?;

let container = image
    .with_wait_for(WaitFor::message_on_stdout("ready"))
    .start()
    .await?;
```

- `with_dockerfile_string(...)` builds from inline Dockerfile text; `with_file`/`with_data` add build-context files.
- `BuildImageOptions` supports `skip_if_exists`, `no_cache`, and build arguments.
- The blocking API uses `SyncBuilder`/`SyncRunner` and requires the `blocking` feature.
- `ImageExt::with_copy_to` stages files before startup; `container.copy_file_from(path, destination).await?` collects artifacts from a running container.

## CI

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
- run: cargo test
```

- GitHub-hosted Ubuntu runners have Docker.
- Enable the features you need in `[dev-dependencies]`, for example `testcontainers = { version = "...", features = ["blocking", "docker-compose", "http_wait_plain"] }`.
- Avoid `cargo test --all-features`: `ring` (default), `aws-lc-rs`, and `ssl` are alternative crypto providers, and `--all-features` also enables every feature of the crate under test.
- Increase the test timeout for image pulls and startup.
- Cache `~/.cargo` and `target` as usual, but not container state.
- For a feature matrix, run one explicit feature set per job.

## Anti-patterns

- **`std::thread::sleep` before connecting.** Use a `WaitFor` strategy.
- **Using `AsyncRunner` in a sync test or vice versa.** Match the runner to the test and the enabled feature.
- **Hardcoding a host port.** Use `get_host_port_ipv4`.
- **Assuming `localhost`.** Use `get_host()`; CI or a remote daemon may differ.
- **Forgetting the `blocking` feature for `SyncRunner`.** The trait is feature-gated.
- **Using compose in a sync test.** Compose support is async-only.
- **Disabling cleanup without a reason.** RAII is the default; `TESTCONTAINERS_COMMAND=keep` is for debugging.
- **Sharing a mutable container across parallel tests.** Isolate state or use separate containers.
- **Expecting Ryuk in Rust.** The crate has no reaper; cleanup is `Drop`-based. Use the `watchdog` feature for Ctrl+C/`kill` cleanup.
- **Using `--all-features`.** It enables mutually exclusive crypto providers and unrelated project features.

## Validation checklist

- [ ] A module is used where one exists.
- [ ] The runner matches the test (`AsyncRunner`/`SyncRunner`).
- [ ] Required features (`blocking`, `docker-compose`, module features) are enabled.
- [ ] Every exposed port has a wait strategy or module default.
- [ ] No `std::thread::sleep` is used for readiness.
- [ ] Host ports come from `get_host_port_ipv4`, and the host comes from `get_host()`.
- [ ] The container is dropped or kept intentionally; `watchdog` is enabled if the process may be killed.
- [ ] Features are explicit; `--all-features` is not used.
- [ ] `cargo test` passes with Docker available.

## Reference map

| Task | Read |
| --- | --- |
| Module crate, features, module defaults and overrides | [`references/modules.md`](references/modules.md) |
| Generic images, runners, wait strategies, ports, files, cleanup | [`references/containers-and-waiting.md`](references/containers-and-waiting.md) |
| Networking, host-port exposure, Docker Compose | [`references/networking-and-compose.md`](references/networking-and-compose.md) |
| CI, reuse, debugging, common failures | [`references/ci-and-troubleshooting.md`](references/ci-and-troubleshooting.md) |

## Official links

- Testcontainers for Rust: <https://rust.testcontainers.org/>
- `testcontainers` crate: <https://docs.rs/testcontainers/latest/testcontainers/>
- Community modules: <https://github.com/testcontainers/testcontainers-rs-modules-community>
- GitHub repository: <https://github.com/testcontainers/testcontainers-rs>
