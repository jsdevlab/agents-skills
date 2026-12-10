# Testcontainers for Rust modules

The core `testcontainers` crate runs any image; `testcontainers-modules` adds ready-to-use images for common services with sensible defaults. Prefer a module when one exists.

## Contents

- [Adding the crates](#adding-the-crates)
- [PostgreSQL](#postgresql)
- [Redis](#redis)
- [Overriding module defaults](#overriding-module-defaults)
- [Module categories](#module-categories)
- [When to use GenericImage](#when-to-use-genericimage)

## Adding the crates

```bash
cargo add testcontainers --dev
cargo add testcontainers-modules --dev --features postgres,redis
```

- `testcontainers` is the core crate.
- `testcontainers-modules` re-exports `testcontainers` at an aligned version (`testcontainers_modules::testcontainers`).
- Enable only the module features you use; each feature pulls in the module's defaults.
- For synchronous tests, enable `blocking` on `testcontainers` (or on the modules crate if you use its re-export).

## PostgreSQL

Sync:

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

Async:

```rust
use testcontainers_modules::{
    postgres,
    testcontainers::runners::AsyncRunner,
};

#[tokio::test]
async fn postgres_async() -> Result<(), Box<dyn std::error::Error>> {
    let container = postgres::Postgres::default().start().await?;
    let port = container.get_host_port_ipv4(5432)?;
    Ok(())
}
```

The default credentials are `postgres`/`postgres` and the default database is `postgres`; override them with `with_env_var` or the module's configuration methods.

## Redis

```rust
use testcontainers_modules::{redis, testcontainers::runners::SyncRunner};

#[test]
fn redis_works() {
    let container = redis::Redis::default().start().unwrap();
    let host = container.get_host().unwrap();
    let port = container.get_host_port_ipv4(6379).unwrap();
    let url = format!("redis://{host}:{port}");
    let _ = url;
}
```

## Overriding module defaults

`ImageExt` methods return a `ContainerRequest` with the module's defaults preserved:

```rust
use testcontainers_modules::{
    redis::Redis,
    testcontainers::{ContainerRequest, ImageExt},
};

fn redis_62() -> ContainerRequest<Redis> {
    Redis::default()
        .with_tag("6.2-alpine")
        .with_env_var("REDIS_PASSWORD", "secret")
}
```

Common overrides:

- `with_tag("version")`
- `with_env_var("KEY", "VALUE")`
- `with_cmd([...])`
- `with_startup_timeout(Duration::from_secs(60))`
- `with_network("name")`

## Module categories

Typical modules include PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Kafka, RabbitMQ, NATS, Elasticsearch, ClickHouse, MinIO, LocalStack, and others. Names and features are defined by the `testcontainers-modules` crate; check its documentation for the exact feature name and default credentials.

## When to use GenericImage

Use `GenericImage` when:

- no module exists for the service;
- you need an image variant the module does not support;
- you are testing your own application image.

You then own the exposed ports, environment, command, and wait strategy. See [`containers-and-waiting.md`](containers-and-waiting.md).
