# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Use portable atomic directory locks for certificate lifecycle operations and
  the password ledger, removing the `flock` requirement from the current source.
- Use a Bash-compatible fixed file descriptor for PKCS#12 password input.
- Clarify source checkout setup and the difference between current macOS
  instructions and the published v1.0.0 release.

## [1.0.0] - 2026-08-23

### Added

- Certificate issuance, inventory, renewal, and revocation workflows.
- Password-protected PKCS#12 bundles and controlled local-network sharing.
- Hardened, version-pinned Smallstep CA deployment.
- Automated shell, lifecycle, and Docker Compose validation.

[Unreleased]: https://github.com/alsd4git/mtls-cli/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/alsd4git/mtls-cli/releases/tag/v1.0.0
