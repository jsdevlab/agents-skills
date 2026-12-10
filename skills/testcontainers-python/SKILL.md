---
name: testcontainers-python
description: >-
  Use this skill to write reliable Python integration tests with Testcontainers for Python: pre-configured containers for PostgreSQL, Redis, Kafka, MongoDB, and other services; DockerContainer for custom images; wait strategies; networks and aliases; Docker Compose; pytest fixtures; cleanup and Ryuk; and CI. Trigger it when the user mentions Testcontainers, testcontainers-python, Python integration tests with Docker, test databases or queues in Python, or container-based test infrastructure in Python. Chinese cues — Python 集成测试, Testcontainers Python, 容器测试, 测试数据库, PostgreSQL 测试, Redis 测试, Kafka 测试, Docker 测试, 等待策略, 测试清理, pytest. Skip non-Python Testcontainers usage and unit tests that do not need containers.
---

# Testcontainers for Python

Testcontainers for Python gives pytest (or unittest) real dependencies in disposable Docker containers. The API is context-manager based, and the main risks are containers that are not ready, hardcoded ports, and resources that are never stopped.

## Prerequisites

- Docker or Podman installed and running.
- Python 3.10 or newer for the current `testcontainers` package (4.15 at the time of writing; check `requires-python` for your version).
- `pytest` or another test runner.

## Core rules

1. **Use a module when one exists.** `testcontainers.community.postgres.PostgresContainer`, `RedisContainer`, and the other module containers encode ports, credentials, readiness, and connection URLs.
2. **Use the context manager.** `with RedisContainer() as container:` starts on entry and calls `stop()` on exit, which removes the container. Configure the container before entering the block. If you manage manually, call `stop()` in `finally`; there is no separate container `remove()` method.
3. **Use structured wait strategies, never `time.sleep`.** `LogMessageWaitStrategy`, `HttpWaitStrategy`, `PortWaitStrategy`, and `HealthcheckWaitStrategy` are deterministic; attach one with `container.waiting_for(...)` before `start()`. `wait_for_logs` still works, but its string/callable form is deprecated.
4. **Use mapped ports.** `get_exposed_port(port)` returns the random host port; `get_container_host_ip()` returns the host.
5. **Use module helpers for connection strings.** `PostgresContainer.get_connection_url()` and `RedisContainer.get_client()` already account for the mapped port and credentials.
6. **Keep tests independent.** Each test gets its own container, or use a session-scoped fixture for a read-only service.
7. **Pin image tags.** `postgres:16-alpine` is reproducible; `postgres:latest` is not.

## Workflow

1. **Find a module** at <https://testcontainers.com/modules/?language=python> or in `testcontainers.community`.
2. **Install** the package with the module extra: `pip install "testcontainers[postgres]"`.
3. **Start** the container in a `with` block or a pytest fixture.
4. **Wait** for readiness using the module's built-in wait or `container.waiting_for(LogMessageWaitStrategy(...))`.
5. **Connect** through the module helper or `get_container_host_ip()` + `get_exposed_port()`.
6. **Exit the context / stop the container** so Ryuk and the context manager can clean up.
7. **Run** `pytest` with Docker available.

## Module imports and versions

In testcontainers-python **4.15+**, community modules live under `testcontainers.community`:

```python
from testcontainers.community.postgres import PostgresContainer
from testcontainers.community.redis import RedisContainer
```

In **4.6–4.14**, import modules from the top level:

```python
from testcontainers.postgres import PostgresContainer
from testcontainers.redis import RedisContainer
```

Top-level imports still work in 4.15 with a deprecation warning. Check the installed version and use the corresponding import; do not mix both namespaces. The core container is always `testcontainers.core.container.DockerContainer`.

`testcontainers.community.generic` exports `ServerContainer` and `SqlContainer`, not a general-purpose `GenericContainer`; use `DockerContainer` for arbitrary images.

## Module-first examples

### PostgreSQL

```python
from testcontainers.community.postgres import PostgresContainer

with PostgresContainer("postgres:16-alpine") as postgres:
    url = postgres.get_connection_url()
    # SQLAlchemy: create_engine(url)
```

`PostgresContainer` defaults to username/password/database `test`; pass `username`, `password`, and `dbname` to override. `get_connection_url()` returns a SQLAlchemy-compatible URL; the constructor's `driver` argument defaults to `psycopg2`, and `driver=None` omits the driver from the URL (for example for psycopg 3).

### Redis

```python
import redis
from testcontainers.community.redis import RedisContainer

with RedisContainer("redis:7-alpine") as redis_container:
    host = redis_container.get_container_host_ip()
    port = redis_container.get_exposed_port(redis_container.port)
    client = redis.Redis(host=host, port=port, decode_responses=True)

    client.set("key", "value")
    assert client.get("key") == "value"
```

`RedisContainer` also offers `get_client()` and `AsyncRedisContainer` for async clients.

## Generic containers

When no module fits, use `DockerContainer`:

```python
from testcontainers.core.container import DockerContainer
from testcontainers.core.wait_strategies import LogMessageWaitStrategy

container = (
    DockerContainer("nginx:1.27-alpine")
    .with_exposed_ports(80)
    .waiting_for(LogMessageWaitStrategy("Configuration complete; ready for start"))
)

with container:
    host = container.get_container_host_ip()
    port = container.get_exposed_port(80)
    url = f"http://{host}:{port}"
```

Configure ports, environment, and wait strategies **before** entering the `with` block; `__enter__` calls `start()`.

Common methods:

- `with_exposed_ports(80, "443/tcp")`
- `with_env("KEY", "VALUE")`, `with_env_file(".env")`
- `with_command(...)`; pass `entrypoint` and `working_dir` as constructor keyword arguments
- `with_volume_mapping(host, container, mode)`
- `with_network(network)`, `with_network_aliases("db", "db.local")` (aliases are positional strings)
- `waiting_for(strategy)` to set readiness before start
- `start()`, `stop(force=True, delete_volume=True)`, `exec(...)`, `get_logs()`, `get_container_info()`

## Wait strategies

```python
from testcontainers.core.wait_strategies import (
    HttpWaitStrategy,
    LogMessageWaitStrategy,
    PortWaitStrategy,
)

container = (
    DockerContainer("myapp:latest")
    .with_exposed_ports(8080)
    .waiting_for(LogMessageWaitStrategy("Ready to accept connections"))
)
# Or use HttpWaitStrategy(8080, "/health") / PortWaitStrategy(8080).
```

- Attach the strategy with `waiting_for(...)` before `start()`; the strategy runs after the container starts.
- Prefer a readiness signal the service emits (log line, HTTP status, SQL ping) over a fixed delay.
- Module containers usually wait in `start()`; do not add a redundant sleep.
- Set a startup timeout with `strategy.with_startup_timeout(...)` when the default 120 seconds is too short or too long.
- `wait_for_logs(container, "message")` still runs, but its string/callable form is deprecated in favor of `LogMessageWaitStrategy`.
- `time.sleep` is not a wait strategy; it is either flaky or slow.

## Networking

```python
from testcontainers.community.postgres import PostgresContainer
from testcontainers.core.container import DockerContainer
from testcontainers.core.network import Network
from testcontainers.core.wait_strategies import HttpWaitStrategy

with Network() as network:
    db = (
        PostgresContainer("postgres:16-alpine")
        .with_network(network)
        .with_network_aliases("database")
    )
    app = (
        DockerContainer("myapp:latest")
        .with_network(network)
        .with_network_aliases("app")
        .with_exposed_ports(8080)
        .with_env("DB_HOST", "database")
        .with_env("DB_PORT", "5432")
        .waiting_for(HttpWaitStrategy(8080, "/health"))
    )
    with db, app:
        # Host-side access:
        host = app.get_container_host_ip()
        port = app.get_exposed_port(8080)
```

- Containers on the same network use aliases and internal ports; `with_network_aliases` takes positional strings.
- Configure the container before entering its `with` block; `start()` runs on entry.
- Use `get_container_host_ip()` + `get_exposed_port()` from the test process.
- `Network` from `testcontainers.core.network` is the public wrapper and a context manager. Some older docs show `DockerNetwork`, but the exported class is `Network`.
- To reach a service on the test host, set `TESTCONTAINERS_CONNECTION_MODE=gateway_ip` so containers use the host gateway. Alternatively, use a `SocatContainer` (`testcontainers.socat`) forwarding to `host.docker.internal`. Python does not document the `host.testcontainers.internal` hostname used by other languages.

## Docker Compose

```python
from testcontainers.compose import DockerCompose

with DockerCompose(
    context=".",
    compose_file_name="docker-compose.yml",
    pull=True,
    build=True,
    wait=True,
) as compose:
    host, port = compose.get_service_host_and_port("web", 8080)
    stdout, stderr, exit_code = compose.exec_in_container(["ls", "-la"], service_name="web")
```

- `DockerCompose` accepts multiple compose files, `env_file`, `services`, `profiles`, and `keep_volumes`.
- `get_service_host`, `get_service_port`, and `get_service_host_and_port` resolve mapped endpoints.
- `wait_for(url)` waits for a service URL; compose health checks are more robust.
- Use compose for multi-service stacks; use a module for a single dependency.

## Cleanup, fixtures, and Ryuk

- The `with` block calls `stop()` on exit, which stops and removes the container.
- `with Network() as network:` creates the network on entry and removes it on exit.
- Manual lifecycle: `container.start()`, then `container.stop()` in `finally`. Use `stop(delete_volume=False)` to keep volumes.
- A pytest fixture is the cleanest shared setup:

```python
import pytest
from testcontainers.community.postgres import PostgresContainer

@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16-alpine") as container:
        yield container
```

- Ryuk removes leftovers after a crash; do not disable it without external cleanup.
- Do not share a mutable container across tests without resetting state.

## Build images and copy files

Use `DockerImage` to build your application image from a Dockerfile, then pass the built image to `DockerContainer`:

```python
from pathlib import Path

from testcontainers.core.container import DockerContainer
from testcontainers.core.image import DockerImage
from testcontainers.core.wait_strategies import HttpWaitStrategy

with DockerImage(path=".", tag="myapp:test") as image:
    with (
        DockerContainer(str(image))
        .with_exposed_ports(8080)
        .with_copy_into_container(Path("tests/fixtures/seed.json"), "/app/seed.json")
        .waiting_for(HttpWaitStrategy(8080, "/health"))
    ) as container:
        ...
```

- `DockerImage(path=..., tag=..., dockerfile_path=..., buildargs=..., target=..., no_cache=..., platform=...)` forwards extra keyword arguments to docker-py's build call.
- The image is removed on context exit unless `clean_up=False`.
- Copy data into a container with `with_copy_into_container(transferable, destination, mode)` before start, or `copy_into_container(...)` after start. `Transferable` is `bytes` or a `pathlib.Path`; a directory is packed recursively.
- Copy a file out with `copy_from_container(source_in_container, destination_on_host)`.
- Prefer copying files over bind mounts when Docker may be remote.

## CI

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0 # v7.1.0
  with:
    python-version: "3.12"
- run: pip install -e ".[test]" "testcontainers[postgres]"
- run: pytest -q
```

- GitHub-hosted Ubuntu runners have Docker.
- Increase pytest timeouts for image pulls and startup.
- Run integration tests in a separate job/marker from unit tests.
- Cache pip dependencies, not container state.

## Anti-patterns

- **`time.sleep` before connecting.** Use a structured wait strategy.
- **Configuring a container after entering `with`.** `__enter__` starts it; chain `with_exposed_ports`/`waiting_for` before the block.
- **Using the deprecated `wait_for_logs` string form.** Use `LogMessageWaitStrategy` with `waiting_for`.
- **Passing a list to `with_network_aliases`.** The method takes positional strings: `with_network_aliases("db")`.
- **Assuming `host.testcontainers.internal` works in Python.** Use `TESTCONTAINERS_CONNECTION_MODE=gateway_ip` or a `SocatContainer`.
- **Calling `with_healthcheck`.** It is not part of the Python API; use `HealthcheckWaitStrategy` or an image health check.
- **Hardcoded host ports.** Use `get_exposed_port`.
- **Starting without `with` or `finally`.** Containers leak until Ryuk runs.
- **Using `latest` tags.** Pin versions.
- **Using `DockerContainer` when a module exists.** You reimplement credentials and readiness.
- **Sharing one mutable database across tests.** Reset state or use one container per test.
- **Mixing `testcontainers.community.*` and top-level imports.** Use the namespace that matches the installed version.
- **Ignoring container logs on failure.** Call `get_logs()` before teardown.

## Validation checklist

- [ ] A module is used where one exists.
- [ ] Import paths match the installed version (4.15+ `testcontainers.community.*`, 4.6–4.14 top-level).
- [ ] Every container is in a `with` block or stopped in `finally`.
- [ ] Every exposed port has a structured wait strategy or module default.
- [ ] Ports are obtained with `get_exposed_port`.
- [ ] No `time.sleep` is used for readiness.
- [ ] Network aliases are positional strings.
- [ ] Image tags are pinned.
- [ ] Tests do not share mutable state across parallel workers.
- [ ] CI has Docker and a realistic timeout.
- [ ] Container logs are captured on failure.

## Reference map

| Task | Read |
| --- | --- |
| Module imports, extras, module helpers, version differences | [`references/modules.md`](references/modules.md) |
| DockerContainer, ports, files, exec, wait strategies, cleanup | [`references/containers-and-waiting.md`](references/containers-and-waiting.md) |
| Networks, aliases, host access, Docker Compose | [`references/networking-and-compose.md`](references/networking-and-compose.md) |
| CI, Ryuk, fixtures, debugging, common failures | [`references/ci-and-troubleshooting.md`](references/ci-and-troubleshooting.md) |

## Official links

- Testcontainers for Python: <https://testcontainers-python.readthedocs.io/en/latest/>
- Module catalog: <https://testcontainers.com/modules/?language=python>
- GitHub repository: <https://github.com/testcontainers/testcontainers-python>
