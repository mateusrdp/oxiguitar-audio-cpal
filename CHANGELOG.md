# Changelog

All notable changes to this repository are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-12-24

The first public, stable release, made for OxiGuitar 1.0. The versions before it were for testers and aren't supported.

### Changed

- Built on OxiGuitar's v1.0.0 SDK.

## [0.4.3] - 2026-12-20

### Changed

- **OxiGuitar's SDK v0.29.3** (from v0.29.0). The four audio output plugins move to it with this layer's next tag. Cargo.lock holds jni, cpal's on Android, at 0.22.4 so windows-link keeps one copy.
- The 16- and 32-bit streams are one generic function (`converting`), and the delay to the speaker a function of its own; the crate's notes no longer name interface 1.3 or the SDK of v0.11.0, and the README and How to use it name the current tags.

### Security

- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650): a JSON value from untrusted input could overflow the stack, and a `RawValue` read from a map skipped validation.
- **serde 1.0.230**: the version we used (serde 1.0.229, with serde_core and serde_derive) was yanked from crates.io.

## [0.4.2] - 2026-12-06

### Changed

- The SDK is at its tag, `v0.29.0` (plugin interface 3.3), so the output plugins built on this crate can name their manual in their manifests (mateusrdp/oxiguitar-ai#29). The output plugins name the SDK by that tag too, and a plugin and this crate must name it the same way. Nothing else changes.

## [0.4.1] - 2026-11-29

### Changed

- The SDK is at its tag, `v0.25.0` (plugin interface 3.0), where 0.4.0 named the commit of mateusrdp/oxiguitar#358. The output plugins name the SDK by that tag too, and a plugin and this crate must name it the same way.

## [0.4.0] - 2026-11-29

### Changed

- **The SDK is at plugin interface 3.0** (mateusrdp/oxiguitar#358), at its commit until OxiGuitar 0.25.0 tags it: one version of every message, nothing kept for older plugins. Nothing changes in this crate's code; the output plugins that use it move with it and need OxiGuitar 0.25 or later.

## [0.3.0] - 2026-11-29

### Changed

- **The SDK is at plugin interface 2.0** (mateusrdp/oxiguitar#346), at OxiGuitar v0.24.0; the output plugins that use this crate move with it, and need OxiGuitar 0.24 or later.

## [0.2.1] - 2026-11-25

### Changed

- The SDK at the tag `v0.23.0` instead of the commit before it (the same SDK), so the four audio-device plugins can name it by tag too.

## [0.2.0] - 2026-11-25

### Changed

- **The SDK at mateusrdp/oxiguitar#348's commit** (plugin files are tar archives, mateusrdp/oxiguitar#347), in step with the four audio-device plugins, which move with it; `scripts/test-all.py` 1.1.0, as in every repository.
- **CI outlasts a slow Ubuntu mirror**: it installs packages with `scripts/apt-install.sh`, the same file as in every OxiGuitar repository. apt is stopped only when its downloads have not grown for 2 minutes, then tried again on the next mirror; while they grow, it may take as long as it needs (24 Nov 2026: fixed 5-minute tries failed jobs on mirrors at 80 to 185 kB/s).

## [0.1.1] - 2026-11-23

### Changed

- Documented what a plugin's repository must do to depend on this layer: the same SDK tag and cpal version, `allow-git` in `deny.toml`, refreshing `Cargo.lock`, Dependabot, and the order of an SDK bump.

## [0.1.0] - 2026-11-23

### Added

- The shared audio output layer, moved from OxiGuitar's repository (`crates/oxiguitar-audio-cpal`, unchanged since OxiGuitar 0.11.0), on cpal 0.18.2 and the SDK's `v0.11.0` tag.
- Tests that need no sound card: probing, the device list, refused requests, closing, opening without a core, and the 16- and 32-bit sample conversions.
- A manual, the test runner (`scripts/test-all.py`) and its Features page.
