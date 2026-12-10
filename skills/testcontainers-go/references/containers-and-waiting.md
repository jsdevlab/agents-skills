# Generic containers and wait strategies

Use a generic container when no module fits. The responsibility shifts to you: expose the right ports, configure the service, and define a deterministic readiness check.

## Contents

- [Starting a generic container](#starting-a-generic-container)
- [Common options](#common-options)
- [Ports and endpoints](#ports-and-endpoints)
- [Files and commands](#files-and-commands)
- [Build an image from a Dockerfile](#build-an-image-from-a-dockerfile)
- [Wait strategies](#wait-strategies)
- [Exec and logs](#exec-and-logs)
- [Cleanup](#cleanup)
- [Checklist](#checklist)

## Starting a generic container

```go
import (
    "github.com/testcontainers/testcontainers-go"
    "github.com/testcontainers/testcontainers-go/wait"
)

ctr, err := testcontainers.Run(ctx, "nginx:1.27-alpine",
    testcontainers.WithExposedPorts("80/tcp"),
    testcontainers.WithWaitStrategy(
        wait.ForListeningPort("80/tcp").WithStartupTimeout(30*time.Second),
    ),
)
testcontainers.CleanupContainer(t, ctr)
if err != nil {
    return err
}
```

`testcontainers.Run` is the current API. `GenericContainer` is the legacy path and may be deprecated.

## Common options

```go
testcontainers.WithExposedPorts("80/tcp", "443/tcp")
testcontainers.WithEnv(map[string]string{"APP_ENV": "test"})
testcontainers.WithCmd("--config", "/app/test.yml")
testcontainers.WithEntrypoint("/bin/sh")
testcontainers.WithWorkingDir("/app")
testcontainers.WithLabels(map[string]string{"suite": "integration"})
testcontainers.WithFiles(testcontainers.ContainerFile{
    Reader:            strings.NewReader("key=value"),
    ContainerFilePath: "/app/test.env",
    FileMode:          0o644,
})
testcontainers.WithWaitStrategy(wait.ForListeningPort("80/tcp"))
```

- `WithExposedPorts` takes `port/protocol`, for example `"80/tcp"` or `"53/udp"`.
- `WithEnv` merges with existing variables; setting the same key twice replaces it.
- `WithFiles` copies content before start; use `CopyFileToContainer` after start for generated files.
- `WithHostConfigModifier` is the escape hatch for Docker `HostConfig` fields the high-level options do not cover.

## Ports and endpoints

```go
endpoint, err := ctr.Endpoint(ctx, "http") // http://localhost:49153
host, err := ctr.Host(ctx)                 // localhost or the CI host
port, err := ctr.MappedPort(ctx, "80/tcp") // network.Port; port.Port() is "49153"
```

- The exposed port is the container port. The host port is random.
- Use `Endpoint` when the scheme is known; otherwise combine `Host` and `MappedPort`.
- In CI, the Docker host may not be `localhost`; always use the helper.
- `TESTCONTAINERS_HOST_OVERRIDE` changes the host reported to tests.

## Files and commands

```go
ctr, err := testcontainers.Run(ctx, "myapp:latest",
    testcontainers.WithFiles(
        testcontainers.ContainerFile{
            Reader:            strings.NewReader("server { listen 80; }"),
            ContainerFilePath: "/etc/nginx/conf.d/default.conf",
            FileMode:          0o644,
        },
    ),
    testcontainers.WithCmd("nginx", "-g", "daemon off;"),
)
```

For a container that exits after doing work, use `testcontainers.WithWaitStrategy(wait.ForExit())` and check the exit code.

## Build an image from a Dockerfile

```go
ctr, err := testcontainers.Run(ctx, "",
    testcontainers.WithDockerfile(testcontainers.FromDockerfile{
        Context:    "./testdata",
        Dockerfile: "Dockerfile",
        Repo:       "myapp",
        Tag:        "test",
        KeepImage:  false,
    }),
)
testcontainers.CleanupContainer(t, ctr)
if err != nil {
    return err
}
```

- `Context` is the build-context directory, `Dockerfile` defaults to `Dockerfile`.
- `Repo`/`Tag` name the image; otherwise a random tag is used.
- Built images are deleted after use unless `KeepImage: true`.
- `WithDockerfile` requires **v0.37.0+**. The legacy `ContainerRequest{FromDockerfile: ...}` form also works.

## Wait strategies

The `wait` package provides:

| Strategy | Use for |
| --- | --- |
| `wait.ForListeningPort("5432/tcp")` | A TCP service is accepting connections |
| `wait.ForLog("ready").WithOccurrence(2)` | A log line that signals readiness |
| `wait.ForHTTP("/health").WithPort("8080/tcp")` | An HTTP health endpoint |
| `wait.ForSQL(...)` | A database accepts a SQL ping |
| `wait.ForHealthCheck()` | The image's Docker health check passes |
| `wait.ForFile("/tmp/ready")` | A readiness file appears |
| `wait.ForExec([]string{"pg_isready"})` | A command succeeds |
| `wait.ForAll(...)` | Every condition must pass |
| `wait.ForAny(...)` | One condition is enough |

Every strategy supports `WithStartupTimeout`; port checks also support `WithPollInterval`. The default timeout is 60 seconds and the default poll interval is 100 ms.

```go
testcontainers.WithWaitStrategy(
    wait.ForLog("database system is ready to accept connections").
        WithOccurrence(2).
        WithStartupTimeout(60*time.Second),
    wait.ForListeningPort("5432/tcp"),
)
```

Do not use `time.Sleep`. A sleep that is long enough for a slow CI machine is too slow for every other run, and a sleep that is short enough is flaky.

## Exec and logs

```go
exitCode, reader, err := ctr.Exec(ctx, []string{"sh", "-c", "echo ready"}, exec.Multiplexed())
output, err := io.ReadAll(reader)

logs, err := ctr.Logs(ctx)
defer logs.Close()
```

Use `exec.Multiplexed()` to strip Docker's stream headers from the output. Attach `testcontainers.WithLogConsumers(&testcontainers.StdoutLogConsumer{})` when a startup failure needs diagnosis.

## Cleanup

```go
ctr, err := testcontainers.Run(ctx, "redis:7-alpine")
testcontainers.CleanupContainer(t, ctr) // handles nil; call before checking err
require.NoError(t, err)
```

- `CleanupContainer` registers `t.Cleanup`.
- `TerminateContainer` is the explicit/deferred alternative; it accepts stop timeout and volume-removal options.
- Ryuk is the safety net for crashes and timeouts; see [`ci-and-troubleshooting.md`](ci-and-troubleshooting.md).

## Checklist

- [ ] Every exposed port has a wait strategy or a module default.
- [ ] No `time.Sleep` is used for readiness.
- [ ] Host ports are discovered at runtime.
- [ ] Environment, command, working directory, and files match the service's expectations.
- [ ] Cleanup is registered before the error check.
- [ ] Logs and exec output are readable when a test fails.
