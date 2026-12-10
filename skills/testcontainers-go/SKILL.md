---
name: testcontainers-go
description: >-
  Use this skill to write reliable Go integration tests with Testcontainers for Go: pre-configured modules for PostgreSQL, MySQL, Redis, Kafka, MongoDB, and 60+ other services; generic containers when no module exists; wait strategies; networks and aliases; cleanup with CleanupContainer and Ryuk; TestMain shared setup; build tags; and CI. Trigger it when the user mentions Testcontainers, testcontainers-go, Go integration tests with Docker, test databases or queues in Go, or container-based test infrastructure in Go. Chinese cues — Go 集成测试, Testcontainers Go, 容器测试, 测试数据库, PostgreSQL 测试, Redis 测试, Kafka 测试, Docker 测试, 等待策略, 测试清理. Skip non-Go Testcontainers usage and unit tests that do not need containers.
---

# Testcontainers for Go

Testcontainers for Go gives each test a real dependency — a database, queue, cache, or service — in a disposable Docker container. The value is fidelity, but the failure mode is flakiness: a container that is not ready, a port that is hardcoded, or a resource that is never cleaned up. This skill is about avoiding those failures in Go.

## Prerequisites

- Docker or Podman installed and running, with the socket reachable from the test process.
- A Go toolchain that satisfies the module's `go` directive. The current `testcontainers-go` main branch declares Go 1.26; check the `go.mod` of the version you use.
- `github.com/testcontainers/testcontainers-go` and the module package for the service you need.

## Version requirements

- `testcontainers.Run`, `WithDockerfile`, and `WithReuseByName` require **v0.37.0+**.
- `WithHostPortAccess` requires **v0.31.0+**.
- Module packages track the core version; keep the core and module versions aligned.

## Core rules

1. **Use a pre-configured module when one exists.** It supplies ports, credentials, and connection helpers. Readiness defaults vary: many modules wait automatically, but the Postgres module supplies **no default wait strategy** — add `postgres.BasicWaitStrategies()`. Use a generic container only when no module fits.
2. **Register cleanup before checking the error.** `testcontainers.CleanupContainer(t, ctr)` handles a nil container, so it is safe to call immediately after `Run` and before `require.NoError`.
3. **Never use `time.Sleep` for readiness.** Use a wait strategy: port, log, HTTP, SQL, health, file, exec, or a combination.
4. **Never hardcode host ports.** Expose the container port and use `Endpoint`/`MappedPort` to get the random host port.
5. **Pass a context and respect it.** Use `context.Background()` in tests, or `t.Context()` where your Go version supports it; do not create containers with a cancelled context.
6. **Keep tests independent.** Each test gets its own container unless a shared `TestMain` setup is explicitly justified.
7. **Separate integration tests from unit tests.** Use a build tag such as `//go:build integration` so `go test ./...` stays fast.

## Workflow

1. **Find the module** at <https://testcontainers.com/modules/?language=go> or in the `modules/` directory. If it exists, use it.
2. **Start the container** with `module.Run(ctx, image, options...)` or `testcontainers.Run(...)` for a generic image.
3. **Register cleanup** with `testcontainers.CleanupContainer(t, ctr)` and `testcontainers.CleanupNetwork(t, nw)` immediately.
4. **Wait for readiness** with the module's defaults or an explicit `testcontainers.WithWaitStrategy(...)`.
5. **Connect** using the module's `ConnectionString`/`Endpoint` helpers or `Host` + `MappedPort`.
6. **Run the test** and close client connections with `defer`.
7. **Verify** with `go test`, `go vet`, and the race detector where appropriate.

## Module-first examples

### PostgreSQL

```go
package repo_test

import (
    "context"
    "database/sql"
    "testing"

    _ "github.com/lib/pq"
    "github.com/stretchr/testify/require"
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/modules/postgres"
)

func TestUserRepository(t *testing.T) {
    ctx := context.Background()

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
    require.NoError(t, err)

    db, err := sql.Open("postgres", connStr)
    require.NoError(t, err)
    defer db.Close()
}
```

`postgres.BasicWaitStrategies()` waits for the readiness log twice and then for the mapped port, which is more reliable than a single log line on macOS and Windows.

### Redis

```go
redisC, err := redis.Run(ctx, "redis:7-alpine")
testcontainers.CleanupContainer(t, redisC)
require.NoError(t, err)

connStr, err := redisC.ConnectionString(ctx)
require.NoError(t, err)
// redis://<host>:<mapped-port> (rediss:// when TLS is enabled)
```

### Kafka

```go
kafkaC, err := kafka.Run(ctx, "confluentinc/confluent-local:7.5.0")
testcontainers.CleanupContainer(t, kafkaC)
require.NoError(t, err)

brokers, err := kafkaC.Brokers(ctx)
require.NoError(t, err)
```

Module-specific helpers matter: `ConnectionString`, `Endpoint`, `Brokers`, `Snapshot`/`Restore`, and TLS helpers save code and encode the service's readiness rules.

## Generic containers

When no module exists, use `testcontainers.Run`:

```go
ctr, err := testcontainers.Run(ctx, "nginx:1.27-alpine",
    testcontainers.WithExposedPorts("80/tcp"),
    testcontainers.WithEnv(map[string]string{"APP_ENV": "test"}),
    testcontainers.WithWaitStrategy(
        wait.ForListeningPort("80/tcp").WithStartupTimeout(30*time.Second),
    ),
)
testcontainers.CleanupContainer(t, ctr)
require.NoError(t, err)

endpoint, err := ctr.Endpoint(ctx, "http")
require.NoError(t, err)
```

`testcontainers.GenericContainer` still exists but is the legacy path; prefer `Run` for new code.

### Build from a Dockerfile

```go
ctr, err := testcontainers.Run(ctx, "",
    testcontainers.WithDockerfile(testcontainers.FromDockerfile{
        Context:    "./testdata",
        Dockerfile: "Dockerfile",
        Repo:       "myapp",
        Tag:        "test",
    }),
)
testcontainers.CleanupContainer(t, ctr)
require.NoError(t, err)
```

- `Context` is the build-context directory; `Dockerfile` defaults to `Dockerfile`.
- `Repo`/`Tag` name the built image; without them Testcontainers uses a random tag.
- Built images are removed after use unless `KeepImage: true` is set.
- `BuildOptionsModifier` and `ContextArchive` cover advanced build options and dynamic contexts.

## Wait strategies

```go
wait.ForListeningPort("5432/tcp")
wait.ForLog("Ready to accept connections").WithOccurrence(1)
wait.ForHTTP("/health").WithPort("8080/tcp")
wait.ForSQL("5432/tcp", "postgres", func(host string, port network.Port) string {
    return fmt.Sprintf("postgres://user:pass@%s:%s/db?sslmode=disable", host, port.Port())
})
wait.ForHealthCheck()
wait.ForAll(wait.ForListeningPort("8080/tcp"), wait.ForLog("started"))
```

- `wait.ForSQL`'s URL callback receives `network.Port` from `github.com/moby/moby/api/types/network`; call `port.Port()` for the numeric string.
- Set `WithStartupTimeout` for slow CI; the default is 60 seconds.
- Use `WithPollInterval` to change the 100 ms poll interval.
- Use `wait.ForAll`/`ForAny` only when each condition is meaningful; avoid stacking waits that duplicate the module's defaults.
- A module that already defines readiness does not need an extra wait strategy unless you are adding a stricter condition.

## Cleanup and resource management

```go
ctr, err := testcontainers.Run(ctx, "redis:7-alpine")
testcontainers.CleanupContainer(t, ctr) // safe before the error check
require.NoError(t, err)
```

- `CleanupContainer` and `CleanupNetwork` register `t.Cleanup` and tolerate nil.
- `TerminateContainer` is the explicit alternative outside tests; see `Terminate` options for stop timeout and volume removal.
- Ryuk runs as a sidecar and removes labelled resources even if the test process crashes. Do not disable it unless the CI environment has its own cleanup.
- Close database handles, Redis clients, and other connections with `defer`.

## Networking

```go
nw, err := network.New(ctx)
testcontainers.CleanupNetwork(t, nw)
require.NoError(t, err)

db, err := postgres.Run(ctx, "postgres:16-alpine",
    postgres.BasicWaitStrategies(),
    network.WithNetwork([]string{"database"}, nw),
)
testcontainers.CleanupContainer(t, db)
require.NoError(t, err)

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

- Containers on the same network reach each other by alias and internal port; keep the host mapping for the test process.
- Use `testcontainers.HostInternal` (`host.testcontainers.internal`) when a container must call a service on the host.
- Do not hardcode `localhost` inside a container; it refers to the container itself.

## Shared setup and build tags

- Put integration tests behind a build tag:

```go
//go:build integration

package repo_test
```

- Run them with `go test -tags=integration ./...`.
- Use `TestMain` when every test in a package needs the same expensive container:

```go
func TestMain(m *testing.M) {
    ctx := context.Background()
    ctr, err := postgres.Run(ctx, "postgres:16-alpine", postgres.BasicWaitStrategies())
    if err != nil { log.Fatal(err) }
    code := m.Run()
    testcontainers.TerminateContainer(ctr)
    os.Exit(code)
}
```

- Use per-test containers when tests need different configuration or strong isolation.

## CI

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
  with:
    go-version: "1.26"
- run: go test -tags=integration -race -count=1 -timeout 10m ./...
```

GitHub-hosted Ubuntu runners have Docker. Increase the test timeout for image pulls and container startup, and use `-count=1` when debugging caching. Cache the Go module and build cache as usual.

## Anti-patterns

- **`time.Sleep` before connecting.** It is either too short (flaky) or too long (slow); use a wait strategy.
- **Checking `err` before registering cleanup.** A failed start can leak a partially created container.
- **Using a generic container when a module exists.** You reimplement credentials, ports, and readiness incorrectly.
- **Hardcoding a host port.** Parallel tests and CI collide; use the mapped port.
- **Assuming `PostStarts` means ready.** Readiness is defined by wait strategies.
- **Sharing one container without cleanup.** `TestMain` requires explicit `TerminateContainer`.
- **Forgetting to close clients.** Containers stop, but connection pools and file descriptors leak.
- **Running integration tests in the default `go test ./...`.** Use build tags unless the suite is intentionally container-only.

## Validation checklist

- [ ] A module is used where one exists.
- [ ] Readiness is explicit where the module has no default (for example Postgres).
- [ ] `CleanupContainer` is called before the error check.
- [ ] Every exposed port has a wait strategy or module default.
- [ ] No `time.Sleep` is used for synchronization.
- [ ] No fixed host port is hardcoded.
- [ ] Built images are removed or kept intentionally.
- [ ] The context is passed through and not cancelled early.
- [ ] Client connections are closed with `defer`.
- [ ] Integration tests are tagged and CI uses a realistic timeout.
- [ ] `go vet` and `go test -race` pass for the changed packages.

## Reference map

| Task | Read |
| --- | --- |
| Choose a module, module options, and helper methods | [`references/modules.md`](references/modules.md) |
| Generic containers, ports, env, files, wait strategies, logs, exec | [`references/containers-and-waiting.md`](references/containers-and-waiting.md) |
| Networks, aliases, host access, compose, shared setup | [`references/networking-and-compose.md`](references/networking-and-compose.md) |
| CI, Ryuk, reuse, debugging, common failures | [`references/ci-and-troubleshooting.md`](references/ci-and-troubleshooting.md) |

## Official links

- Testcontainers for Go: <https://golang.testcontainers.org/>
- Module catalog: <https://testcontainers.com/modules/?language=go>
- GitHub repository: <https://github.com/testcontainers/testcontainers-go>
- pkg.go.dev: <https://pkg.go.dev/github.com/testcontainers/testcontainers-go>
