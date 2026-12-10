# Networking and Docker Compose

Testcontainers for Rust exposes container ports to the host and can attach containers to a named network. For multi-service stacks with service discovery, Docker Compose is the supported path.

## Contents

- [Exposing container ports](#exposing-container-ports)
- [Host addresses](#host-addresses)
- [Named networks](#named-networks)
- [Host-port exposure](#host-port-exposure)
- [Docker Compose](#docker-compose)
- [Checklist](#checklist)

## Exposing container ports

```rust
let container = GenericImage::new("nginx", "1.27-alpine")
    .with_exposed_port(80.tcp())
    .start()
    .await?;

let port = container.get_host_port_ipv4(80.tcp())?;
```

- `with_exposed_port` publishes the container port on a random host port.
- `with_mapped_port(host_port, container_port)` pins a host port; avoid it in parallel tests.
- `get_host_port_ipv4`/`get_host_port_ipv6` return the mapped port.

## Host addresses

```rust
let host = container.get_host()?;
let url = format!("http://{host}:{port}");
```

`get_host()` may not be `localhost`; Docker Desktop, remote daemons, and CI can report a different address. Use the helper rather than hardcoding.

## Named networks

```rust
let container = GenericImage::new("myapp", "latest")
    .with_network("bridge")
    .start()
    .await?;
```

`with_network` attaches the container to a Docker network that must already exist; the crate has no API to create one. Use a pre-created network (for example `bridge`), or Docker Compose when you need multiple services with aliases and dependency ordering.

## Host-port exposure

With the `host-port-exposure` feature, a container can reach a service running on the host:

```rust
let container = GenericImage::new("alpine", "3.20")
    .with_entrypoint("/bin/sh")
    .with_cmd(["-c", "sleep 30"])
    .with_exposed_host_port(8080)
    .start()
    .await?;
// Inside the container: http://host.testcontainers.internal:8080
```

- The host service must already be listening.
- The feature starts an SSH sidecar and creates a reverse tunnel.
- Host-port exposure does not support `reusable-containers`, host network mode, or `container:<id>` network sharing.
- Port 22 is reserved for the sidecar.

## Docker Compose

```bash
cargo add testcontainers --dev --features docker-compose
```

```rust
use testcontainers::compose::DockerCompose;

#[tokio::test]
async fn stack_works() -> Result<(), Box<dyn std::error::Error>> {
    let mut compose = DockerCompose::with_local_client(&["tests/docker-compose.yml"]);
    compose.up().await?;

    let redis = compose.service("redis").expect("redis service");
    let host = redis.get_host().await?;
    let port = redis.get_host_port_ipv4(6379).await?;
    let _ = format!("redis://{host}:{port}");

    compose.down().await?;
    Ok(())
}
```

- Compose support is async-only in the current crate.
- `with_local_client` uses the local `docker compose` CLI; `with_containerised_client` runs compose in a container; `with_auto_client` tries local first.
- `up()` uses Compose's `--wait` behavior; define health checks in the compose file.
- `service("name")` returns a container reference with the full container API.
- `down()` consumes the compose value; dropping it cleans up automatically.
- Set `with_remove_volumes(true/false)` and `with_remove_images(true/false)` to control cleanup.
- Use a unique project name (the default is a UUID) to avoid collisions in parallel tests.

## Checklist

- [ ] Exposed ports are mapped and read with `get_host_port_ipv4`.
- [ ] `get_host()` is used instead of hardcoded `localhost`.
- [ ] Named networks referenced by `with_network` already exist; the crate does not create them.
- [ ] Host-port exposure uses `host.testcontainers.internal` and a listening host service.
- [ ] Compose is used for multi-service stacks with aliases and health checks.
- [ ] Compose tests are async and enable the `docker-compose` feature.
- [ ] Stacks are torn down with `down()` or drop.
