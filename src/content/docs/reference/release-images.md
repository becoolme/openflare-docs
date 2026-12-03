---
title: Release images
description: The nine OpenFlare release images, their registry and tag scheme, the digest record and release assets, how stable and prerelease tags differ, and how to pin and verify them.
---

OpenFlare is distributed as a **release train**: one git tag `vX.Y.Z` produces one matching tag on every release image, and the platform only supports running images from a single train. This page describes the images, how they are published, and how to pin and verify them.

## The nine images

| Image | Role |
|---|---|
| `openflare-plane` | Control plane (management API, cell channel). Also carries the cell bootstrap tooling used by `cell-init` |
| `openflare-console` | Web console |
| `openflare-updater` | Optional updater sidecar for in-panel upgrades |
| `openflare-git-runner` | Optional git-push deploy runner |
| `openflare-git-builder` | Ephemeral builder container for git-push deploy |
| `openflare-host` | Cell runtime that hosts the worker processes |
| `openflare-cell-controller` | Cell controller (fetches, verifies and applies signed desired state, pushes reports) |
| `openflare-provider` | Binding provider for KV, R2, queues and Postgres access |
| `openflare-sql` | D1 data-plane service |

Third-party images (Postgres, Redis, Traefik and Silo) are not part of the train, and have their own pinned versions in the Compose file. Upgrades never change them blindly.

## Registry and tags

| Setting | Default | Meaning |
|---|---|---|
| `OPENFLARE_REGISTRY` | `ghcr.io/becoolme` | Registry and repository prefix |
| `OPENFLARE_IMAGE_TAG` | the release tag named in the Compose file of the checkout (for example `v0.8.0-rc.3`); the installer and updater pin it in the env file | Tag applied to every train image |

Full image name: `<OPENFLARE_REGISTRY>/<image>:<OPENFLARE_IMAGE_TAG>`, for example `ghcr.io/becoolme/openflare-plane:v0.8.0-rc.3`.

Rules:

- Tags are the exact release tag, such as `v0.8.0` or `v0.8.0-rc.3`. There is no `latest` or other moving tag.
- Images are built for **linux/amd64** only. An arm64 build requires a separate pipeline, and the workflow refuses to publish any other platform.
- Release images are public on the GitHub Container Registry, which the updater's anonymous update check depends on.

## Release workflow behavior

Pushing a `v*` tag runs the `Release images` workflow, which:

1. Reads the pinned contract revision (`OPENFLARE_CONTRACT_REV`) and builds the four cell images (`host`, `provider`, `sql`, `cell-controller`) from exactly that upstream revision, never from a moving branch. This keeps the images consistent with the wire contract that the control plane vendors.
2. Builds and pushes `plane`, `console`, `updater`, `git-builder` and `git-runner`.
3. Records the digest of each image from its own build metadata and refuses to continue unless exactly nine digests were recorded.
4. For stable tags only, runs a second job that publishes the release assets after all images exist.

A manual dispatch of the workflow can set a different registry, tag or pinned builder images. Dispatched builds into a custom registry never publish release assets, because the installer and updater contract is defined against the canonical train.

## Stable versus prerelease

| | Stable | Prerelease |
|---|---|---|
| Tag shape | strictly `vMAJOR.MINOR.PATCH` (no suffix, no leading zeros) | anything else, for example `v0.8.0-rc.3` |
| Images published | all nine | all nine |
| Release assets (`install.sh` and friends) | published | **not** published |
| Offered by the in-panel update check | yes | no |
| Installable by the updater | yes (if pinned to a stable tag) | no. The updater refuses a prerelease pin |

Release candidates exist to prove the supply chain and installer on real infrastructure before a stable version. Run them if you want to test, and upgrade between them by hand. See [Upgrades](/operations/upgrades/#manual-upgrade).

## Release assets

Each stable release publishes three assets on its GitHub release page:

| Asset | Purpose |
|---|---|
| `install.sh` | Self-contained one-click installer for exactly this tag. It embeds the tag as `OPENFLARE_INSTALLER_RELEASE_TAG` |
| `install.sh.sha256` | Checksum of `install.sh` |
| `image-digests.txt` | Digests of the nine images, recorded from the build that produced them |

Verify and run the installer:

```bash
sha256sum -c install.sh.sha256
bash install.sh   # run as root; the installer requires it
```

:::caution
The checksum detects corruption and a mismatch between assets. It is a transport integrity check on first use, **not** a supply-chain signature. If both files come from the same compromised source, they match. See [One-click install](/docker/one-click-install/) for the full install flow.
:::

## The digest record

`image-digests.txt` starts with comment lines naming the tag, the platform (`linux/amd64`) and the registry, then lists one line per image in the form `<registry>/<image>@sha256:<digest>`. The digests come from the build's own metadata and are never re-resolved from mutable tags after the push.

The installer also records the digests it actually pulled on your host, at `/var/lib/openflare/image-digests.txt` (mode 0644).

### Verify what you run

Compare the digests of the images on your host with the published record:

```bash
# Digests pulled on this host
cat /var/lib/openflare/image-digests.txt

# Digests of local images
docker image ls --digests --format '{{.Repository}}:{{.Tag}} {{.Digest}}' | grep openflare-

# Published record for the same tag (stable releases only)
curl -fsSL https://github.com/<owner>/<repo>/releases/download/<tag>/image-digests.txt
```

Replace the release URL with the one from the GitHub release page of the project. Each repository line in both files should show the same `sha256:` value. A mismatch means the tag now points at different content than the build recorded, so do not run those images.

## Pinning

To keep an install on an exact release:

- Leave `OPENFLARE_IMAGE_TAG` set to the exact tag in `/var/lib/openflare/.env`. The updater and the installer both write only this key when the version changes.
- Keep `/opt/openflare` checked out at the same tag, because the compose file, templates and required-configuration manifest are versioned together.
- To pin a train by digest for your own tooling, use the entries from `image-digests.txt`. The in-panel updater, however, requires stable tag references and refuses a digest-pinned deployment, because it needs a version it can roll back to.
- Never mix tags from different releases.

The default registry must stay `ghcr.io/becoolme` if you want the in-panel updater to work. A custom registry or mirror is supported only for manual upgrades. See [Configuration](/docker/configuration/) for the env keys.

## Cell images and the contract revision

The four cell images are built from one pinned upstream runtime revision, `OPENFLARE_CONTRACT_REV`. The control plane vendors the matching wire contract. The plane, console and updater images carry the revision as a build argument. This is what makes a whole-train upgrade safe and a partial upgrade invalid. See [Compatibility](/reference/compatibility/).

## Related

- [Upgrades](/operations/upgrades/)
- [Services and ports](/docker/services-and-ports/)
- [Troubleshooting](/operations/troubleshooting/)
