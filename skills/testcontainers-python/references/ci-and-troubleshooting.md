# CI, fixtures, and troubleshooting

Container tests behave differently in CI: slower pulls, a shared Docker daemon, constrained resources, and a process that may be killed before teardown. Plan for it.

## Contents

- [CI baseline](#ci-baseline)
- [Docker availability](#docker-availability)
- [Pytest fixtures](#pytest-fixtures)
- [Ryuk and cleanup](#ryuk-and-cleanup)
- [Configuration variables](#configuration-variables)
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
      - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
        with:
          python-version: "3.12"
      - run: pip install -e ".[test]" "testcontainers[postgres]"
      - run: pytest -q -m integration
```

- GitHub-hosted Ubuntu runners have Docker.
- Mark integration tests with `@pytest.mark.integration` and run them in a separate job.
- Increase pytest timeouts for image pulls and startup.
- Run integration tests with limited parallelism if many containers overload the runner.
- Cache pip dependencies, not container state.

## Docker availability

- Check `docker info` in CI before the pytest step when the environment is not guaranteed.
- In a fixture, distinguish a missing daemon from a test failure:

```python
import docker
import pytest

@pytest.fixture(scope="session", autouse=True)
def require_docker():
    try:
        docker.from_env().ping()
    except docker.errors.DockerException as exc:
        pytest.skip(f"Docker is unavailable: {exc}")
```

- `DOCKER_HOST` overrides the socket/URL.
- On Linux the socket is usually `/var/run/docker.sock`; Docker Desktop uses a named pipe or socket.
- Rootless Docker and Podman work when the socket and permissions are configured.

## Pytest fixtures

```python
import pytest
from testcontainers.community.postgres import PostgresContainer

@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16-alpine") as container:
        yield container
```

- Use `scope="session"` for a read-only shared service; use function scope for isolation.
- The `with` block ensures cleanup when the fixture is torn down.
- Do not share a mutable database across tests without resetting state.
- For per-test isolation, create the container in a function-scoped fixture or use transactions/schemas.

## Ryuk and cleanup

- Ryuk removes labelled containers after the process exits, even on a crash.
- Do not disable Ryuk unless the CI runner is ephemeral and has external cleanup.
- The context manager and `finally` blocks are the primary cleanup; Ryuk is the safety net.
- `TESTCONTAINERS_RYUK_DISABLED=true` disables it; use only when necessary.

## Configuration variables

| Variable | Effect |
| --- | --- |
| `DOCKER_HOST` | Docker daemon socket/URL |
| `DOCKER_AUTH_CONFIG` | JSON registry credentials for private images |
| `TESTCONTAINERS_CONNECTION_MODE` | `bridge_ip`, `gateway_ip`, or `docker_host` |
| `TESTCONTAINERS_RYUK_DISABLED` | Disable the reaper |
| `TC_MAX_TRIES` | Max readiness attempts (default 120) |
| `TC_POOLING_INTERVAL` | Seconds between attempts (default 1) |
| `TESTCONTAINERS_HOST_OVERRIDE` | Host used to reach mapped ports |

## Debugging

1. Reproduce the failing test alone: `pytest path/to/test.py::test_name -q`.
2. Capture logs before teardown:

```python
try:
    container.start()
    ...
finally:
    print(container.get_logs())
    container.stop()
```

3. Inspect container state with `container.get_container_info()`.
4. Execute a diagnostic command with `container.exec([...])`.
5. Check the wait strategy and startup timeout.
6. Check the mapped host/port; CI may not use `localhost`.
7. Check the architecture: an `amd64` image on ARM may be slow under emulation.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Import error for a module | Wrong namespace for the installed version | Use `testcontainers.community.*` on 4.15+, top-level on 4.6–4.14 |
| Timeout waiting for readiness | Service not ready, wrong port, short timeout | Use `LogMessageWaitStrategy`, `HttpWaitStrategy`, `PortWaitStrategy`, or the module default; increase timeout |
| Connection refused | Wrong host/port | Use `get_container_host_ip()` + `get_exposed_port()` |
| Container exits immediately | Bad command/env/entrypoint | Read logs; fix config |
| Containers leak | Ryuk disabled/blocked or missing `stop()` | Enable Ryuk; use `with`/`finally` |
| `EADDRINUSE` | Fixed host port | Use `with_exposed_ports` |
| Tests pass locally, fail in CI | Slow startup, different host, fewer resources | Increase timeout, avoid fixed ports, use helpers |

## Checklist

- [ ] CI has Docker and a realistic timeout.
- [ ] Integration tests use a pytest marker and a separate job.
- [ ] Fixtures use `with` or an explicit `stop()`.
- [ ] Ryuk is enabled or external cleanup is documented.
- [ ] Logs are captured on failure.
- [ ] Image tags are pinned.
- [ ] No fixed host ports.
