# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.0.8] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.3](https://github.com/bfren/docker-alpine-s6/blob/v7.1.3/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.
  The ClamAV and Alpine versions are unchanged.

## [6.0.7] - 2026-12-21

### Changed

- `/var/lib/clamav` and `/run/clamav` are given to the `clamav` user at every start, including the database in a volume
  you already have. Don't mount either of them read-only - the container stops if it can't change their ownership.
- The PID files are now `/run/clamav/clamd.pid` and `/run/clamav/freshclam.pid` (they were in `/run`).
- Base image updated to `bfren/alpine-s6` [7.1.2](https://github.com/bfren/docker-alpine-s6/blob/v7.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0 - your own Nushell scripts may need changes.

### Security

- `clamd` and `freshclam` run as the `clamav` user instead of root
  ([#190](https://github.com/bfren/docker-clamav/issues/190)). If you ask `clamd` to scan files by path (e.g.
  `SCAN /files`), `clamav` must be able to read them. Files sent to it (`INSTREAM`) are not affected.

## [6.0.6] - 2026-12-16

### Security

- Base image updated to `bfren/alpine-s6` [7.1.1](https://github.com/bfren/docker-alpine-s6/blob/v7.1.1/CHANGELOG.md),
  which fixes a use-after-free in BusyBox `awk` (CVE-2026-38753). The ClamAV and Alpine versions are unchanged.

## [6.0.5] - 2026-12-06

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.0](https://github.com/bfren/docker-alpine-s6/blob/v7.1.0/CHANGELOG.md),
  which moves to `bfren/alpine` 4.1.0 and BusyBox 1.38.0. Each ClamAV version stays on the same Alpine version.

## [6.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine-s6` [7.0.4](https://github.com/bfren/docker-alpine-s6/blob/v7.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [6.0.3] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.3, which rebuilds BusyBox, figlet and Nushell without changing
  their versions - see the [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
- ClamAV 1.4 updated to 1.4.7.

## [6.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.2, which updates Nushell to 0.117.0 (your own Nushell scripts may
  need changes), keeps the container starting when `BF_TZ` cannot be set, and no longer hides `CURRENT_FILE` and
  `FILE_PWD` from services - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [6.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.1, which moves to Alpine 3.24.4 (with security fixes) and rebuilds
  BusyBox, figlet and Nushell - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [6.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/alpine-s6` 7.0.0 - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Fixed

- Release images tagged `clamavX.Y…` no longer include the tests module and preinstall script - only `latest` and
  the bare version tags (e.g. `5.2.4`) had them removed before.

[6.0.8]: https://github.com/bfren/docker-clamav/compare/v6.0.7...v6.0.8
[6.0.7]: https://github.com/bfren/docker-clamav/compare/v6.0.6...v6.0.7
[6.0.6]: https://github.com/bfren/docker-clamav/compare/v6.0.5...v6.0.6
[6.0.5]: https://github.com/bfren/docker-clamav/compare/v6.0.4...v6.0.5
[6.0.4]: https://github.com/bfren/docker-clamav/compare/v6.0.3...v6.0.4
[6.0.3]: https://github.com/bfren/docker-clamav/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/bfren/docker-clamav/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/bfren/docker-clamav/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/bfren/docker-clamav/compare/v5.2.4...v6.0.0
