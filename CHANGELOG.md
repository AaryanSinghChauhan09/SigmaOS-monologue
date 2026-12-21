# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `9c745b6`)
- Add SECURITY.md (2026-12-02, `16dba53`)
- Add docs directory (2026-12-02, `db5ce0b`)
- Add CHANGELOG.md (2026-12-02, `bca0046`)
- Add unit tests to SigmaOS-monologue launcher (2026-11-30, `0552f17`)
- Implement real launcher CLI replacing scaffold stub (2026-11-29, `a1c4bb8`)
- Add Wiki documentation link to README (2026-11-24, `65a0a8f`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `a480408`)
- Add keyboard discard flow and sync controls with Hyprland rounding (2026-09-17, `23e0844`)

### Fixed

- add missing package description (2026-12-07, `386af78`)
- normalize SigmaOS identity in src/ (2026-11-27, `31e3430`)
- Fix audio capture timing and preserve delayed samples across pauses (2026-09-17, `52a9c76`)

### Changed

- Normalize license to GPL-3.0-or-later (2026-12-02, `d62128a`)
- Remove build artifacts from tracking and ignore target/ (2026-11-30, `3fd8e8e`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `6420510`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `6475029`)
- SigmaOS fork branding (2026-11-23, `c0f38fe`)
- Leave the version to packaging, as Omacut does (#41) (2026-11-13, `add2122`)
- Skip MJPEG frames the camera cut short (#40) (2026-11-13, `e37ec88`)
- Stop dropping frames when camera jitter straddles the frame grid (#10) (2026-11-12, `23080a3`)
- Mirror the preview by default, with a quiet toggle and M (#39) (2026-11-13, `57a6bd8`)
- Draw the icon as a blue button in a white ring (#38) (2026-11-13, `7c2c8f7`)
- Skip camera modes slower than 15 fps when a smoother one exists (#19) (2026-11-12, `7882ec5`)
- Start in a third of a second by probing only CUDA and VA-API (#37) (2026-11-13, `8cf5daf`)
- Decode V4L2 cameras with the YCbCr encoding they report (#25) (2026-11-13, `270ab86`)
- Answer dialogs from the keyboard as Plain and Omawrite do (#36) (2026-11-13, `a4b941d`)
- Bring Omacut's timeline fixes and Ctrl+Shift+Space over (#35) (2026-11-13, `997cb93`)
