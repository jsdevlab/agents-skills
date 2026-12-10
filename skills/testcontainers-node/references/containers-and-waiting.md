# Generic containers and wait strategies

Use `GenericContainer` when a module does not fit. You control the image, ports, environment, files, command, and readiness.

## Contents

- [Starting a container](#starting-a-container)
- [Building an image](#building-an-image)
- [Common options](#common-options)
- [Ports and endpoints](#ports-and-endpoints)
- [Files and commands](#files-and-commands)
- [Wait strategies](#wait-strategies)
- [Exec and logs](#exec-and-logs)
- [Stopping and cleanup](#stopping-and-cleanup)
- [Checklist](#checklist)

## Starting a container

```ts
import { GenericContainer, StartedTestContainer, Wait } from "testcontainers";

const container: StartedTestContainer = await new GenericContainer("nginx:1.27-alpine")
  .withExposedPorts(80)
  .withWaitStrategy(Wait.forListeningPorts())
  .start();
```

`start()` returns a `StartedTestContainer`. You must stop it.

## Building an image

```ts
import { GenericContainer, PullPolicy, Wait } from "testcontainers";

const image = await GenericContainer.fromDockerfile("./")
  .withBuildkit()
  .withBuildArgs({ APP_ENV: "test" })
  .withPullPolicy(PullPolicy.alwaysPull())
  .build("myapp:test", { deleteOnExit: false });

const container = await image
  .withExposedPorts(8080)
  .withWaitStrategy(Wait.forHttp("/health", 8080))
  .start();
```

- `fromDockerfile(context, dockerfile?)` builds from a context directory; `build(name?, { deleteOnExit })` returns a `GenericContainer`.
- `withBuildkit`, `withBuildArgs`, `withTarget`, `withCache(false)`, and `withPlatform` control the build.
- `PullPolicy.neverPull()` throws for Dockerfile builds; the build API cannot forbid base-image pulls.
- Built images are deleted on exit by default.

## Common options

```ts
new GenericContainer("alpine:3.20")
  .withExposedPorts(80, "443/tcp")
  .withEnvironment({ APP_ENV: "test" })
  .withCommand(["sh", "-c", "sleep infinity"])
  .withEntrypoint(["/bin/sh"])
  .withWorkingDir("/app")
  .withLabels({ suite: "integration" })
  .withPlatform("linux/arm64")
  .withHealthCheck({
    test: ["CMD-SHELL", "curl -f http://localhost/ || exit 1"],
    interval: 1000,
    timeout: 3000,
    retries: 5,
    startPeriod: 1000,
  })
  .withStartupTimeout(120_000)
  .withLogConsumer((stream) => stream.on("data", console.log));
```

- `withEnvironment` merges across calls; setting a key again replaces it.
- `withBindMounts` is not recommended: bind mounts do not work with remote Docker or Docker-in-Docker. Use `withCopyFilesToContainer` or `withCopyContentToContainer` instead.
- `withName` is not recommended; use network aliases for communication and let Testcontainers generate the name.
- `withReuse()` reuses a container with the same configuration; useful for local iteration.

## Ports and endpoints

```ts
const container = await new GenericContainer("nginx:1.27-alpine")
  .withExposedPorts(80)
  .start();

const host = container.getHost();
const port = container.getMappedPort(80);
const firstPort = container.getFirstMappedPort();
const url = `http://${host}:${port}`;
```

- Expose the container port; Testcontainers maps it to a random free host port.
- Use `getMappedPort`; never hardcode `8080` or rely on the container port being the host port.
- `getFirstMappedPort()` is a convenience when exactly one port is exposed.
- For UDP, use `withExposedPorts({ container: 53, protocol: "udp" })` and `getMappedPort(53, "udp")`.

## Files and commands

```ts
const container = await new GenericContainer("myapp:latest")
  .withCopyFilesToContainer([{ source: "./config.yml", target: "/app/config.yml" }])
  .withCopyContentToContainer([{ content: "hello", target: "/app/hello.txt" }])
  .withCopyDirectoriesToContainer([{ source: "./fixtures", target: "/app/fixtures" }])
  .start();
```

Files can also be copied after start with `copyFilesToContainer`, `copyContentToContainer`, and `copyArchiveToContainer`. Use `copyArchiveFromContainer` to read a tar stream from a started or stopped container.

## Wait strategies

```ts
Wait.forListeningPorts();
Wait.forLogMessage("Ready to accept connections");
Wait.forLogMessage(/Listening on port \d+/);
Wait.forLogMessage("ready", 2); // occurrence count
Wait.forHealthCheck();
Wait.forHttp("/health", 8080);
Wait.forHttp("/health", 8080).forStatusCode(201);
Wait.forHttp("/health", 8080).forResponsePredicate((body) => body === "OK");
Wait.forSuccessfulCommand("stat /tmp/app.lock");
Wait.forOneShotStartup();
Wait.forAll([Wait.forListeningPorts(), Wait.forLogMessage("ready")]);
```

- Default: if the image defines a health check, wait for it; otherwise wait up to 60 seconds for mapped ports.
- `withStartupTimeout(ms)` changes the timeout; `Wait.forAll(...).withDeadline(ms)` sets an overall deadline.
- `forHttp` supports custom method, headers, basic credentials, TLS, and read timeout.
- `forOneShotStartup` waits for a short-lived container to exit with code 0.
- Do not use `setTimeout`/`sleep` for readiness.

## Exec and logs

```ts
const { output, stdout, stderr, exitCode } = await container.exec(["echo", "hello"]);
const { output: asUser } = await container.exec(["id"], { user: "1000:1000", workingDir: "/app" });

(await container.logs())
  .on("data", (line) => console.log(line))
  .on("err", (line) => console.error(line))
  .on("end", () => console.log("closed"));
```

Attach `withLogConsumer` before `start()` when a startup failure needs diagnosis.

## Stopping and cleanup

```ts
await container.stop();                    // stop and remove
await container.stop({ timeout: 10_000 }); // wait for stop
await container.stop({ remove: false });   // keep for inspection
await container.stop({ removeVolumes: false });
await container.restart();
```

- Always stop containers in `afterAll`/fixture teardown, or use `await using` (TypeScript 5.2+).
- `withAutoRemove(false)` keeps a stopped container; remove it yourself.
- `withAutoCleanup(false)` disables Ryuk cleanup for this container only; explicit `stop()` still works.
- Volumes are removed on stop by default; use `removeVolumes: false` to keep them.

## Checklist

- [ ] Every container is stopped in teardown or by `await using`.
- [ ] Every exposed port has a wait strategy or module default.
- [ ] Host ports are obtained with `getMappedPort`/`getFirstMappedPort`.
- [ ] No `setTimeout` is used for readiness.
- [ ] Bind mounts are avoided in favor of copied files.
- [ ] Logs are captured on failure.
