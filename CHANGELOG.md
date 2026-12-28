# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Remove `appVersion` from `Chart.yaml`. Only the version of the upstream chart is set.
  - Remove the image tag from the values, so that the controller always uses the image version of the upstream chart.

- Dependency updates
  - Upgrade the `gha-runner-scale-set-controller` chart from `0.14.2` to `0.15.1`.

- Set `argo-deploy-targets` in `project-pipeline-config.yaml`. When `argo-deploy` is on, a `main` build updates `argo/dev/gha-runners-controller.yaml` in `cluster-config`. The library no longer uses `project-name` as a default target ([DEVSECOPS-239](https://raulstechtips.atlassian.net/browse/DEVSECOPS-239)).

### Fixed

- [DEVSECOPS-31](https://raulstechtips.atlassian.net/browse/DEVSECOPS-31)
  - Update the chart tests for the new concurrency flags and the 35-second grace period of the upstream chart.
  - Check the image name in the chart tests, but not its exact version. A version update no longer fails the tests.

## [0.1.0] - 2026-11-08

[Unreleased]: https://github.com/raulstechtips/gha-runners-controller/compare/0.1.0...HEAD
[0.1.0]: https://github.com/raulstechtips/gha-runners-controller/releases/tag/0.1.0
