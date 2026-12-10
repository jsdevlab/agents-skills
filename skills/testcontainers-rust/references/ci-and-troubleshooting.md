# CI, cleanup, and troubleshooting

Rust container tests fail in CI for the usual reasons: a missing Docker socket, a slow image pull, a feature that was not enabled, or a runner mismatch. Make those failures explicit.

## Contents

- [CI baseline](#ci-baseline)
- [Docker availability](#docker-availability)
- [Cleanup and keep](#cleanup-and-keep)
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
      - uses: dtolnay/rust-toolchain@39008827e6b4319a349e9a42dfc90579dd25f1ca # stable branch
      - run: cargo test
```

- GitHub-hosted Ubuntu runners have Docker.
- Enable required features in `[dev-dependencies]`, for example `testcontainers = { version = "...", features = ["blocking", "docker-compose", "http_wait_plain"] }`.
- Avoid `--all-features`: `ring` (default), `aws-lc-rs`, and `ssl` are mutually alternative crypto providers, and `--all-features` also enables every feature of the crate under test.
- Increase the test timeout for image pulls and startup.
- If the suite is long, separate container tests into a dedicated job or use a cargo nextest profile.
- Cache `~/.cargo` and `target`, not container state.

## Docker availability

- Verify `docker info` in CI when the environment is not guaranteed.
- `DOCKER_HOST` overrides the socket/URL.
- A remote daemon changes the host returned by `get_host()`; use it.
- Rootless Docker and Podman work when the socket and permissions are configured, but networking and host-port exposure may differ.

## Cleanup and keep

- Containers implement `Drop`; they are removed when they go out of scope.
- `TESTCONTAINERS_COMMAND=keep` keeps containers for inspection.
- There is no Ryuk/reaper in the Rust crate. Enable the `watchdog` feature to remove containers when the test process receives Ctrl+C or `kill`.
- The `reusable-containers` feature keeps containers across runs; it is incompatible with `host-port-exposure`.
- `with_reuse(ReuseDirective::Always)` requires `reusable-containers` and is for local iteration, not isolation-sensitive CI.

## Configuration variables

| Variable | Effect |
| --- | --- |
| `DOCKER_HOST` | Docker daemon socket/URL |
| `DOCKER_CONFIG` | Directory containing the Docker `config.json` |
| `DOCKER_AUTH_CONFIG` | JSON registry credentials for private images |
| `TESTCONTAINERS_COMMAND` | `keep` to retain containers for debugging |

There is no `TESTCONTAINERS_RYUK_DISABLED` behavior because the crate has no Ryuk sidecar. For crash/signal cleanup, enable the `watchdog` feature; otherwise containers are removed only by `Drop`.

## Debugging

1. Run the failing test with `--nocapture` to see stdout/stderr.
2. Read the container's streams:

```rust
let stdout = container.stdout(true);
let stderr = container.stderr(false);
std::io::copy(&mut stdout, &mut std::io::stdout())?;
```

3. Execute a diagnostic command:

```rust
let mut exec = container.exec(ExecCommand::new(["sh", "-c", "env | sort"])).await?;
let output = exec.stdout_to_vec().await?;
```

4. Set `TESTCONTAINERS_COMMAND=keep` and inspect with `docker logs`/`docker inspect`.
5. Check the wait condition and startup timeout.
6. Check the container port argument: `get_host_port_ipv4(8080.tcp())` expects the container port.
7. Check the architecture: an `amd64` image on an ARM runner may be slow under emulation.

## Common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| `SyncRunner` not found | `blocking` feature missing | Enable `blocking` on `testcontainers`/modules |
| Timeout waiting for a port | Service not ready or wrong port | Use the module default or a `WaitFor`; increase timeout |
| Connection refused | Wrong host/port | Use `get_host()` + `get_host_port_ipv4` |
| `WaitFor::http` not found | `http_wait_plain` feature missing | Enable the feature |
| Compose does not compile | Compose is async-only | Use `#[tokio::test]` and the `docker-compose` feature |
| Container exits immediately | Bad command/env/entrypoint | Read stdout/stderr; fix the image config |
| Containers leak | Kept via `TESTCONTAINERS_COMMAND`, or the process was killed before `Drop` | Unset keep; enable `watchdog`; let containers go out of scope |
| Host-port exposure fails | Port 22, host network, or reuse | Follow the feature constraints |

## Checklist

- [ ] CI has Docker and a realistic timeout.
- [ ] Required features are enabled in `[dev-dependencies]` (`blocking`, `http_wait_plain`, `docker-compose`).
- [ ] Features are explicit; `--all-features` is not used.
- [ ] Containers are dropped or kept intentionally; `watchdog` is enabled if the process may be killed.
- [ ] Logs/exec output are captured on failure.
- [ ] Image tags are pinned.
- [ ] No fixed host ports.
