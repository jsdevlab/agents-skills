# Networking, compose, and shared setup

Containers need to talk to the test process and, often, to each other. Use a user-defined network for container-to-container traffic and compose when the stack already exists as a compose file.

## Contents

- [Creating a network](#creating-a-network)
- [Network aliases](#network-aliases)
- [Host access from a container](#host-access-from-a-container)
- [Docker Compose](#docker-compose)
- [Shared TestMain setup](#shared-testmain-setup)
- [Parallel tests and reuse](#parallel-tests-and-reuse)
- [Checklist](#checklist)

## Creating a network

```go
import "github.com/testcontainers/testcontainers-go/network"

nw, err := network.New(ctx)
testcontainers.CleanupNetwork(t, nw)
require.NoError(t, err)

db, err := postgres.Run(ctx, "postgres:16-alpine",
    postgres.BasicWaitStrategies(),
    network.WithNetwork([]string{"database"}, nw),
)
testcontainers.CleanupContainer(t, db)
require.NoError(t, err)
```

The network name is generated; use `nw.Name` if you need it. Options include `WithAttachable`, `WithInternal`, `WithEnableIPv6`, `WithLabels`, and `WithDriver`.

## Network aliases

```go
app, err := testcontainers.Run(ctx, "myapp:latest",
    testcontainers.WithExposedPorts("8080/tcp"),
    testcontainers.WithEnv(map[string]string{
        "DB_HOST": "database",
        "DB_PORT": "5432",
    }),
    testcontainers.WithWaitStrategy(wait.ForHTTP("/health").WithPort("8080/tcp")),
    network.WithNetwork([]string{"app"}, nw),
)
testcontainers.CleanupContainer(t, app)
require.NoError(t, err)
```

- The alias resolves inside the network. Use the container's internal port (`5432`), not the random host port.
- A container can join multiple networks; pass multiple `network.WithNetwork` options.
- Do not use `localhost` for another container. It points to the container itself.

## Host access from a container

When a container must call a service running on the test host, expose the host port and use `host.testcontainers.internal`:

```go
ctr, err := testcontainers.Run(ctx, "alpine:3.20",
    testcontainers.WithHostPortAccess(8080),
    testcontainers.WithCmd("sleep", "infinity"),
)
// Inside the container: http://host.testcontainers.internal:8080
```

The host service must already be listening before the container starts. Testcontainers uses an SSHD sidecar to forward the port; each container request gets its own sidecar.

## Docker Compose

```go
import "github.com/testcontainers/testcontainers-go/modules/compose"

stack, err := compose.NewDockerCompose("./docker-compose.yml")
require.NoError(t, err)

t.Cleanup(func() {
    require.NoError(t, stack.Down(ctx, compose.RemoveOrphans(true)))
})

err = stack.Up(ctx, compose.Wait(true))
require.NoError(t, err)

web, err := stack.ServiceContainer(ctx, "web")
require.NoError(t, err)

endpoint, err := web.Endpoint(ctx, "http")
require.NoError(t, err)
```

- `compose.Wait(true)` waits for health checks/readiness; define health checks in the compose file.
- Use compose when the stack already exists or when you need several services with their own configuration.
- For a single dependency, a module is usually simpler and faster.
- `Down` removes containers, networks, and (by default) volumes; check the options if you need to keep them.

## Shared TestMain setup

Use `TestMain` when every test in a package needs the same expensive container:

```go
func TestMain(m *testing.M) {
    ctx := context.Background()

    ctr, err := postgres.Run(ctx, "postgres:16-alpine",
        postgres.BasicWaitStrategies(),
    )
    if err != nil {
        log.Fatal(err)
    }

    code := m.Run()
    if err := testcontainers.TerminateContainer(ctr); err != nil {
        log.Printf("terminate: %v", err)
    }
    os.Exit(code)
}
```

- `TestMain` bypasses `t.Cleanup`; terminate explicitly.
- Shared state must be safe for parallel tests. If tests mutate the database, use transactions, schemas, or snapshots per test.
- Per-test containers are simpler and more isolated; use them unless startup time is a real problem.

## Parallel tests and reuse

- `t.Parallel()` is safe with per-test containers because each gets its own random host ports.
- Do not share a mutable container across parallel tests without partitioning the state.
- `testcontainers.WithReuseByName("name")` reuses a named container across runs; use it for local iteration, not for isolation-sensitive CI.
- Reuse requires the container to already exist with that name; otherwise a new one is created.

## Checklist

- [ ] Multi-container tests use a user-defined network and aliases.
- [ ] Container-to-container addresses use aliases and internal ports.
- [ ] Host access uses `host.testcontainers.internal`, not `localhost`.
- [ ] Networks are registered with `CleanupNetwork`.
- [ ] Compose stacks are torn down with `Down`.
- [ ] `TestMain` terminates its container explicitly.
- [ ] Parallel tests do not share mutable state.
