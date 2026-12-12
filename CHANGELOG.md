# Changelog

All notable changes to this project are listed here, newest first.

## 2026-12-12

### Added

- **Translatable UI.** All on-screen text moved to `launcher/res/values/strings.xml`, with a Polish
  translation in `launcher/res/values-pl/`. AM/PM and the date follow the system locale.
- **Your own wallpapers.** 1920×1080 JPEGs in `launcher/my-wallpapers/` (git-ignored) replace the
  default set at build time; the defaults in `launcher/assets/wallpapers/` are untouched.
- **Debloat list for TCL BeyondTV** on classic Android TV 11:
  `examples/tcl-beyondtv-android11/debloat.txt`.
- The network pill shows **Ethernet** when connected by cable.

### Changed

- The build script lets you override `BUILD_TOOLS` (set `BUILD_TOOLS=35.0.0` if `d8` from 34.0.0
  crashes on JDK 21 class files).
- The dock in `config.xml` now lists this household's apps (YouTube, Disney+, Polsat Go, TVP VOD,
  Live TV); adjust it for yours.
- README documents the build environment variables, the recent changes, and TCL BeyondTV as a
  tested device.

### Fixed

- The network pill reads online/offline from `ConnectivityManager` plus a network callback, so it no
  longer shows "Offline" while connected with Location off, or right after boot.
- Pressing Home from inside an app returns to the last focused tile instead of jumping to the first
  dock app. (Android always pauses the activity before delivering a new intent, so the old "resumed"
  flag never worked; the launcher now checks whether it was stopped.)

## 2026-10-19

### Added

- First release: Android TV debloat scripts and a fast home-screen launcher with a dock, clock,
  inputs/Wi-Fi/Settings pills and crossfading nature wallpapers.
