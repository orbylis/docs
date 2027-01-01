# 62. Porthole, remote control

Date: 2026-12-31

## Status

Accepted. Built and tested on test desktops; nothing is released yet.

## Context

Orbylis could be reached by RDP, but had no app of its own for reaching another computer, and no way to use one with
the picture quality, sound and screen handling of a local one. Computers are already found on a tailnet and paired.

## Decision

- **Porthole** (`org.orbylis.Porthole`, `orbylis-porthole`) is a Store Flatpak, not preinstalled and with no background
  process. It holds three ways in: RDP (FreeRDP), VNC (libvncclient) and a WebRTC video path.
- The video path speaks TailRemote's protocol, written from its behaviour with no code copied, so Omarchy computers
  running TailRemote work. Orbylis hosts add AV1, refresh rate, scale and HDR, advertised in `/api/device`.
- The host (`orbylis-porthole-host`) is an RPM in the image with nothing running until Remote Control is turned on in
  Sharing. It listens on the Tailscale address only. Paired computers sign in with no password; others give an
  account's password. It captures and types through Mutter, not the portals.
- HDR needs Mutter to offer an HDR colour mode on virtual monitors (patch `0014`).
- AV1's RTP plugin, which Fedora does not package, goes in the Platform: the Store resolves apps' RPM bundles from
  Fedora alone.
- Agents use commands that drive the visible app over D-Bus. Listing is free; seeing and controlling need a switch only
  offered in the app's menu, and the window says when an agent is at work. Secrets are never taken from a command.

## Consequences

- A paired computer can unlock the session without a password, and account names are visible on the tailnet while
  Remote Control is on.
- The agent switch records consent. It does not stop a program that already has the account's files or message bus.
- The Platform has to be rebuilt before the Store's Porthole can receive AV1; without the plugin it uses H.265 or H.264.
