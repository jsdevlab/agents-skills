# DockerContainer and wait strategies

`DockerContainer` is the core Testcontainers for Python class. Use it when a module does not fit; you control the image, ports, environment, files, command, and readiness.

## Contents

- [Starting a container](#starting-a-container)
- [Common methods](#common-methods)
- [Ports and addresses](#ports-and-addresses)
- [Wait strategies](#wait-strategies)
- [Exec and logs](#exec-and-logs)
- [Build images and copy files](#build-images-and-copy-files)
- [Cleanup](#cleanup)
- [Checklist](#checklist)

## Starting a container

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

The context manager calls `start()` on entry and `stop()` on exit; `stop()` removes the container by default. Configure the container before the `with` block; configuration calls after entry happen too late. If you need manual control, use `try/finally` with `stop()`.

## Common methods

```python
container = DockerContainer("myapp:latest", working_dir="/app", entrypoint=["/bin/sh"])
container.with_exposed_ports(8080, "443/tcp")
container.with_env("APP_ENV", "test")
container.with_env_file(".env")
container.with_command(["serve", "--port", "8080"])
container.with_volume_mapping("./config", "/app/config", "ro")
container.with_network(network)
container.with_network_aliases("app", "app.local")
```

- `with_exposed_ports` maps container ports to random host ports; prefer it over `with_bind_ports`.
- `with_env` adds one variable; `with_env_file` reads a file.
- Options without a builder method (for example `entrypoint`, `working_dir`) are constructor keyword arguments forwarded to docker-py's run call.
- `with_volume_mapping(host, container, mode)` mounts a host path; avoid bind mounts when Docker is remote.
- `with_network` attaches a `Network`; `with_network_aliases` takes positional alias strings, not a list.
- `waiting_for(strategy)` sets the readiness strategy that runs after `start()`.
- There is no `with_healthcheck` method in the Python API; use `HealthcheckWaitStrategy` or an image health check.

## Ports and addresses

```python
host = container.get_container_host_ip()
port = container.get_exposed_port(8080)
url = f"http://{host}:{port}"
```

- The exposed port is the container port; the host port is random.
- Never hardcode `localhost:8080`; in CI the host may differ.
- `with_bind_ports(80, 8080)` fixes the host port; avoid it in parallel tests.

## Wait strategies

```python
from testcontainers.core.wait_strategies import (
    HealthcheckWaitStrategy,
    HttpWaitStrategy,
    LogMessageWaitStrategy,
    PortWaitStrategy,
)

container.waiting_for(LogMessageWaitStrategy("Ready to accept connections"))
container.waiting_for(HttpWaitStrategy(8080, "/health"))
container.waiting_for(PortWaitStrategy(5432))
container.waiting_for(HealthcheckWaitStrategy())
```

- Attach a strategy before `start()`; `waiting_for` stores it and runs it after the container starts.
- `LogMessageWaitStrategy` is the usual choice for a clear startup message.
- `HttpWaitStrategy(port, path)` checks an HTTP endpoint and lets you set status codes, headers, auth, TLS, and a response predicate.
- `PortWaitStrategy` checks that a TCP port accepts connections; `HealthcheckWaitStrategy` waits for Docker's health check.
- Strategies are objects: call `with_startup_timeout(...)` or `with_poll_interval(...)` on them.
- `wait_for_logs(container, "message")` still exists, but the string/callable form is deprecated; prefer `LogMessageWaitStrategy`.
- Module containers usually wait inside `start()`; do not add a redundant sleep.
- Default retry is 120 seconds with a 1-second interval; tune it with `TC_MAX_TRIES` and `TC_POOLING_INTERVAL` when needed.
- `time.sleep` is not a wait strategy.

## Exec and logs

```python
result = container.exec(["sh", "-c", "echo ready"])
print(result.output)
print(result.exit_code)

stdout, stderr = container.get_logs()
info = container.get_container_info()
```

- `exec` returns the command output and exit code; use it for assertions inside the container.
- `get_logs()` returns stdout and stderr; call it before teardown when a start fails.
- `get_container_info()` exposes Docker inspect data (state, config, network).

## Build images and copy files

```python
from pathlib import Path

from testcontainers.core.container import DockerContainer
from testcontainers.core.image import DockerImage
from testcontainers.core.wait_strategies import HttpWaitStrategy

with DockerImage(path="./app", tag="myapp:test", buildargs={"ENV": "test"}) as image:
    container = (
        DockerContainer(str(image))
        .with_exposed_ports(8080)
        .with_copy_into_container(Path("tests/fixtures/seed.json"), "/app/seed.json")
        .waiting_for(HttpWaitStrategy(8080, "/health"))
    )
    with container:
        container.copy_into_container(b"generated at test time", "/app/generated.txt")
```

- `DockerImage(path=..., tag=..., dockerfile_path=..., buildargs=..., target=..., no_cache=..., platform=...)` builds on entry and removes the image on exit unless `clean_up=False`.
- Extra keyword arguments are forwarded to docker-py's `images.build`.
- `with_copy_into_container` stages data before start; `copy_into_container` copies into a running container. Both accept `bytes` or a `pathlib.Path` (a directory is packed recursively) plus an optional mode.
- `copy_from_container(source_in_container, destination_on_host)` collects a file from a running container.
- Prefer copying over bind mounts when Docker is remote.

## Cleanup

```python
container = DockerContainer("nginx:alpine")
container.start()
try:
    ...
finally:
    container.stop()
```

- The `with` block is the simplest correct pattern.
- `stop(force=True, delete_volume=True)` stops and removes the container. There is no separate container `remove()` method; use `stop(delete_volume=False)` to keep volumes.
- Ryuk removes leftovers after a crash; do not disable it without external cleanup.
- Module containers implement the same context-manager contract.

## Checklist

- [ ] Every container is in a `with` block or stopped in `finally`.
- [ ] Configuration happens before entering the `with` block.
- [ ] Every exposed port has a structured wait strategy or module default.
- [ ] Network aliases are passed as positional strings.
- [ ] Host ports use `get_exposed_port`.
- [ ] No `time.sleep` is used for readiness.
- [ ] Logs/exec output are captured on failure.
- [ ] Bind mounts are avoided when Docker is remote.
