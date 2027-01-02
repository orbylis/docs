# ADR 0024: Spotify, Slack and Google Chrome in the Orbylis remote, and zypak in the Platform

- Status: Proposed

## Context
The Orbylis remote is the only default remote (ADR 0005), so people who want Spotify, Slack or Google Chrome had to switch Flathub on. Chrome also gets round the website filter of supervised accounts in the way Firefox and Chromium do (ADR 0023). Six apps in the remote need zypak, which maps Chromium's sandbox onto Flatpak's, and each built its own copy at its own pin.

## Decision
- **Flathub's manifests are the source** of `com.spotify.Client`, `com.slack.Slack` and `com.google.Chrome`, under the same IDs, not preinstalled. They are rebuilt whenever Flathub's `master` moves.
- **No vendor program files in our image.** All three are `extra-data` upstream already: the user's machine downloads them from the Snap Store or Google.
- **The BaseApps are replaced** by the little the apps used from them: a `patch-electron-desktop-filename` stand-in for Slack; `cobalt` and `flextop` for Chrome.
- **zypak is a package of ours** (`packages/specs/orbylis-zypak`) in the Platform and SDK. No app builds it. It follows upstream's releases by itself (`packages/.github/workflows/follow-upstream.yml`): a release is built first and committed only if it builds; otherwise an issue is opened.
- **Chrome is marked** `bypasses-parental-controls`, so Orbylis Software and the family service warn supervised accounts.
- **Chrome's policy is bound by `flatpak run`.** Chrome reads `/etc/opt/chrome/policies`, and its launcher creates that at every start. Our runtime's `/etc/opt` is read-only, so the patched Flatpak gives Chrome an empty writable one (which is also how this computer's own Chrome policies reach it), and for users with a web filter binds Chromium's policy read-only at `managed/`.
- **Permissions are Flathub's**, and drift fails the build.
- **TigerVNC Viewer** (`org.tigervnc.vncviewer`) is added from Flathub's `master`, not preinstalled. Unlike the others it is built from source (GPL-2.0) into our image. FLTK and PAM, which Flathub's manifest also builds, are Fedora's packages (`apps/rpm-bundles/org.tigervnc.vncviewer.*`).

## Amendment (2027-01-01): Spotify plays by name for Orby
`com.spotify.Client` also builds `orbylis-spotify-tools`: a D-Bus service of the app's own name that offers the assistant one
tool, `play` (`org.orbylis.AssistantTools1`, ADR 0064). It needs no new permission and no app service (ADR 0031).

- **Spotify's Web API is not used.** Its developer policy effective 2027-01-07 forbids assistants that control Spotify by
  voice, its terms forbid giving Spotify content to an AI model, and an unreviewed client ID serves six people. Our reading
  is that the policy binds users of the API and SDKs only; that is not legal advice.
- **Names come from Spotify's own database** in the app's cache (playlists, liked songs, stored songs), read without a
  lock. The format is private and can change with any Spotify update; the helper then still finds songs, and opens a search
  for a playlist. Whether Spotify's user terms allow reading it has not been checked.
- **Songs it has not stored** are looked up at MetaBrainz (ListenBrainz Labs and MusicBrainz), which receives the title and
  artist. MetaBrainz states no terms or stability promise for the Labs endpoints; it was published without asking them,
  so online lookups may stop working without notice.
- Play is over MPRIS (`OpenUri`), starting the app through the Flatpak portal when it is closed.

## Consequences
- Upstream states no license for these four Flathub packaging repositories (the three apps and the Chromium BaseApp), as with Discord (ADR 0019).
- Google removes old Chrome downloads soon after a release, so installing Chrome can fail until the next daily rebuild.
- A new zypak release reaches all six apps through a Platform update, without review. One that builds but misbehaves breaks them together.
- The cobalt and flextop pins are copied from the Chromium BaseApp; the contract fails when Chrome's build commands change, which is when to compare them.
- Publish order: `orbylis-zypak` and `orbylis-flatpak` first, then `flatpak-remote`. Chrome published before the patched Flatpak would have no policy for supervised users.
- What ADR 0023 lists as not covered applies to Chrome too: command-line flags, IP addresses, other browsers.
