---
name: testcontainers-node
description: >-
  Use this skill to write reliable Node.js integration tests with Testcontainers for Node: pre-configured modules for PostgreSQL, Redis, Kafka, MongoDB, and many other services; generic containers when no module exists; wait strategies; networks and aliases; Docker Compose environments; cleanup and reuse; and CI. Trigger it when the user mentions Testcontainers, testcontainers-node, Node.js or TypeScript integration tests with Docker, test databases or queues in Node, or container-based test infrastructure. Chinese cues — Node.js 集成测试, Testcontainers Node, 容器测试, 测试数据库, PostgreSQL 测试, Redis 测试, Kafka 测试, Docker 测试, 等待策略, 测试清理, Jest, Vitest. Skip non-Node Testcontainers usage and unit tests that do not need containers.
---

# Testcontainers for Node.js

Testcontainers for Node starts real services in throwaway Docker containers so integration tests exercise the same database, queue, or cache as production. The API is promise-based, and the main risks are the same as in every language: a container that is not ready, a port that is hardcoded, or a container that is never stopped.

## Prerequisites

- Docker or Podman installed and running.
- Node.js 22.22 or newer for the current `testcontainers` package (check the package's `engines` field for the version you install).
- A test runner such as Jest or Vitest.

## Core rules

1. **Use a pre-configured module when one exists.** `@testcontainers/postgresql`, `@testcontainers/redis`, and the other modules encode ports, credentials, readiness, and connection helpers.
2. **Start in `beforeAll`, stop in `afterAll`** (or use `await using` with TypeScript's explicit resource management). Never leave a started container unstopped.
3. **Use wait strategies, never `setTimeout`/sleep.** `Wait.forListeningPorts`, `forLogMessage`, `forHealthCheck`, `forHttp`, and `forSuccessfulCommand` are deterministic.
4. **Use `getHost()` and `getMappedPort()`.** The host port is random; hardcoding it breaks parallel runs and CI.
5. **Use module helpers for connection strings.** `getConnectionUri()` for PostgreSQL and `getConnectionUrl()` for Redis already include the mapped port and credentials.
6. **Isolate tests.** Give each test file its own container, or share one read-only container deliberately. Do not share mutable state across parallel tests.
7. **Pin image tags.** `postgres:16-alpine` is reproducible; `postgres:latest` is not.

## Workflow

1. **Find a module** at <https://testcontainers.com/modules/?language=node> or in the `@testcontainers/*` packages. If one exists, use it.
2. **Install** `testcontainers` and the module package as dev dependencies.
3. **Start** the container in `beforeAll` or a fixture.
4. **Wait** for readiness with the module default or an explicit `withWaitStrategy`.
5. **Connect** through `getConnectionUri`/`getConnectionUrl` or `getHost` + `getMappedPort`.
6. **Stop** the container in `afterAll`/fixture teardown, or use `await using`.
7. **Run** the suite in CI with Docker available.

## Module-first examples

### PostgreSQL

```ts
import { PostgreSqlContainer, StartedPostgreSqlContainer } from "@testcontainers/postgresql";

describe("user repository", () => {
  let container: StartedPostgreSqlContainer;

  beforeAll(async () => {
    container = await new PostgreSqlContainer("postgres:16-alpine")
      .withDatabase("app_test")
      .withUsername("app")
      .withPassword("secret")
      .start();
  });

  afterAll(async () => {
    await container.stop();
  });

  it("persists a user", async () => {
    const uri = container.getConnectionUri();
    // connect with pg, run the query...
  });
});
```

The class is `PostgreSqlContainer`; its started type is `StartedPostgreSqlContainer`. `withDatabase`/`withUsername`/`withPassword` are builder methods; `getConnectionUri()`, `getPort()`, and `snapshot()`/`restoreSnapshot()` are on the started container.

### Redis

```ts
import { createClient, type RedisClientType } from "redis";
import { RedisContainer, StartedRedisContainer } from "@testcontainers/redis";

let container: StartedRedisContainer;
let client: RedisClientType;

beforeAll(async () => {
  container = await new RedisContainer("redis:8").start();
  client = createClient({ url: container.getConnectionUrl() });
  await client.connect();
});

afterAll(async () => {
  await client.disconnect();
  await container.stop();
});
```

`RedisContainer` exposes builder methods `withPassword()`, `withPersistence()`, and `withInitialData()`. The started container exposes `getConnectionUrl()`, `getPort()`, `getPassword()`, and `executeCliCmd()`. Do not call started-container getters before `start()`.

## Generic containers

When no module exists:

```ts
import { GenericContainer, StartedTestContainer, Wait } from "testcontainers";

const container: StartedTestContainer = await new GenericContainer("nginx:1.27-alpine")
  .withExposedPorts(80)
  .withEnvironment({ APP_ENV: "test" })
  .withWaitStrategy(Wait.forHttp("/", 80))
  .start();

const url = `http://${container.getHost()}:${container.getMappedPort(80)}`;
// ...
await container.stop();
```

Useful methods: `withExposedPorts`, `withEnvironment`, `withCommand`, `withEntrypoint`, `withWorkingDir`, `withCopyFilesToContainer`, `withCopyContentToContainer`, `withNetwork`, `withNetworkAliases`, `withHealthCheck`, `withStartupTimeout`, `withLogConsumer`, `withReuse`, `withAutoRemove`, `withAutoCleanup`.

### Build from a Dockerfile

```ts
import { GenericContainer, PullPolicy, Wait } from "testcontainers";

const image = await GenericContainer.fromDockerfile("./")
  .withBuildkit()
  .withBuildArgs({ APP_ENV: "test" })
  .withPullPolicy(PullPolicy.alwaysPull())
  .build("myapp:test", { deleteOnExit: false });

const container = await image
  .withExposedPorts(8080)
  .withWaitStrategy(Wait.forHttp("/health", 8080))
  .start();
```

- `fromDockerfile(context, dockerfile?)` builds from a context directory; `build(name?, { deleteOnExit })` produces a `GenericContainer`.
- `withBuildkit`, `withBuildArgs`, `withTarget`, `withCache(false)`, `withPlatform`, and `withPullPolicy` control the build.
- `PullPolicy.neverPull()` is rejected for Dockerfile builds because the build API cannot forbid base-image pulls.
- Built images are deleted on exit by default; pass a name and `deleteOnExit: false` to keep one.

## Wait strategies

```ts
Wait.forListeningPorts();
Wait.forLogMessage("Ready to accept connections");
Wait.forLogMessage(/Listening on port \d+/, 2);
Wait.forHealthCheck();
Wait.forHttp("/health", 8080).forStatusCode(200);
Wait.forSuccessfulCommand("stat /tmp/app.lock");
Wait.forAll([Wait.forListeningPorts(), Wait.forLogMessage("ready")]);
```

- The default strategy uses the image's health check if present; otherwise it waits up to 60 seconds for mapped ports.
- `withStartupTimeout(ms)` overrides the per-strategy timeout.
- `Wait.forAll` respects each inner strategy's timeout; `withDeadline` sets an overall deadline.
- Never use `setTimeout` to wait for a service. It is either flaky or unnecessarily slow.

## Networking

```ts
import { GenericContainer, Network, Wait } from "testcontainers";

const network = await new Network().start();

const db = await new GenericContainer("postgres:16-alpine")
  .withNetwork(network)
  .withNetworkAliases("database")
  .withExposedPorts(5432)
  .start();

const app = await new GenericContainer("myapp:latest")
  .withNetwork(network)
  .withNetworkAliases("app")
  .withExposedPorts(8080)
  .withEnvironment({ DB_HOST: "database", DB_PORT: "5432" })
  .withWaitStrategy(Wait.forHttp("/health", 8080))
  .start();

// Host side:
const host = app.getHost();
const port = app.getMappedPort(8080);

await app.stop();
await db.stop();
await network.stop();
```

- Containers on the same network use aliases and internal ports.
- `host.testcontainers.internal` reaches the test host from inside a container when host ports are exposed.
- Use `container.getIpAddress(network.getName())` when an IP is required.

## Docker Compose

```ts
import { DockerComposeEnvironment, Wait } from "testcontainers";

const environment = await new DockerComposeEnvironment(".", "docker-compose.yml")
  .withWaitStrategy("postgres-1", Wait.forHealthCheck())
  .withWaitStrategy("redis-1", Wait.forLogMessage("Ready to accept connections"))
  .up(["postgres", "redis"]);

const redis = environment.getContainer("redis-1");
// ...
await environment.down();
```

- `withWaitStrategy` takes **container names** (`<service>-<index>`), not service names.
- `up(["service"])` starts only the named services.
- `down()` removes the stack; `stop()` is for shared networks.
- Use compose when the stack already exists; use a module for a single dependency.

## Cleanup and reuse

- `afterAll(async () => container.stop())` is the explicit path.
- TypeScript 5.2+ supports `await using container = await new RedisContainer("redis:8").start();`, which stops the container at scope exit.
- `withReuse()` reuses a running container with the same configuration; it is useful for local iteration, not for isolation-sensitive tests.
- `withAutoRemove(false)` keeps a stopped container for debugging; remember to remove it yourself.
- Ryuk is the crash-safety net; do not disable it without an external cleanup mechanism.

## CI

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
  with:
    node-version: "24"
- run: npm ci
- run: npx jest --runInBand
```

- GitHub-hosted Ubuntu runners have Docker.
- Use `--runInBand` (Jest) or a limited worker pool if many containers overload the runner.
- Increase test and hook timeouts for image pulls and startup.
- Do not cache running containers between jobs.
- For a stack shared by many test files, start it once in Jest `globalSetup`/`globalTeardown` or Vitest `globalSetup`, and pass serializable connection values to tests (Vitest `project.provide`/`inject`, environment variables, or a temp file).

## Anti-patterns

- **`setTimeout` before connecting.** Use a wait strategy.
- **Hardcoded host ports.** Use `getMappedPort` or a module connection URL.
- **Starting in `beforeEach` without stopping.** Containers accumulate.
- **Using `latest` tags.** Pin versions for reproducibility.
- **Sharing a mutable container across parallel tests.** Partition state or use one container per test.
- **Using a generic container when a module exists.** You reimplement credentials and readiness.
- **Calling started-container getters before `start()`.** `getConnectionUri()`, `getConnectionUrl()`, and `getPort()` exist on the started type.
- **Forgetting `await`.** Every container method is asynchronous; an un-awaited `stop()` leaks.
- **Ignoring container logs on failure.** Attach a log consumer or read logs before stopping.

## Validation checklist

- [ ] A module is used where one exists.
- [ ] Builder methods are called before `start()`; started-container getters are called after.
- [ ] Every container is stopped in teardown or by `await using`.
- [ ] Ports are obtained with `getMappedPort` or a module helper.
- [ ] No `setTimeout`/sleep is used for readiness.
- [ ] Image tags are pinned.
- [ ] Built images are deleted or kept intentionally.
- [ ] Tests do not share mutable state across parallel files.
- [ ] CI has Docker and a realistic timeout.
- [ ] Container logs are available on failure.

## Reference map

| Task | Read |
| --- | --- |
| Module catalog, install, module options and helpers | [`references/modules.md`](references/modules.md) |
| Generic containers, ports, files, wait strategies, logs, cleanup | [`references/containers-and-waiting.md`](references/containers-and-waiting.md) |
| Networks, aliases, host access, Docker Compose | [`references/networking-and-compose.md`](references/networking-and-compose.md) |
| CI, reuse, Ryuk, debugging, common failures | [`references/ci-and-troubleshooting.md`](references/ci-and-troubleshooting.md) |

## Official links

- Testcontainers for Node: <https://node.testcontainers.org/>
- Module catalog: <https://testcontainers.com/modules/?language=node>
- GitHub repository: <https://github.com/testcontainers/testcontainers-node>
