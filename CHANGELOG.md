# Changelog

All notable changes to this module are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.0] - 2026-12-07

### Added

- Fade transitions for fader and send level actions: set a fade duration, algorithm and easing type to ramp to the target level instead of jumping to it.
- Configuration for the number of mono/stereo groups, FX, aux and matrices on the console, used to track current levels as the starting point of a fade.
- GitHub issue templates for bug reports and feature requests.

### Fixed

- The module no longer hangs at 100% CPU (and drops the connection) when a SysEx message is split across TCP packets.
- Send level actions work again: they now use the correct dLive SysEx format and send types.
- The initial connection no longer fails because the config was not set on init.

### Changed

- Updated `@companion-module/tools` and the Yarn configuration.
- Added the Companion Module Checks CI workflow.
- Dependency updates (dependabot).

## [2.0.3] - 2025-08-16

### Added

- UFx card support for dLive systems: stereo send/return mutes, faders and send levels, global key and scale, and per-unit parameter, key and scale controls.
- MIDI channel configuration for the dLive system (N) and individual UFx units (M).

[Unreleased]: https://github.com/bitfocus/companion-module-allenheath-dlive-ilive/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/bitfocus/companion-module-allenheath-dlive-ilive/compare/v2.0.3...v2.1.0
[2.0.3]: https://github.com/bitfocus/companion-module-allenheath-dlive-ilive/releases/tag/v2.0.3
