# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Turn on the internal CA and trust-manager by default, as on dev and prod. The image scan can then find the trust-manager image in the default values.

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

### Fixed

## [1.0.1] - 2026-12-27

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.2.1` to `1.3.0`.

## [1.0.0] - 2026-12-26

### Added

- [DEVSECOPS-251](https://raulstechtips.atlassian.net/browse/DEVSECOPS-251)
  - Add a root CA (10 years) and an intermediate CA (1 year) in place of the single internal CA. The issuer and the shared Secret keep their names. To keep the old CA trusted during the change, set `internalCA.previousCASecretName`.
  - Add the certificate issuers, the internal CA, the wildcard certificates, and trust-manager `v0.26.0` with its `Bundle` in one chart. It replaces the `issuers` and `global-certs` charts and the separate `trust-manager` app. All resources keep their names and settings; only their labels change. The default Infisical path of the Cloudflare token is now `/cloudflare`.

[Unreleased]: https://github.com/raulstechtips/cluster-certificates/compare/1.0.1...HEAD
[1.0.1]: https://github.com/raulstechtips/cluster-certificates/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/raulstechtips/cluster-certificates/releases/tag/1.0.0
