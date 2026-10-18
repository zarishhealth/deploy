# Changelog

All notable changes to this repository are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- The repository skeleton: the layout in `CATALOGUE.md` §3.10 — `containers/`,
  `images/`, `provisioning/`, `infra/`, `backup/`, `monitoring/`, `policies/` — the
  licence files and `scripts/check.sh`.
- `containers/zarish-server/Dockerfile`: a two-stage build of the `core` workspace
  with both base images pinned by digest.

### Changed

- Validation moved from GitHub Actions workflows to `scripts/check.sh`: no workflow is
  committed, so a check runs on the machine that made the change.
