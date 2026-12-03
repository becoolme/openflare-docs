---
title: Containers (experimental)
description: Run a digest-pinned container image behind a Durable Object, what a cell needs before it can run containers, why the feature is off by default, how to check a cell, and what "Cell lacks capabilities containers" means.
---

A Container worker pairs a Durable Object class with a container image. The Durable Object starts the container and forwards requests to a port inside it, the same way as Cloudflare Containers (`ctx.container.start()`, `getTcpPort(port).fetch()`).

:::caution[Experimental and off by default]
Containers run tenant images on the cell host. A cell runs them only after an operator turns the feature on for that cell. **A default one-click or all-in-one install does not turn it on.** Enable it with the installer flag `--enable-containers` (see [Enable containers on an all-in-one install](#enable-containers-on-an-all-in-one-install)); there is no console setting for it. On cells without it, the console hides the **Containers** menu and the **Container** template, and the API refuses Container workers.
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

Fix it by deploying to a cell that reports `containers`, by removing `[[containers]]` from the worker, or by [enabling containers](#enable-containers-on-an-all-in-one-install) on the cell.

### A worker that shows starter code instead of its template

In v0.8.4 and earlier, the control plane checked capabilities only when the template was deployed, after the worker had already been created. The console showed `Cell lacks capabilities: containers`, but the worker stayed behind with no version, and its editor showed the default "hello" `main.js` instead of the template. That code never used a container.

To clean up such a worker, delete it, or deploy your own code to it (this replaces the template that never deployed). Later releases show a banner on it, *The Container template has not been deployed, so this Worker has no version yet*, with a **Resume template** button that works once the cell reports `containers`.

## What a cell needs

This is the reference list of what "enabled" means. The all-in-one installer sets all of it up when you pass `--enable-containers` (next section); the list is here for operators running the runtime some other way.

1. **vrt-host configuration.** `of init --enable-containers --container-egress-interceptor-image <ref>@sha256:<digest>` renders these keys into `vrt-host.toml`:

   ```toml
   containerAgentDir = "/data/container-agent/sockets"
   containerAgentDescriptorDir = "/data/container-agent/descriptors"
   containerAgentSecretDir = "/data/container-agent/secrets"
   containerRegistryCredentialsFile = "/data/render-inputs/container-registry-credentials.json"
   containerAgentRegistryCredentialDir = "/data/container-agent/registry-credentials"
   containerEgressInterceptorImage = "registry.example.com/proxy@sha256:<64 hex>"
   ```

   The interceptor image must be pinned by digest. A tag is rejected. The two registry-credential keys are needed only if the cell should also report `containerRegistryCredentials` (private images); without them the cell runs images that can be pulled without credentials.
2. **The container agent.** `vrt-container-agent-supervisor` (shipped in the runtime image, and as its own `openflare-container-agent` image) is the only process that mounts `/var/run/docker.sock`. It needs `NET_ADMIN` in the host network namespace to manage per-tenant bridge firewall rules, and the same directories as vrt-host. It is started with `--policy-runtime runsc` and `--platform-allowed-digest` set to the interceptor's digest.
3. **gVisor (`runsc`)** installed as a Docker runtime on the host. `--policy-runtime runc --allow-runc-dev` is for development only.
4. **vrt-host on the host network.** The bridge-network topology used by the all-in-one stack cannot run containers.
5. **The capability bit.** `containers = true` in `cell-controller.toml`, so the cell reports `containers` to the control plane. Set it last, after everything above works. The control plane trusts this bit.

## Enable containers on an all-in-one install

From the first control-plane release after v0.8.4, the one-click installer can turn containers on for the built-in cell. It is opt-in, like git deploy: without `--enable-containers` the install is exactly what it was before. The same steps work for a new install and for one that is already running.

### Where the agent image comes from

The supervisor ships as its own image, `ghcr.io/becoolme/openflare-container-agent:<release tag>`. The release pipeline builds and publishes it with the other cell images, and its digest is listed in the release's `image-digests.txt`. You do not build or pull it yourself: when containers are enabled, Compose pulls it with the rest of the stack, and the installer records the digest it ran in `<config-root>/image-digests.txt`. Releases up to v0.8.4 have no such image, which is why the flag needs a later release.

### 1. Install gVisor on the host

The installer does not install the sandbox runtime for you. Install the `runsc` and `containerd-shim-runsc-v1` binaries by following the [gVisor install guide](https://gvisor.dev/docs/user_guide/install/), then register them with Docker:

```sh
sudo runsc install                # adds "runsc" to /etc/docker/daemon.json
sudo systemctl reload docker      # re-reads the runtimes without restarting containers
docker info --format '{{json .Runtimes}}'   # must list "runsc"
```

:::caution[Restarting Docker restarts the whole install]
Docker re-reads the `runtimes` setting on a reload (`SIGHUP`), so `systemctl reload docker` is enough. If you run `systemctl restart docker` instead, dockerd stops **every** container on the host, including the running OpenFlare stack, and brings them back afterwards (unless `live-restore` is on). On an install that is already serving traffic, the console, the API and all workers are down until the stack is healthy again. Prefer the reload, or do the restart in a maintenance window.
:::

### 2. Run the installer with `--enable-containers`

New install:

```sh
sudo bash install.sh --enable-containers
```

Existing install: add `--reconfigure`, so the installer reads the settings you already have instead of resetting the optional inputs (see [installer options](/docker/installer-options/)):

```sh
sudo bash install.sh --reconfigure --enable-containers
```

On an existing install the installer keeps every secret in `.env` (database password, signing keys, tokens) and only adds the container keys (`OPENFLARE_ENABLE_CONTAINERS`, `VRT_CONTAINER_*`, `VRT_DOCKER_SOCKET_GID`) and the `containers` entry in `COMPOSE_PROFILES`. Nothing is regenerated.

| Flag | Environment variable | Default | Meaning |
| --- | --- | --- | --- |
| `--enable-containers` / `--disable-containers` | `OPENFLARE_ENABLE_CONTAINERS` (`1`/`0`) | off | Turns the feature on or off. |
| `--container-interceptor-image REF` | `OPENFLARE_CONTAINER_INTERCEPTOR_IMAGE` | `cloudflare/proxy-everything@sha256:2ad982cd…` | The egress interceptor placed in front of every tenant container. Must be `name@sha256:<64 hex>`; a tag is rejected. The same digest is passed to vrt-host and to the agent's `--platform-allowed-digest`. |
| `--container-runtime RUNTIME` | `OPENFLARE_CONTAINER_RUNTIME` | `runsc` | The Docker runtime for tenant containers. `runsc` is the only production value. |
| `--container-allow-runc-dev` | `OPENFLARE_CONTAINER_ALLOW_RUNC_DEV=1` | off | **Development only.** Required together with `--container-runtime runc`, which runs tenant containers without a sandbox. Any other runtime (for example `kata`) is refused. |

The choices are saved in `.env`. Later runs with `--reconfigure`, and the updater, read them back and keep applying the Containers overlay, so updates keep containers on.

### 3. The preflight

With containers enabled, the installer checks the host before it changes anything, and stops if a check fails:

| Error | Cause and fix |
| --- | --- |
| `E_CONTAINERS_INPUT` | A flag value is invalid: the interceptor image is not pinned by digest, `--container-runtime runc` was given without `--container-allow-runc-dev`, or the runtime is neither `runsc` nor `runc`. This check runs before any other. |
| `E_CONTAINERS_RUNTIME` | Docker is missing, or the chosen runtime is not registered. Install gVisor, run `runsc install` and reload Docker. |
| `E_CONTAINERS_DOCKER_SOCKET` | `/var/run/docker.sock` is missing or its group id cannot be read. Only the agent gets this socket, through that group. |
| `E_PORT_BUSY` | One of tcp/9090, 9091, 9493, 9494, 9495, 19543 or 18080 is already in use on the host. On a running install these ports live inside the cell's own network namespace, so a listener on the host is some other program. Stop it or move it. |
| `E_PREFLIGHT_FIREWALL` | ufw is active and does not let the Compose bridge reach the cell ingress. Run `ufw allow from 172.31.42.0/24 to any port 18080 proto tcp`, then re-run the installer. |

### 4. Downtime while the cell moves

Enabling (and disabling) recreates the cell containers: vrt-host, cell-controller and vrt-provider move between the bridge and the host network, and Redis, the cell SQL service, its follower and silo restart once with fixed addresses. The plane, the console and Postgres are not recreated.

While this happens, **worker traffic on this cell fails** (Traefik returns `502`/`503`), from the moment the old vrt-host stops until the new one has loaded its snapshot and started workerd. That is typically under a minute, and longer on a host with many workers or slow disks. The installer waits for the stack to be healthy before it finishes. Plan the switch for a quiet period.

### 5. Verify

The cell reports the capability once cell-controller has restarted with `containers = true`, usually within a minute:

```sh
curl -sS -H "$AUTH" $PLANE/api/v1/cells/local | jq '.data.capabilities.containers'
# true
```

(`$PLANE` and `$AUTH` as in the [management API](/guides/management-api/) guide; replace `local` with your cell id if you changed it.) Then the console shows the **Containers** menu, and you can create a worker from the **Container — Sandbox DO** template. Its first request pulls nginx and starts it under gVisor, which can take a while on a cold host. `docker ps` then shows a `workerd-…` container next to the stack.

### What changes on the host

Containers add a Compose overlay (`docker-compose.all-in-one.containers.yml`) and the `containers` profile on top of the normal stack:

- **vrt-host, cell-controller and vrt-provider move to the host network.** workerd reaches each tenant container's published port on `127.0.0.1`, so vrt-host cannot stay on the Compose bridge. Their internal ports (9090, 9091, 9493–9495, 19543) are bound on host loopback, and the cell ingress listens on `172.31.42.1:18080`, the gateway of the Compose bridge. Traefik reaches the cell through that address, and nothing on these ports is published on the public interface.
- **One new service, `vrt-container-agent`,** is the only container that mounts `/var/run/docker.sock` and the only one with `NET_ADMIN`. It runs on the host network so it can manage per-tenant bridge firewall rules, and it starts with `--policy-runtime runsc` (or `runc` only with the dev flag).
- **A small loopback forwarder, `vrt-ingress-loopback`,** keeps the local ingress address of the default stack (`127.0.0.1:8080`, set by `VRT_BIND` and `VRT_PORT`) working by forwarding it to `172.31.42.1:18080`. The `plane-loopback` helper of the default stack is removed: it made the plane reachable on `127.0.0.1:8787` inside the cell's network namespace, and on the host network the plane's own published `127.0.0.1:8787` already serves that address (so leave `PLANE_BIND` at `127.0.0.1`, or set it to `0.0.0.0`).
- **The cell's data-plane services on the Compose bridge (Redis, cell SQL, its follower, silo) get fixed addresses** (`172.31.42.241`–`.244`), so host-network services can reach them.
- **Only the `containers` capability is turned on.** The all-in-one cell does not set up registry credentials, so it does not report `containerRegistryCredentials`: container images must be pullable without credentials, and a worker whose image declares registry credentials is refused with `VRT_CELL_CAPABILITY_MISSING`. Instance types and `max_instances` come with `containers` and need nothing extra.

These trade-offs are the reason the feature is opt-in: the cell's control ports share the host's loopback, and the agent has root-equivalent access to Docker. Do not enable containers on a host that runs other workloads on those ports, or where you do not trust the cell operators with Docker.

### Turning it off (rollback)

```sh
sudo bash install.sh --reconfigure --disable-containers
```

This is the supported rollback. The installer:

1. drops `containers` from `COMPOSE_PROFILES` and stops adding the overlay, keeping every other setting and secret;
2. removes the `vrt-container-agent` and `vrt-ingress-loopback` containers (Compose would otherwise leave them running, since their profile is no longer active);
3. runs `docker compose up -d`, which re-runs cell-init, recreates vrt-host, cell-controller and vrt-provider back on the bridge network and starts `plane-loopback` again, with the same short worker outage as enabling.

cell-init re-renders `cell-controller.toml` without `containers = true`, so the cell stops reporting the capability. Check it with the same `curl` as above: it prints `false` or `null`.

**What happens to Container workers that are already deployed.** Nothing is deleted:

- New Container deploys and version uploads with `[[containers]]` to this cell are refused with `VRT_CELL_CAPABILITY_MISSING`.
- Workers that already have a Container version keep it, but vrt-host fails closed: it refuses to build the workerd config for any team that has a Container worker, because the container runtime settings are gone. **Every worker of that team on this cell stops serving**, not only the Container worker. Delete or redeploy those Container workers without containers, or turn containers back on, before you roll back on a cell with Container tenants.
- Tenant containers that were running when you disabled the feature (names starting `workerd-`) are left in place. The installer prints a warning with their count. Remove them once you no longer need them:

  ```sh
  docker ps -aq --filter name=^workerd- | xargs -r docker rm -f
  ```

To get a clean state, delete those workers, or redeploy them without `[[containers]]`, before you disable the feature. Re-enabling later brings the existing workers back to working order without a redeploy.

Downgrading to a release that does not have the Containers overlay while the feature is on fails closed. The installer stops with `E_COMPOSE_CONFIG` before it starts anything, and the updater refuses the update in its preflight, before it checks out the release. Disable containers first.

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
