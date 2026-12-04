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
sudo runsc install -- --network=host   # adds runsc, with host networking, to /etc/docker/daemon.json
sudo systemctl reload docker           # re-reads the runtimes without restarting containers
docker info --format '{{json .Runtimes}}'
```

The Docker runtime entry must include `--network=host` in `runtimeArgs`. Containers publish their sidecar on host loopback and workerd dials that address; a default `runsc` registration without host networking passes some superficial checks but cannot serve the container correctly. Verify the shape, not only the presence of the `runsc` key:

```sh
docker info --format '{{json .Runtimes}}' | grep -o '"runsc"[^}]*'
# ... "runsc" ... "runtimeArgs":["--network=host"] ...

docker run --rm --runtime=runsc hello-world
```

On a minimal Debian/Ubuntu host the gVisor tarball also needs `bzip2` before installation (`apt-get install -y bzip2`). Use the gVisor guide for the current download and checksum commands.

:::caution[Restarting Docker restarts the whole install]
Docker re-reads the `runtimes` setting on a reload (`SIGHUP`), so `systemctl reload docker` is enough. If you run `systemctl restart docker` instead, dockerd stops **every** container on the host, including the running OpenFlare stack, and brings them back afterwards (unless `live-restore` is on). On an install that is already serving traffic, the console, the API and all workers are down until the stack is healthy again. Prefer the reload, or do the restart in a maintenance window.
:::

### 2. Run the installer with `--enable-containers`

New install:

```sh
sudo bash install.sh --enable-containers
```

Existing install: add `--reconfigure`, so the installer reads the settings you already have instead of resetting the optional inputs (see [installer options](/docker/installer-options/)). Use an installer whose `--release-tag` exactly matches the running install; reconfigure is a same-version repair path, not an upgrade or downgrade path:

```sh
VERSION=$(sudo awk -F= '/^OPENFLARE_IMAGE_TAG=/{print $2; exit}' /var/lib/openflare/.env)
curl -fLO "https://github.com/becoolme/openflare-control/releases/download/${VERSION}/install.sh"
curl -fLO "https://github.com/becoolme/openflare-control/releases/download/${VERSION}/install.sh.sha256"
sha256sum -c install.sh.sha256

sudo bash ./install.sh \
  --release-tag "$VERSION" \
  --reconfigure \
  --enable-containers
```

Back up the config root first. Reconfigure atomically rewrites the whole `.env`; it is not an in-place append:

```sh
sudo cp -a /var/lib/openflare \
  /root/openflare-config-backup-before-containers-$(date -u +%Y%m%dT%H%M%SZ)
```

On an existing install the installer keeps every secret in `.env` (database password, signing keys, tokens) and only adds the container keys (`OPENFLARE_ENABLE_CONTAINERS`, `VRT_CONTAINER_*`, `VRT_DOCKER_SOCKET_GID`) and the `containers` entry in `COMPOSE_PROFILES`. Nothing is regenerated. With an install that already uses the updater and git deploy, a typical resulting value is `COMPOSE_PROFILES=tls,update,gitdeploy,containers`.

| Flag | Environment variable | Default | Meaning |
| --- | --- | --- | --- |
| `--enable-containers` / `--disable-containers` | `OPENFLARE_ENABLE_CONTAINERS` (`1`/`0`) | off | Turns the feature on or off. |
| `--container-interceptor-image REF` | `OPENFLARE_CONTAINER_INTERCEPTOR_IMAGE` | `cloudflare/proxy-everything@sha256:2ad982cd…` | The egress interceptor placed in front of every tenant container. Must be `name@sha256:<64 hex>`; a tag is rejected. The same digest is passed to vrt-host and to the agent's `--platform-allowed-digest`. |
| `--container-runtime RUNTIME` | `OPENFLARE_CONTAINER_RUNTIME` | `runsc` | The Docker runtime for tenant containers. `runsc` is the only production value. |
| `--container-allow-runc-dev` | `OPENFLARE_CONTAINER_ALLOW_RUNC_DEV=1` | off | **Development only.** Required together with `--container-runtime runc`, which runs tenant containers without a sandbox. Any other runtime (for example `kata`) is refused. |

The choices are saved in `.env`. Later runs with `--reconfigure`, and the updater, read them back and keep applying the Containers overlay, so updates keep containers on.


### Existing-install contract checks

The reconfigure path is deliberately fail-closed. These are the checks most often hit on a real existing install:

| Error | What it means | Safe handling |
| --- | --- | --- |
| `E_ENV_FILE ... contains unknown key` | The installer is about to rewrite the whole `.env` and does not know how to preserve an active key. Compose recognizing a variable is not enough; the installer contract must know it too. Fixed installer releases support `OPENFLARE_REGISTRY`, `OPENFLARE_UPDATER_URL`, `GIT_RUNNER_ID`, and `GIT_RUNNER_COMMIT_STATUS` with validation and reconfigure/legacy migration preservation. | Do not delete keys blindly. Inspect git history/compose defaults, back up `.env`, and remove a key only when it is a redundant default. Otherwise stop and use a fixed installer release or extend the installer contract first. |
| `E_LEGACY_ENV` | A legacy checkout env such as `/opt/openflare/.env` still exists and contains keys the migration contract cannot import. Even when `/var/lib/openflare/.env` is the active file, the legacy file is validated on every run. | Treat it as migration evidence, not as automatically disposable. Confirm the active env is complete, archive the legacy file outside the checkout if it is only leftover state, and keep the archive. |
| `E_GITDEPLOY_INPUT ... PRIVATE_KEY_PATH is required` | Git deploy needs its two file-backed secrets. In v0.9.0 the reconfigure path did not automatically reuse the installer-managed copies, even though `.env` already pointed at them. | On v0.9.0, pass the existing managed copies explicitly: `--github-app-private-key-path /var/lib/openflare/secrets/github_app_private_key --github-webhook-secret-path /var/lib/openflare/secrets/github_webhook_secret`. Do not rotate the bytes; `E_SECRET_ROTATION` means stop and reconcile manually. |
| `E_CLOUDFLARE_PERMISSION ... SSL and Certificates Read` | The configured Cloudflare zone token cannot read Universal SSL/certificate settings. `--skip-dns-check` skips only DNS probes; it does not skip this zone/SSL validation. | Preferred: add the missing Cloudflare token permission. Fixed installer releases also provide the explicit operator attestation `--skip-cloudflare-ssl-check` for same-version reconfigure/recovery; it still performs zone/DNS reconciliation and edge-mode derivation, but skips only the Universal SSL/certificate-pack/Full(strict) API reads and logs `CLOUDFLARE_SSL_CHECK_SKIPPED`. Do not use it to hide an unknown SSL state. |
| `E_COMPOSE_CONFIG ... unresolved placeholder` for `$${VRT_CONTAINER_INTERCEPTOR_IMAGE##*@}` | This is a v0.9.0 installer validation bug: `$${...}` is Compose's escaped literal dollar for the container shell, not an unresolved Compose variable. | Use a fixed installer release. Do not edit the rendered compose file or remove the digest extraction expression. |

A real v0.9.0 validation on an existing all-in-one install with updater and git deploy hit all of the above before containers could be enabled. The underlying Containers runtime was then verified with a clearly marked validation copy of the installer; that is evidence that the overlay works, but not proof that the v0.9.0 release installer is bug-free. Treat the installer fixes as required release follow-up, not as optional documentation noise.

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

(`$PLANE` and `$AUTH` as in the [management API](/guides/management-api/) guide; replace `local` with your cell id if you changed it.) Then the console shows the **Containers** menu, and you can create a worker from the **Container — Sandbox DO** template. Its first request pulls nginx and starts it under gVisor, which can take a while on a cold host. `docker ps` then shows `workerd-vrt-…` containers next to the stack.

The strongest verification is the release's `scripts/e2e-all-in-one-containers.mjs`. It checks the isolation boundary, waits for the capability, creates a throwaway team/worker from the Container template, requires nginx's exact JSON body through the cell ingress, checks the tenant/proxy runtime split, and exercises `/destroy`. It needs Node.js, the Docker CLI with the Compose plugin, access to the Docker socket, and `PLANE_ADMIN_TOKEN`. On a host that only has Node inside the published images, run it from the git-runner image with the host Compose plugin and env file bind-mounted read-only; do not install extra tooling permanently just for the test. As root on the all-in-one host:

```sh
cd /opt/openflare
VERSION=$(awk -F= '/^OPENFLARE_IMAGE_TAG=/{print $2; exit}' /var/lib/openflare/.env)
export PLANE_ADMIN_TOKEN=$(awk -F= '/^PLANE_ADMIN_TOKEN=/{print $2; exit}' /var/lib/openflare/.env)

mkdir -p /root/compose-plugin-harness
cp /usr/libexec/docker/cli-plugins/docker-compose /root/compose-plugin-harness/docker-compose
chmod 0755 /root/compose-plugin-harness/docker-compose

docker run --rm --network host \
  -e PLANE_ADMIN_TOKEN \
  -e COMPOSE_ENV_FILES=/run/secrets/openflare.env \
  -v /var/lib/openflare/.env:/run/secrets/openflare.env:ro \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /root/compose-plugin-harness:/root/.docker/cli-plugins:ro \
  -v /opt/openflare:/opt/openflare \
  -w /opt/openflare \
  --entrypoint node \
  "ghcr.io/becoolme/openflare-git-runner:${VERSION}" \
  scripts/e2e-all-in-one-containers.mjs
```

A passing run ends with:

```text
ok isolation: NET_ADMIN is limited to vrt-container-agent; docker.sock is limited to approved control services
ok capability: cell local reports containers
ok deploy: … applied at revision …
ok container: nginx answered through the cell ingress
ok runtime: tenant app containers use the sandbox runtime; pinned platform proxies use runc
ok destroy: container stopped on request
containers e2e passed
```

Delete the throwaway `ctr-*` worker and team afterwards. Also probe an existing worker and the console externally; enabling containers recreates the cell and the post-check passing once is not proof that old tenants still serve.

### What changes on the host

Containers add a Compose overlay (`docker-compose.all-in-one.containers.yml`) and the `containers` profile on top of the normal stack:

- **vrt-host, cell-controller and vrt-provider move to the host network.** workerd reaches each tenant container's published port on `127.0.0.1`, so vrt-host cannot stay on the Compose bridge. Their internal ports (9090, 9091, 9493–9495, 19543) are bound on host loopback, and the cell ingress listens on `172.31.42.1:18080`, the gateway of the Compose bridge. Traefik reaches the cell through that address, and nothing on these ports is published on the public interface.
- **One new service, `vrt-container-agent`,** is the only container with `NET_ADMIN` and the only cell data-plane service that mounts `/var/run/docker.sock`. It runs on the host network so it can manage per-tenant bridge firewall rules, and it starts with `--policy-runtime runsc` (or `runc` only with the dev flag). Existing control-plane roles are a separate trust boundary: when their profiles are enabled, `git-runner` mounts the Docker socket to build images and `updater` mounts it to reconcile Compose. Neither has `NET_ADMIN`.
- **A small loopback forwarder, `vrt-ingress-loopback`,** keeps the local ingress address of the default stack (`127.0.0.1:8080`, set by `VRT_BIND` and `VRT_PORT`) working by forwarding it to `172.31.42.1:18080`. The `plane-loopback` helper of the default stack is removed: it made the plane reachable on `127.0.0.1:8787` inside the cell's network namespace, and on the host network the plane's own published `127.0.0.1:8787` already serves that address (so leave `PLANE_BIND` at `127.0.0.1`, or set it to `0.0.0.0`).
- **The cell's data-plane services on the Compose bridge (Redis, cell SQL, its follower, silo) get fixed addresses** (`172.31.42.241`–`.244`), so host-network services can reach them.
- **Only the `containers` capability is turned on.** The all-in-one cell does not set up registry credentials, so it does not report `containerRegistryCredentials`: container images must be pullable without credentials, and a worker whose image declares registry credentials is refused with `VRT_CELL_CAPABILITY_MISSING`. Instance types and `max_instances` come with `containers` and need nothing extra.

These trade-offs are the reason the feature is opt-in: the cell's control ports share the host's loopback, and the agent has root-equivalent access to Docker. Do not enable containers on a host that runs other workloads on those ports, or where you do not trust the cell operators with Docker.


### Runtime split: tenant app versus platform proxy

The Docker runtime requirement is precise:

- tenant application containers must use the configured sandbox runtime, normally `runsc`;
- the exact-digest platform egress proxy (`-proxy`) deliberately uses `runc`, because the current interceptor manipulates rtnetlink/netfilter in its network namespace and gVisor does not implement those host-netlink operations.

This is not a loophole a tenant can use: the policy rewrites runtime itself and grants the host-runtime exception only to the exact pinned platform image digest in the exact workerd sidecar shape. A tenant image mimicking that shape still gets `runsc`. A correct verification therefore checks both halves rather than asserting that every `workerd-vrt-*` container uses one runtime.

### Turning it off (rollback)

```sh
sudo bash install.sh --reconfigure --disable-containers
```

This is the supported rollback. Fixed installer releases first query the plane's active container declaration projection. If any active worker version still declares containers, or the plane cannot answer, the installer refuses before rewriting `.env`. The only bypass is the explicit disaster-recovery flag `--disable-containers-with-active-workers`, which accepts the team-wide outage risk and is intended for cases where the plane itself is already broken.

The installer:

1. drops `containers` from `COMPOSE_PROFILES` and stops adding the overlay, keeping every other setting and secret;
2. removes the `vrt-container-agent` and `vrt-ingress-loopback` containers (Compose would otherwise leave them running, since their profile is no longer active);
3. runs `docker compose up -d`, which re-runs cell-init, recreates vrt-host, cell-controller and vrt-provider back on the bridge network and starts `plane-loopback` again, with the same short worker outage as enabling.

cell-init re-renders `cell-controller.toml` without `containers = true`, so the cell stops reporting the capability. Check it with the same `curl` as above: it prints `false` or `null`.

**What happens to Container workers that are already deployed.** Nothing is deleted:

- New Container deploys and version uploads with `[[containers]]` to this cell are refused with `VRT_CELL_CAPABILITY_MISSING`.
- Workers that already have a Container version keep it, but vrt-host fails closed: it refuses to build the workerd config for any team that has a Container worker, because the container runtime settings are gone. **Every worker of that team on this cell stops serving**, not only the Container worker. Calling the worker's `/destroy` route is not enough: it destroys the container instance, but the active worker version and its `[[containers]]` declaration remain. Delete the worker, or redeploy/activate a version without containers, or turn containers back on before you roll back on a cell with Container tenants.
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
