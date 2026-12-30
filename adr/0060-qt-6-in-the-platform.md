# 60. Qt 6 and its theme are part of the Platform

Date: 2026-12-30

## Status

Accepted. Replaces the `org.orbylis.Platform.Qt6` and `org.orbylis.Sdk.Extension.qt6` extensions.

## Context

The Orbylis Platform is Fedora's runtime plus our packages, so it already held Qt 6. The theme for Qt
(`orbylis-qt-theme`) was compiled into a separate extension, which only VLC and OBS used. Every other Qt 6 app in the
store, Fedora Media Writer among them, ran without the desktop's look, and Qt Quick apps had none at all.

## Decision

- `orbylis-qt-theme` is packaged from its own repository. `orbylis-qt-quick` holds the Qt Quick Controls style and uses
  no private part of Qt; `orbylis-qt-theme` holds the platform theme, widget style and window frame.
- The Platform and SDK install both, with `qt6-qtmultimedia`, and set `QT_QPA_PLATFORMTHEME=orbylis`. The SDK also holds
  Qt's `-devel` packages. VLC and OBS use these, and the extensions are no longer built.
- Qt apps need no change. Under Stained Glass a window has a glass title bar over a solid page; only a flat window
  (`Qt.NoTitleBarBackgroundHint`, `Qt.ExpandedClientAreaHint` or `orbylisFlat`) is glass all over.

## Consequences

- The plugins use private parts of Qt, so a new Qt in Fedora needs a rebuild. `orbylis/packages` records Fedora's Qt in
  `qt-version` and rebuilds when it changes. `flatpak-remote` loads the theme in every runtime it builds, and publishes
  none that fails: until the rebuilt package exists, runtime updates wait.
- An app that brings its own Qt ignores the theme.
- Installed copies of the two extensions are no longer used.
