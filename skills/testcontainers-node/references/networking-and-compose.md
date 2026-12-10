# Networking and Docker Compose

Containers need to reach the test process and, often, each other. Use a user-defined network for container-to-container traffic, and compose when the stack already exists as a compose file.

## Contents

- [Creating a network](#creating-a-network)
- [Network aliases](#network-aliases)
- [Host ports from a container](#host-ports-from-a-container)
- [Docker Compose](#docker-compose)
- [Checklist](#checklist)

## Creating a network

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

// Host-side access
const url = `http://${app.getHost()}:${app.getMappedPort(8080)}`;

await app.stop();
await db.stop();
await network.stop();
```

- The network name is available through `network.getName()`.
- `container.getIpAddress(network.getName())` returns the container's IP on that network when needed.
- Do not use a container name for communication; use an alias.

## Network aliases

```ts
const container = await new GenericContainer("alpine:3.20")
  .withCommand(["sleep", "infinity"])
  .withNetwork(network)
  .withNetworkAliases("foo")
  .start();
```

Another container on the same network can resolve `foo`. Use the internal port (`5432`, `6379`), not the mapped host port.

## Host ports from a container

When a container must reach a server running on the test host:

```ts
import { GenericContainer, TestContainers } from "testcontainers";
import { createServer } from "http";

const server = createServer((req, res) => {
  res.writeHead(200);
  res.end("hello");
});
server.listen(8000);

await TestContainers.exposeHostPorts(8000);

const container = await new GenericContainer("alpine:3.20")
  .withCommand(["sleep", "infinity"])
  .start();

const result = await container.exec(["curl", "http://host.testcontainers.internal:8000"]);
// result.output === "hello"
```

Testcontainers starts an SSHd sidecar and creates a reverse tunnel. The host service must be listening before the container starts.

## Docker Compose

```ts
import { DockerComposeEnvironment, Wait } from "testcontainers";

const environment = await new DockerComposeEnvironment(".", "docker-compose.yml")
  .withWaitStrategy("postgres-1", Wait.forHealthCheck())
  .withWaitStrategy("redis-1", Wait.forLogMessage("Ready to accept connections"))
  .up(["postgres", "redis"]);

const redis = environment.getContainer("redis-1");
const url = `redis://${redis.getHost()}:${redis.getMappedPort(6379)}`;

await environment.down();
```

Options:

- `withWaitStrategy(containerName, strategy)` — **container names**, typically `<service>-<index>`.
- `withDefaultWaitStrategy(strategy)` — override the default for every service.
- `withBuild()`, `withPullPolicy(PullPolicy.alwaysPull())`, `withEnvironmentFile(".env")`, `withProfiles(...)`, `withProjectName(...)`.
- `withNoRecreate()`, `withAutoCleanup(false)`.
- `up(["service"])` starts only selected services.
- `down()` removes containers, networks, and volumes; `stop()` stops without removing the shared network.
- `getContainer("service-1")` returns a started container for further assertions.

Compose is a good fit when the repository already has a compose file. For one dependency, a module is simpler and faster.

## Checklist

- [ ] Multi-container tests use a network and aliases.
- [ ] Container-to-container addresses use aliases and internal ports.
- [ ] Host access uses `host.testcontainers.internal`, not `localhost`.
- [ ] Networks and compose environments are stopped/down in teardown.
- [ ] Compose wait strategies use container names, not service names.
- [ ] No fixed host ports.
