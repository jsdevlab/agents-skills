# Networking and Docker Compose

Containers need to reach the test process and, often, each other. Use a Testcontainers `Network` for container-to-container traffic, and compose when the stack already exists as a compose file.

## Contents

- [Creating a network](#creating-a-network)
- [Network aliases](#network-aliases)
- [Connection modes](#connection-modes)
- [Docker Compose](#docker-compose)
- [Checklist](#checklist)

## Creating a network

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
        host = app.get_container_host_ip()
        port = app.get_exposed_port(8080)
        url = f"http://{host}:{port}"
```

- `Network` is the public Testcontainers class and a context manager. `DockerNetwork` appears in some docs as a typing name for docker-py's model; import `Network` from `testcontainers.core.network`.
- `with Network() as network:` creates the network on entry and removes it on exit. For manual control, call `network.create()` and `network.remove()` in `finally`.
- Containers joined to the network can use aliases and internal ports.
- Configure each container before entering its `with` block; `start()` runs on entry.

## Network aliases

```python
container.with_network(network)
container.with_network_aliases("database", "database.local")
```

Another container on the same network can resolve `database` and connect to the internal port (`5432`), not the random host port. `with_network_aliases` takes positional strings, not a list. Use `localhost` only for the test process, and only when the container host is actually local.

## Connection modes

Testcontainers for Python supports connection modes through `TESTCONTAINERS_CONNECTION_MODE`:

- `bridge_ip` (default): the container's bridge IP; good for container-to-container and Docker-in-Docker.
- `gateway_ip`: the gateway IP; useful when containers need to reach the host network.
- `docker_host`: the Docker host address; good for local development and host-side access.

Use the mode that matches where the test process runs. Do not hardcode a mode that only works on your laptop.

To reach a service running on the test host from inside a container, use `gateway_ip` mode or a `SocatContainer` (`from testcontainers.socat import SocatContainer`) with `host.docker.internal`. Python does not document the `host.testcontainers.internal` hostname used by other languages.

## Docker Compose

```python
from testcontainers.compose import DockerCompose

with DockerCompose(
    context="path/to/compose/directory",
    compose_file_name="docker-compose.yml",
    pull=True,
    build=True,
    wait=True,
) as compose:
    host, port = compose.get_service_host_and_port("web", 8080)
    stdout, stderr, exit_code = compose.exec_in_container(
        ["ls", "-la"], service_name="web"
    )
    logs = compose.get_logs("web")
```

Options:

- `compose_file_name` accepts a string or a list of files.
- `pull`, `build`, `wait`, `env_file`, `services`, `profiles`, `keep_volumes`.
- `get_service_host`, `get_service_port`, `get_service_host_and_port`.
- `exec_in_container`, `get_logs`, `get_container`, `wait_for(url)`.
- Use `wait=True` and health checks in the compose file for readiness.
- Use compose for multi-service stacks; use a module for a single dependency.

## Checklist

- [ ] Multi-container tests use a `Network` and aliases.
- [ ] Container-to-container addresses use aliases and internal ports.
- [ ] Network aliases are positional strings, and containers are configured before start.
- [ ] Host-side access uses `get_container_host_ip()` + `get_exposed_port()`.
- [ ] The connection mode matches the environment; host access uses `gateway_ip` or `SocatContainer`.
- [ ] Networks are removed in `finally` or by `with Network()`.
- [ ] Compose environments are used as context managers or explicitly stopped.
- [ ] No fixed host ports.
