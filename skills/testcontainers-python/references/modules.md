# Testcontainers for Python modules

A module is a pre-configured container for a known service. It supplies the image defaults, credentials, readiness, and connection helpers, so you do not hand-roll the same setup for every test.

## Contents

- [Imports and versions](#imports-and-versions)
- [Installing extras](#installing-extras)
- [PostgreSQL](#postgresql)
- [Redis](#redis)
- [Generic helpers](#generic-helpers)
- [Module helpers](#module-helpers)
- [When to use DockerContainer](#when-to-use-dockercontainer)

## Imports and versions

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

Top-level imports still work in 4.15 with a deprecation warning. If an import fails, check the installed version and switch namespaces rather than mixing both.

`testcontainers.community.generic` exports `ServerContainer` (HTTP servers) and `SqlContainer` (a base class for SQL modules), not a general-purpose `GenericContainer`. Use `DockerContainer` for arbitrary images.

## Installing extras

```bash
pip install "testcontainers[postgres]"
pip install "testcontainers[redis]"
pip install "testcontainers[generic]"
```

The extra pulls the module's dependencies (for example SQLAlchemy or redis-py) in addition to the core package. The `generic` extra installs the dependencies used by `ServerContainer`/`SqlContainer`.

## PostgreSQL

```python
from testcontainers.community.postgres import PostgresContainer

with PostgresContainer("postgres:16-alpine") as postgres:
    url = postgres.get_connection_url()
    # create_engine(url) with SQLAlchemy
```

The default username, password, and database are `test`. Override them with constructor arguments (`username`, `password`, `dbname`) or environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`). `get_connection_url()` returns a SQLAlchemy-compatible URL. The `driver` argument defaults to `psycopg2`; pass `driver=None` to emit a URL without a driver (for psycopg 3).

## Redis

```python
import redis
from testcontainers.community.redis import RedisContainer

with RedisContainer("redis:7-alpine") as redis_container:
    host = redis_container.get_container_host_ip()
    port = redis_container.get_exposed_port(redis_container.port)
    client = redis.Redis(host=host, port=port, decode_responses=True)
```

- `RedisContainer(image="redis:latest", port=6379, password=None)`.
- `get_client()` returns a configured redis-py client.
- `AsyncRedisContainer` provides `get_async_client()` for async tests.
- Use a password when the test exercises authentication.

## Generic helpers

`testcontainers.community.generic` does **not** export a general-purpose `GenericContainer`. It provides:

- `ServerContainer(port, image)` for HTTP servers; it waits until the server responds and exposes `_create_connection_url()`/`get_api_url()` for subclasses.
- `SqlContainer(image, wait_strategy)` as a base class for SQL modules, with `_create_connection_url(...)`.

For an arbitrary image, use `testcontainers.core.container.DockerContainer`. The core class is the most stable API and is documented across versions.

## Module helpers

Prefer module helpers over manual connection construction:

- PostgreSQL: `get_connection_url()`
- Redis: `get_client()` or `get_exposed_port(container.port)`
- Other modules: check the module page for a `get_connection_url`-style helper and the default credentials.

If you override a port, credential, or database, use the getter/URL helper rather than assuming the default.

## When to use DockerContainer

Use `DockerContainer` when:

- no module exists for the service;
- you need an image variant the module does not support;
- you are testing your own application image.

You then own the exposed ports, environment, health check, and wait strategy. See [`containers-and-waiting.md`](containers-and-waiting.md).
