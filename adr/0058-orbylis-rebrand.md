# 58. Rename Oculus Desktop to Orbylis Desktop

Date: 2026-12-28

## Status

Accepted. Not yet carried out.

## Context

The project is renamed. Installed Oculus 27.0 PCs must upgrade in place to Orbylis Desktop 27.0 and keep their data.
They pull the OS from `ghcr.io/oculus-desktop/os-image`, and GitHub does not redirect GHCR image paths when an
organization is renamed.

## Decision

- **Names.** Orbylis, `orbylis.org`, IDs `org.orbylis.*`. Internal identifiers are renamed too.
- **Inherited names.** `io.elementary.*` names that only our forks use become `org.orbylis.*`. Accent theme names,
  `io.elementary.Contractor`, the portal appearance namespace and the pantheon Wayland protocols are renamed and keep
  answering to the old name. `org.gnome.*` names that outside software calls stay.
- **GitHub.** A new `orbylis` organization; repositories are transferred to it. `oculus-desktop` stays for upgrades.
- **Issues.** `orbylis/issues` takes all issues: no code, no pull requests. `os-image` holds only the image.
- **Upgrade.** One last Oculus update is a small splash image that downloads Orbylis and restarts into it
  ([ADR 0059](0059-upgrade-splash-image.md)).
- **Flatpak.** One remote URL per OS version, `https://flatpak.orbylis.org/<version>/`, under one remote name,
  `orbylis`. The URL follows `VERSION_ID` at boot.

## Consequences

- Merging from elementary conflicts more, and the earlier rule that GSettings schema ids keep their upstream names no
  longer holds.
- The splash image has to be served until no PC needs it.
- The family safety Android app has a new ID, so phones reinstall it and pair again.

## Checked so far

Flatpak 1.18.6 appends `index/static` to the remote URL's path, and `flatpak remote-ls` and `remote-modify --url`
work with `/27.0/` and `/28.0/` against a local index. The signature identity is the registry host and image name, so
the path does not change it (read in the source; no signed pull was tried). The patched host-service check compares
the URL exactly and has to build it from the OS version.
