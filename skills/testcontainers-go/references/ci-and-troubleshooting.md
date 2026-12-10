# CI, Ryuk, and troubleshooting

Container tests fail differently in CI than on a laptop: slower pulls, a different Docker host, fewer resources, and a process that may be killed before cleanup runs. Plan for those differences.

## Contents

- [CI baseline](#ci-baseline)
- [Docker availability](#docker-availability)
- [Ryuk and cleanup](#ryuk-and-cleanup)
- [Configuration variables](#configuration-variables)
- [Debugging a failing container](#debugging-a-failing-container)
- [Common failures](#common-failures)
- [Checklist](#checklist)

## CI baseline

```yaml
name: integration
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-go@d8cbb8045d7f43706b9177cceb36c1f91a6644d5 # v7.1.0
        with:
          go-version: "1.26"
      - run: go test -tags=integration -race -count=1 -timeout 10m ./...
```

- GitHub-hosted Ubuntu runners have Docker; macOS and Windows runners need Docker Desktop or a remote daemon.
- Increase `-timeout` for image pulls and container startup.
- Use `-count=1` when debugging to bypass the test cache.
- Cache Go modules and the build cache, but do not cache container state.
- Run integration tests in a separate job from fast unit tests so a Docker failure does not block the unit suite.

## Docker availability

```go
func TestDockerAvailable(t *testing.T) {
    testcontainers.SkipIfProviderIsNotHealthy(t)
}
```

- This skips instead of failing when Docker is unavailable.
- Do not silently skip in CI; a skipped integration job should be visible.
- On Linux, the socket is usually `/var/run/docker.sock`; on Docker Desktop it is exposed through a named pipe or socket. `DOCKER_HOST` overrides it.
- Rootless Docker and Podman work when the socket and permissions are configured; some features (host networking, fixed ports) differ.

## Ryuk and cleanup

Ryuk is a sidecar container that removes labelled containers, networks, and volumes when the test session ends, even if the process crashes.

- Do not disable Ryuk unless the CI environment has its own cleanup.
- If Ryuk cannot start (permissions, network policy), containers leak; check `docker ps -a`.
- `CleanupContainer`/`CleanupNetwork` are still the primary cleanup path; Ryuk is the safety net.
- `TESTCONTAINERS_RYUK_DISABLED=true` disables it; use only in ephemeral CI runners with external cleanup.

## Configuration variables

| Variable | Effect |
| --- | --- |
| `DOCKER_HOST` | Docker daemon socket/URL |
| `DOCKER_AUTH_CONFIG` | JSON registry credentials for private images |
| `TESTCONTAINERS_HOST_OVERRIDE` | Host used to reach mapped ports |
| `TESTCONTAINERS_RYUK_DISABLED` | Disable the reaper |
| `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX` | Prefix image names for a mirror |
| `RYUK_VERBOSE` | Verbose Ryuk logs |
| `RYUK_CONNECTION_TIMEOUT` | Ryuk connection timeout |

Prefer configuration in the test or CI environment over committing machine-specific values.

Reuse is opt-in per container, not an environment variable: pass `testcontainers.WithReuseByName("name")` (v0.37.0+). Reuse works only when a container with that name already exists; otherwise a new one is created.

## Debugging a failing container

1. Reproduce locally with the same image tag.
2. Read the container logs:

```go
logs, err := ctr.Logs(ctx)
defer logs.Close()
data, _ := io.ReadAll(logs)
t.Logf("container logs:\n%s", data)
```

3. Stream logs during startup:

```go
testcontainers.WithLogConsumers(&testcontainers.StdoutLogConsumer{})
```

4. Inspect the container state:

```go
info, err := ctr.Inspect(ctx)
t.Logf("state: %+v", info.State)
```

5. Check the wait strategy's timeout and condition. A container that is running is not necessarily ready.
6. Check the mapped port and host; in CI the host may not be `localhost`.
7. Check the architecture: an `amd64` image on an ARM runner may run slowly under emulation or fail.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Timeout waiting for a port | Service not ready, wrong port, or too-short timeout | Use the module default or a log/HTTP/SQL wait; increase timeout |
| Connection refused on `localhost` | Container port not exposed, or wrong host | Use `Endpoint`/`Host` + `MappedPort` |
| Container starts then exits | Bad command, missing env, or entrypoint mismatch | Read logs; fix command/env |
| Image pull fails | Registry auth, rate limit, or wrong tag | `docker login`, mirror, or pin a known tag |
| Tests pass locally, fail in CI | Slow startup, different host, or resource limits | Increase timeout, avoid fixed ports, use `Host` |
| Containers leak after a crash | Ryuk disabled or blocked | Enable Ryuk; use `CleanupContainer` |
| Port already in use | Fixed host port | Remove fixed binding; use random mapped port |
| `permission denied` on the socket | User not in `docker` group or rootless setup | Fix socket permissions or use a remote daemon |

## Checklist

- [ ] CI uses a Docker-capable runner and a realistic timeout.
- [ ] Docker availability is checked explicitly.
- [ ] Ryuk is enabled, or external cleanup is documented.
- [ ] Logs are captured on failure.
- [ ] No fixed host ports.
- [ ] Images are pinned to known tags.
- [ ] Integration tests run in their own job/tag.
