# CI, reuse, and troubleshooting

Container tests behave differently in CI: slower pulls, a shared Docker daemon, constrained resources, and processes that may be killed before teardown. Plan for it.

## Contents

- [CI baseline](#ci-baseline)
- [Docker availability](#docker-availability)
- [Global setup](#global-setup)
- [Ryuk and cleanup](#ryuk-and-cleanup)
- [Configuration variables](#configuration-variables)
- [Reuse](#reuse)
- [Debugging](#debugging)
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
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: "24"
      - run: npm ci
      - run: npx jest --runInBand
```

- GitHub-hosted Ubuntu runners have Docker.
- `--runInBand` (Jest) or a limited Vitest worker pool prevents a container-heavy suite from starving the runner.
- Increase Jest/Vitest hook and test timeouts for image pulls and startup.
- Use a dedicated integration job; do not make the unit suite wait for Docker.

## Docker availability

- Check `docker info` in CI before the test step when the environment is not guaranteed.
- In a setup hook, distinguish a missing runtime from a test failure:

```ts
import { getContainerRuntimeClient } from "testcontainers";

try {
  const client = await getContainerRuntimeClient();
  console.log(client.info);
} catch (err) {
  throw new Error(`Docker is unavailable: ${String(err)}`);
}
```

- On Linux the socket is usually `/var/run/docker.sock`; on Docker Desktop it is a named pipe or socket. `DOCKER_HOST` overrides it.
- A remote Docker daemon changes the host returned by `getHost()`; always use the helper.
- Rootless Docker and Podman work when the socket and permissions are configured, but some features differ.

## Global setup

- Jest `globalSetup`/`globalTeardown` and Vitest `globalSetup` run in a separate process from test files.
- Start shared containers in setup, stop them in teardown, and pass only serializable connection values to tests (Vitest `project.provide`/`inject`, environment variables, or a temp file).
- Prefer one container per test file unless startup time is a real problem; a shared mutable database needs per-test resets.

## Ryuk and cleanup

Ryuk removes labelled containers, networks, and volumes when the session ends, even after a crash.

- Do not disable Ryuk unless the CI runner is ephemeral and has external cleanup.
- If Ryuk cannot start, containers leak; check `docker ps -a`.
- `container.stop()` is still the primary cleanup; Ryuk is the safety net.
- `withAutoCleanup(false)` disables Ryuk for one container; explicit `stop()` still applies.

## Configuration variables

| Variable | Effect |
| --- | --- |
| `DOCKER_HOST` | Docker daemon socket/URL |
| `DOCKER_AUTH_CONFIG` | JSON registry credentials for private images |
| `TESTCONTAINERS_HOST_OVERRIDE` | Host used to reach mapped ports |
| `TESTCONTAINERS_RYUK_DISABLED` | Disable the reaper |
| `TESTCONTAINERS_REUSE_ENABLE` | Enable/disable reuse (`true`/`false`) |
| `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX` | Prefix image names for a mirror |
| `TESTCONTAINERS_RYUK_PRIVILEGED` | Run Ryuk privileged when required |
| `TESTCONTAINERS_RYUK_VERBOSE` | Verbose Ryuk logs |

## Reuse

```ts
const container = await new GenericContainer("alpine:3.20")
  .withCommand(["sleep", "infinity"])
  .withReuse()
  .start();
```

- Reuse returns the same container when the configuration matches.
- Reuse is enabled by default when `TESTCONTAINERS_REUSE_ENABLE` is not set; set it to `false` to disable.
- Do not rely on reuse for isolation; use it for local iteration.
- Reuse plus disabled auto-removal can leave containers behind; clean them up deliberately.

## Debugging

1. Run the failing test alone with `--runInBand`.
2. Attach a log consumer before start:

```ts
new GenericContainer("myapp:latest")
  .withLogConsumer((stream) => stream.on("data", console.log))
  .start();
```

3. Read logs after start with `await container.logs()`.
4. Inspect the container with `container.exec(["env"])`, `container.exec(["cat", "/app/config"])`, or `docker inspect <id>`.
5. Check the wait strategy condition and timeout.
6. Check the mapped host/port; CI may not use `localhost`.
7. Check the architecture: an `amd64` image on ARM may be slow under emulation.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Timeout waiting for ports | Service not ready, wrong port, or short timeout | Use a module default or a log/HTTP wait; increase timeout |
| Connection refused | Wrong host/port or port not exposed | Use `getHost()` + `getMappedPort()` |
| Container exits immediately | Bad command, missing env, entrypoint mismatch | Read logs; fix command/env |
| Image pull fails | Auth, rate limit, wrong tag | `docker login`, mirror, pin a tag |
| Tests pass locally, fail in CI | Slow startup, different host, fewer resources | Increase timeout, avoid fixed ports, use helpers |
| Containers leak | Ryuk disabled/blocked or missing `stop()` | Enable Ryuk; always stop |
| `EADDRINUSE` | Fixed host port | Remove fixed binding |
| Reused container has stale state | Reuse across tests | Disable reuse or reset state |

## Checklist

- [ ] CI has Docker and a realistic timeout.
- [ ] Ryuk is enabled or external cleanup is documented.
- [ ] Containers are stopped in teardown.
- [ ] Logs are captured on failure.
- [ ] Image tags are pinned.
- [ ] No fixed host ports.
- [ ] Integration tests run in a separate job.
