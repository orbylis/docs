# 0065: Release branches, end of life, and who may publish

## Context

Every merge to `main` released, so there was nowhere to fix a shipped version. One GitHub App with write access to code
had its private key in a repository secret in about 130 repositories, `main` was unprotected, and signing keys were
repository secrets that a run on any branch could read.

## Decision

**Branches.** `main` is the version in development. `orbylis/release/<version>` is a stable maintenance branch, created
for all repositories at once by `.github/ci/cut-release` from the commits that shipped. Only `orbylis-release-team` can
create one. A run on a branch reads from and publishes to that branch's version only; `latest` tags are `main`'s.
`.github/ci/stream` holds the version `main` builds.

**End of life.** `.github/ci/releases.json` records every release.

| Release | Security updates stop |
|---|---|
| A minor followed by another minor | 60 days after the next minor is branched |
| The last minor of a major | when the Fedora version under it reaches end of life |

Fedora's date is read from Bodhi every day, since Fedora moves it. The day after the date, nothing more is built or
published from the branch: no nightly, no dispatch, no run by hand. What is published stays. Installed systems learn the
date from `SUPPORT_END` in `os-release`.

**Website.** It shows the latest stable release: it is deployed from the newest release branch, and from `main` only
while there is none.

**Who may publish.**

* Runs are started with `workflow_dispatch`, which needs no write access to code, so the App can lose it.
* Signing keys and deploy keys are in `publish` environments, limited to `main`, `orbylis/release/*` (and `v*` tags for
  the OS image).
* Team members push to `main` and release branches; everyone else needs a pull request approved by the team. Nobody can
  force-push or delete these branches. Workflows that commit use their own repository's deploy key.
* `.github/ci/protect-repos` sets the team, environments and rulesets up. The free plan has no organization-wide
  rulesets, so run it again for a new repository. Private repositories are not covered.

## Consequences

* A fix for a stable release is a commit on its branch (cherry-picked from `main` where it fits), and releases as
  `<version>-<N>`.
* Installers of the version in development are deleted once a newer one is offered, to save storage.
* A stolen App key can still start, cancel or disable workflows. Anyone in the release team can ship any component.
