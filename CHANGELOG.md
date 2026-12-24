# Changelog

## [0.3.1](https://github.com/joshtgl/ashsa/compare/v0.3.0...v0.3.1) - 2026-12-24

### Fixed

- *(deps)* update rust crate tokio to 1.55.0
- *(deps)* update rust dependencies
- *(deps)* update Cargo.lock to resolve RustSec advisories

### Other

- check security advisories in a separate scheduled workflow
- *(deps)* update dependency release-plz to 0.5.0
- *(deps)* update github actions
- Merge pull request #22 from joshtgl/renovate/github-actions
- *(deps)* update dependency cargo-deny to 0.21.0
- *(deps)* update dtolnay/rust-toolchain digest to df2a88e

## [0.3.0](https://github.com/joshtgl/ashsa/compare/v0.2.3...v0.3.0) - 2026-11-14

### Added

- retry failed downstream requests within Alexa's time limit

### Fixed

- *(deps)* update rustls, rustls-webpki, webpki-root-certs and h2 for security advisories
- *(ci)* bump cargo-lambda to 1.9.2 for aarch64 linking
- *(deps)* update rust dependencies
- *(ci)* pin to 1.97 for now

### Other

- *(deps)* update github actions
- Merge pull request #19 from joshtgl/chore/lock-file-maintenance
- enable lock file maintenance, toolchain updates and advisory checks
- *(deps)* update dependency rust to v1.100.0
- *(deps)* update softprops/action-gh-release action to v3.0.4
- Merge pull request #13 from joshtgl/renovate/github-actions
- *(deps)* update github actions
- *(deps)* update dependency release-plz to 0.4.0
- *(deps)* update actions/checkout action to v7
- update readme

## [0.2.3](https://github.com/joshtgl/ashsa/compare/v0.2.2...v0.2.3) - 2026-06-15

### Fixed

- attest commit hash

## [0.2.2](https://github.com/joshtgl/ashsa/compare/v0.2.1...v0.2.2) - 2026-06-15

### Added

- add support for attestation and SBOM

### Other

- fix SBOM naming
- create SBOM in lambda build

## [0.2.1](https://github.com/joshtgl/ashsa/compare/v0.2.0...v0.2.1) - 2026-06-11

### Fixed

- do not use ansi in lambda for logging
- long lived token takes precedence if specified

### Other

- Update github actions to v0.5.130
- Update github actions to v6.0.3

## [0.2.0](https://github.com/joshtgl/ashsa/compare/v0.1.0...v0.2.0) - 2026-06-02

### Added

- [**breaking**] allow long lived token to be used even if debug is not set

### Other

- add default git-cliff config
- fix env vars, use GITHUB_TOKEN
- use release-plz for the release process

## [0.1.0] - 2026-06-01

- Initial release.
