# Generic images, runners, and wait strategies

`GenericImage` is the Rust equivalent of `docker run`: you choose the image, ports, environment, command, and readiness. Use it when no module fits.

## Contents

- [Creating and starting](#creating-and-starting)
- [Runners: sync and async](#runners-sync-and-async)
- [Common image options](#common-image-options)
- [Ports and host addresses](#ports-and-host-addresses)
- [Wait strategies](#wait-strategies)
- [Exec and logs](#exec-and-logs)
- [Cleanup](#cleanup)
- [Checklist](#checklist)

## Creating and starting

```rust
use testcontainers::{
    core::{IntoContainerPort, WaitFor},
    runners::AsyncRunner,
    GenericImage,
};

let container = GenericImage::new("redis", "7.2.4")
    .with_exposed_port(6379.tcp())
    .with_wait_for(WaitFor::message_on_stdout("Ready to accept connections"))
    .start()
    .await?;
```

`GenericImage::new(name, tag)` defines the image. Inherent methods such as `with_exposed_port` and `with_wait_for`, and `ImageExt` methods such as `with_env_var` and `with_startup_timeout`, build a `ContainerRequest`. `start()` comes from the runner trait.

## Runners: sync and async

- `AsyncRunner`: `start().await?`, returns an async container; use `#[tokio::test]`.
- `SyncRunner`: `start()?`, returns a blocking container; requires the `blocking` feature and `#[test]`.
- Do not mix them: a sync test with `AsyncRunner` will not compile or will block the runtime.
- `testcontainers-modules` re-exports `testcontainers`; import the runner from the re-export to keep versions aligned.

## Common image options

```rust
GenericImage::new("myapp", "latest")
    .with_exposed_port(8080.tcp())
    .with_env_var("APP_ENV", "test")
    .with_cmd(["--config", "/app/test.yml"])
    .with_entrypoint("/bin/sh")
    .with_working_dir("/app")
    .with_label("suite", "integration")
    .with_network("bridge")
    .with_startup_timeout(Duration::from_secs(60))
```

- The snippet uses `ImageExt` methods; import `testcontainers::ImageExt` and `std::time::Duration`.
- `with_env_var(key, value)` takes two arguments; the tuple form shown in some module docs does not match the current core signature.
- `with_copy_to` and `with_mount` add files or mounts.
- `with_host_config_modifier` is the escape hatch for Docker `HostConfig` fields not exposed by `ImageExt`.
- `with_health_check` defines a Docker health check when the image does not have one.

## Ports and host addresses

```rust
let container = GenericImage::new("nginx", "1.27-alpine")
    .with_exposed_port(80.tcp())
    .start()
    .await?;

let host = container.get_host()?;
let port = container.get_host_port_ipv4(80.tcp())?;
let url = format!("http://{host}:{port}");
```

- `with_exposed_port` maps the container port to a random host port.
- `with_mapped_port(host_port, container_port)` pins a host port; avoid it in parallel tests.
- `get_host_port_ipv4` and `get_host_port_ipv6` return the mapped port for a container port.
- `get_host()` is not always `localhost`; use it instead of hardcoding.

## Wait strategies

| `WaitFor` | Use for |
| --- | --- |
| `message_on_stdout("...")` | A readiness log on stdout |
| `message_on_stderr("...")` | A readiness log on stderr |
| `message_on_either_std("...")` | Either stream |
| `healthcheck()` | The Docker health check passes |
| `http(HttpWaitStrategy)` | An HTTP endpoint (feature `http_wait_plain`) |
| `seconds(n)` / `millis(n)` | A fixed delay; last resort |
| `log(LogWaitStrategy)` | A custom log strategy |
| `exit(ExitWaitStrategy)` | A container that exits |

```rust
.with_wait_for(WaitFor::healthcheck())
.with_wait_for(WaitFor::message_on_stdout("ready"))
.with_startup_timeout(Duration::from_secs(60))
```

The default startup timeout is usually 60 seconds. Do not use `std::thread::sleep`; a fixed delay is either flaky or slow.

## Exec and logs

```rust
use testcontainers::core::ExecCommand;

let mut exec = container.exec(ExecCommand::new(["sh", "-c", "echo ready"])).await?;
let stdout = exec.stdout_to_vec().await?;
let stderr = exec.stderr_to_vec().await?;

let stdout_stream = container.stdout(true);
let stderr_stream = container.stderr(false);
```

Use exec for readiness checks and assertions inside the container; use stdout/stderr streams for debugging startup failures.

## Cleanup

- Containers implement `Drop`; when the container goes out of scope, it is removed.
- Set `TESTCONTAINERS_COMMAND=keep` to keep containers for inspection.
- There is no Ryuk/reaper in the Rust crate. For Ctrl+C or `kill` of the test process, enable the `watchdog` feature.
- `with_reuse(ReuseDirective::Always)` requires the `reusable-containers` feature; do not rely on it for isolation.

## Checklist

- [ ] The runner matches the test (`AsyncRunner`/`SyncRunner`).
- [ ] Required features (`blocking`, `http_wait_plain`) are enabled.
- [ ] Every exposed port has a wait strategy or module default.
- [ ] Host ports come from `get_host_port_ipv4`.
- [ ] No `std::thread::sleep` is used for readiness.
- [ ] Containers are dropped or kept intentionally.
- [ ] Logs/exec output are available on failure.
