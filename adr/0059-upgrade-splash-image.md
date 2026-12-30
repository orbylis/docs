# 59. Upgrade from Oculus to Orbylis through a splash image

Date: 2026-12-30

## Status

Accepted. Built and run in a VM; the splash image is not published.

## Context

[ADR 0058](0058-orbylis-rebrand.md) renames the project. Installed Oculus 27.0 PCs must move to Orbylis Desktop 27.0
with their apps and data. Their apps are installed system-wide from the `oculus` Flatpak remote.

## Decision

The last image published to `ghcr.io/oculus-desktop/os-image` is a minimal one with a single job: a full-screen page,
like initial setup, that says "Oculus Desktop is now Orbylis Desktop", downloads Orbylis and restarts into it.

### The splash image

- **Has:** the Fedora base, Oculus Desktop's own kernel and initramfs (see below), disk unlocking and the boot splash,
  SELinux, Wi-Fi with firmware, the NVIDIA display driver (kernel modules, display libraries, firmware and SELinux
  policy; the CUDA libraries stay, because the display libraries need them; the CUDA tools do not), Flatpak, the signing
  setup for Orbylis, and one small app.
- **Leaves out:** the desktop, apps, codecs, AI.
- It is built from the old `os-image` repository and signed with the old key.
- It keeps Oculus's default `/etc` files, so that passing through it does not turn back on a service a person turned off.
- It carries the `org.oculus.provides` label: without it, a PC with a service app installed refuses the download.
- It has the same NVIDIA signing certificate, so an enrolled Secure Boot key stays valid.

### On the splash

1. Refuse to start without enough free space, or while a disk is being encrypted.
2. If offline, show a network picker.
3. Pin the Oculus deployment, so that rolling back after two switches does not land on the splash image, and check
   that `/boot` has room for Orbylis's kernel.
4. Add the `orbylis` remote (`https://flatpak.orbylis.org/27.0/`).
5. With one progress bar, download the OS (`ghcr.io/orbylis/os-image:27.0`, never `latest`, signature enforced) and,
   without installing, the replacement for every ref installed from the `oculus` remote: apps, runtimes, extensions.
6. Restart into Orbylis.

"Not now" and "Go back to Oculus" return to the pinned deployment. A failed download offers to try again.

### First Orbylis boot

With the same progress splash, and from what was downloaded, so without a network:

- Rename system accounts, folders, settings and units.
- Install the replacements: `com.oculusdesktop.*` apps as `org.orbylis.*`, others under their own ID from the new
  remote. Carry over system-wide permissions, masks and pins.
- After the first successful sign-in, release the pin on Oculus, then remove the old apps and the old remote. Until then the old copies are hidden from
  the app menu. An app without a replacement stays, without updates, and the person is told. Other remotes are not
  touched.

### Each person's first sign-in, in the greeter

A PAM module in the account step (the home is unlocked by then) hands off to a system service, which does the move as
that person while the greeter shows progress. The desktop starts when it is done.

- It starts a private message bus for the person, and opens the keyring: with the key sealed to the TPM, or without a
  TPM with the password (asked for once after a fingerprint sign-in). A PIN already becomes the password.
- It moves XDG and Flatpak app folders, launchers, default apps, autostart, dconf settings, portal permissions and SSH
  pairing files, relabels saved passwords, and closes the keyring and the bus.
- Each step is marked done, so an interrupted move continues. If it fails, the person still signs in, is told, and it
  runs again next time. An app opened meanwhile starts empty; the old data stays where it was.

This takes the place of the per-user systemd service in `orbylis-migrate`.

## `/boot`

The installer makes `/boot` 1 GiB, and each kernel with its initramfs takes about 374 MB, so it holds two, not three.
Deployments with identical ones share them. So the splash image takes Oculus's unchanged, and the pin on Oculus is
released after the first sign-in: kept longer, it would stop every later update. Going back to Oculus is offered until
then, and until the next updates replace it.

## Consequences

- An extra download and restart, and the PC cannot be used while Orbylis downloads.
- The splash image never contacts the old Flatpak remote, so that remote is not needed for the upgrade.
- Publishing order: the Orbylis OS image, then the NVIDIA Flatpak extensions built to match its driver, then the splash
  image.
- The splash image is permanent: its driver and kernel stay as published.

## Still to do

- The publishing workflow for the splash image, and publishing it (needs approval).
- Not yet tried: real Wi-Fi, a real TPM, NVIDIA hardware, an encrypted disk, Secure Boot, real signing keys, going back
  after reaching Orbylis, and a last run from Oculus with the final fixes.
