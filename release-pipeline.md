# Release pipeline

How a change in a component repository becomes a downloadable installer. Every hop starts the next repository's workflow
(`workflow_dispatch`, on the branch of the same release) with a short-lived token from the **orbylis-desktop-dispatch**
GitHub App. Release branches and who may publish are in [ADR 0065](adr/0065-release-branches-and-pipeline-keys.md).

```
orbylis-installer ─┐
orbylis-initial-setup ─┤ component-updated
                  ▼
 packages ── builds RPMs, pushes ghcr.io/orbylis/orbylis-repo ──┐ pantheon-repo-updated
                                                                        ▼
 os-image ── builds, signs, pushes ghcr.io/orbylis/os-image ──────┐ os-image-release
                                                                         ▼
 installer ── network-install ISO + QCOW2, SHA256SUMS, cosign signatures, GitHub Release ─┐ installer-release
                                                                               ▼
 website ── writes downloads.json, the /download page reads it
```

## Tests gate every release

Each repo's `.github/workflows/test.yml` is the same stub calling `orbylis/.github`'s `vala-test.yml`, which runs
`meson test` and checks coverage. Only when that passes on `main` or a release branch does its `release` job act on the
repo's `.github/release` file:

* `rpm`: it tags the commit `<version>-<N+1>` and starts `packages`, whose `scripts/follow-component-tag.sh` moves each
  spec to the newest green tag on the matching branch.
* `flatpak <app id>`: it starts `flatpak-remote`.

Whatever follows a branch by itself (`flatpak-remote` for our apps) takes the newest commit whose tests passed, never
a red one.

## Runs

| Sender → receiver | Inputs | Receiving workflow |
|---|---|---|
| every RPM repo, after its tests → `packages` | `repo` | `build-rpms.yml` |
| every Flatpak app repo, after its tests → `flatpak-remote` | `repo` | `pipeline.yml` |
| `packages` → `os-image` | `source` | `build-and-push.yml` |
| `os-image` → `installer` | `image`, `image_tag`, `image_digest` | `build-images.yml` |
| `installer` → `website` | `payload` (`version`, `image`, `image_digest`, `base_url`, `files[]`) | `update-downloads.yml` |
| `flatpak-remote` → `website` | none | `pages.yml` |

Senders only start runs after a successful build, never from pull requests. `os-image` also rebuilds nightly, as does
each supported release branch of `packages`, `os-image` and `flatpak-remote` (`nightly-releases.yml` on `main`).
Every os-image build first resolves the NVIDIA driver and kernel of the newest Universal Blue NVIDIA akmods image
(`os-image/nvidia/ci-select.sh`), so a new NVIDIA release is picked up by the next nightly run; while their akmods trail
Fedora's newest kernel the kernel is held back and reported as an issue (ADR 0014). The installer ISO uses the kernel of the image it is built from.

Some third-party RPMs follow their upstream's releases by themselves: every `packages/specs/orbylis-*/UPSTREAM` file names a
GitHub repository, and `packages/.github/workflows/follow-upstream.yml` checks it daily (now: zypak and git-credential-manager).

## The GitHub App and the keys

* **orbylis-desktop-dispatch**, owned by the `orbylis` organization. It needs only Actions (write) and Metadata (read).
* `ORBYLIS_APP_ID` and `ORBYLIS_APP_PRIVATE_KEY` are organization secrets. To rotate: generate a new private key in the
  App settings, update the organization secret, delete the old key.
* Signing keys and `ORBYLIS_DEPLOY_KEY` are secrets of each repository's `publish` environment.
* Every secret is also kept in the maintainer's OneDrive (`Orbylis/`).

## Release assets

Built by `installer` (`.github/workflows/build-images.yml`):

* `orbylis-desktop-<VERSION_ID>-x86_64.iso` – network installer (about 1 GB, installer only, no desktop to try). It downloads `os-image:<VERSION_ID>` while installing, so it needs internet; the stream tag is baked into the ISO and installed systems keep following it.
* `orbylis-desktop-<VERSION_ID>-x86_64.qcow2.xz` – VM disk image with **no user account**; first boot runs the initial setup.

`<VERSION_ID>` is read from `/usr/lib/os-release` inside the os-image (written by the `orbylis-release` package) by `scripts/image-version.sh`, so a new release version needs no edits here.
* `SHA256SUMS`, plus a Sigstore keyless `.sig` / `.pem` for every file.

GitHub limits a release asset to 2 GiB; larger files are split into `.partNN` pieces and checksummed both whole and by part.

A QCOW2 with a known `orbylis/orbylis` login for local testing exists only behind `make dev-qcow2`; CI never builds it.

## Image layers
The image is built in tiers so that unchanged Fedora content keeps byte-identical layers: tier 1 (`os-image-base`) is a published image rebuilt only when its fingerprint changes (and checked daily with `dnf upgrade --assumeno`), and the Orbylis layers are built on top of it. Every dry run (`publish=false`) prints which layers differ from the previous image. To roll back or force a refresh, run the workflow with `force_rebuild`, or pin `FEDORA_TIER` to an earlier `os-image-base@sha256:...`. See [ADR 0008](adr/0008-stable-image-layers.md).

## Installed systems

The installer deploys the embedded image with `bootc install to-filesystem` and sets the target image reference to
`ghcr.io/orbylis/os-image:<VERSION_ID>`, so the installed system updates from the registry and stays on its version. The first boot of a
fresh install runs `orbylis-initial-setup` (creates the first user with systemd-homed). Nothing live-only (the
`liveuser` account, autologin, the installer) is part of `os-image`.
