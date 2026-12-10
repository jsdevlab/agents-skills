# Testcontainers for Go modules

A module is a pre-configured container for a known service. It supplies the image defaults, exposed ports, credentials, and connection helpers that are easy to get subtly wrong by hand. Readiness defaults vary: many modules wait automatically, but some — including `postgres` — supply no default wait strategy, so add `postgres.BasicWaitStrategies()`. Use one whenever it exists.

## Contents

- [Finding a module](#finding-a-module)
- [Installing a module](#installing-a-module)
- [Module categories](#module-categories)
- [Module pattern](#module-pattern)
- [PostgreSQL](#postgresql)
- [Redis](#redis)
- [Kafka](#kafka)
- [Module helpers](#module-helpers)
- [When to use a generic container](#when-to-use-a-generic-container)

## Finding a module

- Browse <https://testcontainers.com/modules/?language=go>.
- Browse the `modules/` directory in <https://github.com/testcontainers/testcontainers-go>.
- Read the module page at <https://golang.testcontainers.org/modules/>.
- Search the module's `examples_test.go` for a working pattern.

Module import path:

```text
github.com/testcontainers/testcontainers-go/modules/<name>
```

## Installing a module

```bash
go get github.com/testcontainers/testcontainers-go/modules/postgres
go get github.com/testcontainers/testcontainers-go/modules/redis
go get github.com/testcontainers/testcontainers-go/modules/kafka
```

The module pulls in the core `testcontainers-go` package at a compatible version.

## Module categories

| Category | Examples |
| --- | --- |
| Databases | `postgres`, `mysql`, `mariadb`, `mongodb`, `redis`, `valkey`, `clickhouse`, `cassandra`, `dynamodb` |
| Message queues | `kafka`, `rabbitmq`, `nats`, `pulsar`, `redpanda` |
| Search / vector | `elasticsearch`, `opensearch`, `meilisearch`, `qdrant`, `weaviate`, `chroma` |
| Cloud / infrastructure | `gcloud`, `azure`, `azurite`, `localstack`, `dind`, `k3s` |
| Tools / services | `consul`, `etcd`, `vault`, `minio`, `toxiproxy`, `mockserver` |
| Development | `compose`, `registry`, `k6`, `ollama` |

The exact list changes; check the catalog rather than relying on memory.

## Module pattern

```go
container, err := module.Run(ctx, "image:tag", options...)
testcontainers.CleanupContainer(t, container)
if err != nil {
    return err
}
```

`Run` starts the container by default and requires **testcontainers-go v0.37.0+**. `RunContainer` is the deprecated older entrypoint in some modules; prefer `Run`.

## PostgreSQL

```go
pg, err := postgres.Run(ctx, "postgres:16-alpine",
    postgres.WithDatabase("app_test"),
    postgres.WithUsername("app"),
    postgres.WithPassword("secret"),
    postgres.WithInitScripts("./testdata/schema.sql"),
    postgres.BasicWaitStrategies(),
)
testcontainers.CleanupContainer(t, pg)
require.NoError(t, err)

connStr, err := pg.ConnectionString(ctx, "sslmode=disable")
```

- `BasicWaitStrategies()` waits for the readiness log twice and then for the mapped port; use it unless you have a reason not to.
- `WithInitScripts` copies `*.sql`, `*.sql.gz`, and `*.sh` files into `/docker-entrypoint-initdb.d`.
- `WithConfigFile` copies a custom `postgresql.conf`; `WithSSLSettings` requires a matching SSL configuration.
- `Snapshot`/`Restore` give each test a clean database without recreating the container. Do not use `"postgres"` as the database name when using snapshots.
- `WithSQLDriver` tells snapshot logic which registered `database/sql` driver to use (for example `pgx`).

## Redis

```go
redisC, err := redis.Run(ctx, "redis:7-alpine")
testcontainers.CleanupContainer(t, redisC)
require.NoError(t, err)

connStr, err := redisC.ConnectionString(ctx)
```

Options include `WithSnapshotting`, `WithLogLevel`, `WithConfigFile`, and `WithTLS`. `ConnectionString` returns a `redis://` or `rediss://` URL. `Endpoint(ctx, "")` returns only `host:port`, not a URL, so do not pass it to a Redis URL parser.

## Kafka

```go
kafkaC, err := kafka.Run(ctx, "confluentinc/confluent-local:7.5.0")
testcontainers.CleanupContainer(t, kafkaC)
require.NoError(t, err)

brokers, err := kafkaC.Brokers(ctx)
```

Kafka containers take longer to start; use the module's readiness and a generous test timeout.

## Module helpers

Most modules expose:

- `ConnectionString(ctx, params...)` for databases and brokers;
- `Endpoint(ctx, scheme)` for HTTP/TCP services;
- `MappedPort(ctx, port)` when a helper is not available;
- service-specific helpers (`Brokers`, `Snapshot`, `Restore`, TLS configs).

Helpers encode the module's default port and credentials. If you override the port or credentials with options, read the helper's documentation rather than assuming the default.

## When to use a generic container

Use a generic container when:

- no module exists for the service;
- you need an image variant the module does not support;
- you are testing a custom application image built by your CI.

When you do, you own the exposed ports, environment, and wait strategy. See [`containers-and-waiting.md`](containers-and-waiting.md).
