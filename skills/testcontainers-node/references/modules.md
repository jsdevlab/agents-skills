# Testcontainers for Node modules

A module is a pre-configured container for a known service. It supplies defaults, credentials, readiness, and connection helpers so you do not hand-roll the same setup in every test file.

## Contents

- [Finding and installing](#finding-and-installing)
- [PostgreSQL](#postgresql)
- [Redis](#redis)
- [Other modules](#other-modules)
- [Module helpers](#module-helpers)
- [When to use a generic container](#when-to-use-a-generic-container)

## Finding and installing

Browse <https://testcontainers.com/modules/?language=node>. Install the module package as a dev dependency:

```bash
npm install @testcontainers/postgresql --save-dev
npm install @testcontainers/redis --save-dev
```

The module depends on `testcontainers`; you usually do not need to install the core package separately, but installing it explicitly is fine.

## PostgreSQL

```ts
import { PostgreSqlContainer, StartedPostgreSqlContainer } from "@testcontainers/postgresql";

const container: StartedPostgreSqlContainer = await new PostgreSqlContainer("postgres:16-alpine")
  .withDatabase("app_test")
  .withUsername("app")
  .withPassword("secret")
  .start();

const uri = container.getConnectionUri();
```

Builder methods on `PostgreSqlContainer`:

- `withDatabase`, `withUsername`, `withPassword`
- `withSSL(certFile, keyFile, caCertFile?)`, `withSSLCert(caCertFile, certFile, keyFile)`

Started-container methods on `StartedPostgreSqlContainer`:

- `getPort()`, `getDatabase()`, `getUsername()`, `getPassword()`
- `getConnectionUri()`
- `withSnapshotName`, `snapshot`, `restoreSnapshot` for test isolation

The class is `PostgreSqlContainer` (not `PostgresContainer`). Its started type is `StartedPostgreSqlContainer`.

## Redis

```ts
import { RedisContainer, StartedRedisContainer } from "@testcontainers/redis";

const container: StartedRedisContainer = await new RedisContainer("redis:8").start();
const url = container.getConnectionUrl();
```

Builder methods on `RedisContainer`:

- `withPassword(password)`
- `withPersistence(sourcePath)`
- `withInitialData(importScriptFile)`

Started-container methods on `StartedRedisContainer`:

- `getPort()`, `getPassword()`, `getConnectionUrl()`
- `executeCliCmd(cmd, flags?)`

## Other modules

The module catalog includes PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Valkey, Kafka, RabbitMQ, NATS, Elasticsearch, OpenSearch, ClickHouse, Cassandra, Qdrant, Weaviate, LocalStack, Azurite, MinIO, Vault, Selenium, Toxiproxy, and more. Install the matching `@testcontainers/<name>` package and use its exported container class.

Module package paths follow:

```text
@testcontainers/<module>
```

Check the module page for its class name, options, and connection helpers; they are not identical across modules.

## Module helpers

Prefer module helpers over manual connection construction:

- PostgreSQL: `getConnectionUri()`
- Redis: `getConnectionUrl()`
- Kafka: a broker/bootstrap helper from the module
- Databases: `getPort()` plus the module's credential getters when a URI is not provided

If you override a port, database, or credential with an option, use the getter or URI helper rather than assuming the default.

## When to use a generic container

Use `GenericContainer` when:

- no module exists for the service;
- the module does not support the image variant you need;
- you are testing your own application image.

When you do, you own the exposed ports, environment, health check, and wait strategy. See [`containers-and-waiting.md`](containers-and-waiting.md).
