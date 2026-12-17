# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-17

### Changed

- Use portable atomic directory locks for certificate lifecycle operations and
  the password ledger, removing the `flock` requirement from the current source.
- Use a Bash-compatible fixed file descriptor for PKCS#12 password input.
- Clarify checkout instructions and macOS requirements.
- Avoid early pipeline exits during archive, renewal and cleanup checks in the test suite.

## [1.0.0] - 2026-08-23

### Added

- Certificate issuance, inventory, renewal, and revocation workflows.
- Password-protected PKCS#12 bundles and controlled local-network sharing.
- Hardened, version-pinned Smallstep CA deployment.
- Automated shell, lifecycle, and Docker Compose validation.

[Unreleased]: https://github.com/alsd4git/mtls-cli/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/alsd4git/mtls-cli/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alsd4git/mtls-cli/releases/tag/v1.0.0
