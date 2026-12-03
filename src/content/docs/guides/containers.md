---
title: Containers (experimental)
description: Run a digest-pinned container image behind a Durable Object, what a cell needs before it can run containers, why the feature is off by default, how to check a cell, and what "Cell lacks capabilities containers" means.
---

A Container worker pairs a Durable Object class with a container image. The Durable Object starts the container and forwards requests to a port inside it, the same way as Cloudflare Containers (`ctx.container.start()`, `getTcpPort(port).fetch()`).

:::caution[Experimental and off by default]
Containers run tenant images on the cell host. A cell runs them only after an operator turns the feature on for that cell. **The one-click install and the all-in-one Compose stack do not turn it on, and there is no console or installer setting for it yet.** On those cells the console hides the **Containers** menu and the **Container** template, and the API refuses Container workers.
:::

## Why it is off by default

A worker runs inside workerd's V8 isolates. A container is a real process on the host, so the cell needs more before it can run one safely:

- **Docker socket access**, given only to a dedicated agent. workerd and vrt-host never see the real socket. They get a per-tenant socket from the agent instead.
- **A sandboxed runtime.** Production cells must use gVisor (`runsc`). Plain `runc` is allowed only in development, with an explicit acknowledgement flag.
- **An egress interceptor** in front of every container, pinned by image digest.
- **Host networking for vrt-host**, because workerd reaches the container's published port on `127.0.0.1`.

If any of these is missing, a deploy that declares containers would produce a worker that cannot start its container. OpenFlare fails closed instead: a cell reports the `containers` capability only when its operator has enabled it, and the control plane refuses Container workers on every other cell.

## Check whether a cell can run containers

Each cell reports its capabilities to the control plane. List them with the [management API](/guides/management-api/) (`$PLANE` and `$AUTH` as set up there):

```sh
curl -sS -H "$AUTH" $PLANE/api/v1/cells | jq '.data.cells[] | {cellId, capabilities}'
```

A cell can run Container workers only if `capabilities.containers` is `true`. A cell that has not reported capabilities yet (`null`) is not checked.

## What you see on a cell without containers

| Where | What happens |
| --- | --- |
| Console, side nav | The **Containers** menu is hidden. It appears only when the selected cell reports `containers: true`. |
| Console, **Create worker** | The **Container — Sandbox DO** template is hidden. Templates that need other missing capabilities (`cron`, `kv`, `d1`) stay visible but disabled, reading `Cell <cell> lacks <capability>`. |
| API, `POST /api/v1/cells/:cell/workers` with the `container` template | `409 VRT_CELL_CAPABILITY_MISSING`, `Cell lacks capabilities: containers`. No worker is created. |
| `of deploy` or a version upload with `[[containers]]` | `409 VRT_CELL_CAPABILITY_MISSING`. The active version does not change. |

:::note
The console and create-worker rows describe control-plane releases after v0.8.4. In v0.8.4 and earlier the menu and template are always shown, and the create call returns the error only after the worker has been created (see the next section).
:::

Fix it by deploying to a cell that reports `containers`, or by removing `[[containers]]` from the worker. Enabling containers on an all-in-one install is not supported yet (see below).

### A worker that shows starter code instead of its template

In v0.8.4 and earlier, the control plane checked capabilities only when the template was deployed, after the worker had already been created. The console showed `Cell lacks capabilities: containers`, but the worker stayed behind with no version, and its editor showed the default "hello" `main.js` instead of the template. That code never used a container.

To clean up such a worker, delete it, or deploy your own code to it (this replaces the template that never deployed). Later releases show a banner on it, *The Container template has not been deployed, so this Worker has no version yet*, with a **Resume template** button that works once the cell reports `containers`.

## What a cell needs

This is the reference list of what "enabled" means. It is what the runtime's own acceptance tests set up. It is not yet packaged for the all-in-one stack.

1. **vrt-host configuration.** `of init --enable-containers --container-egress-interceptor-image <ref>@sha256:<digest>` renders these keys into `vrt-host.toml`:

   ```toml
   containerAgentDir = "/data/container-agent/sockets"
   containerAgentDescriptorDir = "/data/container-agent/descriptors"
   containerAgentSecretDir = "/data/container-agent/secrets"
   containerRegistryCredentialsFile = "/data/render-inputs/container-registry-credentials.json"
   containerAgentRegistryCredentialDir = "/data/container-agent/registry-credentials"
   containerEgressInterceptorImage = "registry.example.com/proxy@sha256:<64 hex>"
   ```

   The interceptor image must be pinned by digest. A tag is rejected.
2. **The container agent.** `vrt-container-agent-supervisor` (shipped in the runtime image) is the only process that mounts `/var/run/docker.sock`. It needs `NET_ADMIN` in the host network namespace to manage per-tenant bridge firewall rules, and the same directories as vrt-host. It is started with `--policy-runtime runsc` and `--platform-allowed-digest` set to the interceptor's digest.
3. **gVisor (`runsc`)** installed as a Docker runtime on the host. `--policy-runtime runc --allow-runc-dev` is for development only.
4. **vrt-host on the host network.** The bridge-network topology used by the all-in-one stack cannot run containers.
5. **The capability bit.** `containers = true` in `cell-controller.toml`, so the cell reports `containers` to the control plane. Set it last, after everything above works. The control plane trusts this bit.

## Try it locally (standalone runtime)

The runtime repository has a development overlay that sets up all of the above on one Docker host, using `runc`. It runs the standalone runtime (`of deploy` straight to the cell), not the control plane and console.

```sh
git clone https://github.com/becoolme/openflare
cd openflare
VRT_CONTAINER_INTERCEPTOR_IMAGE=registry.example.com/proxy@sha256:<64 hex> \
docker compose \
  -f deploy/standalone/docker-compose.yml \
  -f deploy/standalone/docker-compose.containers.yml \
  up --build
```

- `VRT_CONTAINER_INTERCEPTOR_IMAGE` is required and must be digest-pinned.
- On Linux, set `VRT_DOCKER_SOCKET_GID` to the group id of the host's Docker socket. The default (`0`) matches Docker Desktop and OrbStack.
- Set `VRT_CONTAINER_RUNTIME=runsc` only on a host where gVisor is installed.
- The ingress listens directly on `VRT_PORT` (default `8080`) because vrt-host uses host networking.

`examples/standalone-container` in that repository is a working Container worker (digest-pinned nginx). `deploy/standalone/e2e-containers.sh` builds the stack, deploys it and checks it end to end.

## Worker configuration

OpenFlare accepts a strict subset of Cloudflare's `[[containers]]`:

```toml
name = "container-demo"
main = "main.js"
compatibility_date = "2026-04-01"

[durable_objects]
bindings = [{ name = "CONTAINER_ACTOR", class_name = "ContainerActor" }]

[[migrations]]
tag = "v1"
new_sqlite_classes = ["ContainerActor"]

[[containers]]
class_name = "ContainerActor"
image = "nginx@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae"
max_instances = 1
```

| Rule | Detail |
| --- | --- |
| Image | Must be a registry reference pinned by digest (`name@sha256:…`). Dockerfile paths and mutable tags are rejected. |
| Accepted keys | `class_name`, `image`, `images`, `max_instances`, `instance_type`, `scheduling_policy` (`default` or `durable_object`). |
| Rejected keys | `name`, `image_build_context`, `image_vars`, `rollout`, `constraints`, `ssh`, with `VRT_CONFIG_UNSUPPORTED_FIELD`. |
| Compatibility | `compatibility_date` `2026-04-01` or later (or the `containers_pid_namespace` flag). The older host-PID-namespace shape is rejected at deploy. |
| `max_instances` | Enforced per cell. Extra Durable Object actors are refused before their container reaches Docker. |
| Capability | The target cell must report `containers`, otherwise the deploy is refused with `VRT_CELL_CAPABILITY_MISSING`. |
