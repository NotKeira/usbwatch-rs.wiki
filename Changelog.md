# Changelog

All notable changes to this project are documented here. This project adheres to [Semantic Versioning](https://semver.org/).

## [0.4.9] - 2025-08-04

### Added

- Improved Unicode support for Windows device names with international characters
- Enhanced macOS device information extraction with better IOKit integration
- Optimised Linux file I/O operations using async/await

### Changed

- Windows implementation now uses UTF-16 APIs for proper character encoding
- Linux implementation converted to async file operations for better performance
- macOS implementation enhanced with improved device enumeration

### Fixed

- Fixed garbled text issues for devices with non-ASCII names on Windows
- Resolved async/await compilation issues in Linux implementation
- Improved error handling across all platform implementations

## [0.3.0] - 2025-07-27

### Added

- macOS support (IOKit, core-foundation, io-kit-sys, objc)
- Platform-specific device handles (Linux, Windows, macOS)
- Enhanced library API for dual binary/library usage
- Module-level documentation and CLI option clarifications
- Crate-level documentation for device handles
- Colored output (uses `colored` crate)
- CLI color detection improvements (uses `atty`)
- Integration tests for USBWatcher
- Advanced CI with matrix builds and caching

### Changed

- Documentation and API enhancements
- Streamlined README and referenced INSTALL.md
- Documentation updates for install/library usage, platform support, CLI options

### Fixed

- Made doc tests platform-agnostic for DeviceHandle variants
- Documentation test compilation errors

## [0.2.3] - 2025-07-27

### Added

- Automatic version management
- Install/uninstall subcommands
- Windows cross-compilation build script

### Changed

- Renamed binary from usbwatch-rs to usbwatch
- Corrected English and improved documentation

### Fixed

- Windows compilation errors
- Clippy warnings for code quality

## [0.2.2] - 2025-07-27

### Added

- API documentation
- Prepare crate for publishing to crates.io

### Changed

- README license documentation

## [0.1.1] - 2025-07-27

### Added

- Initial release: cross-platform USB monitoring (Linux, Windows)
- CLI and async event logger
- USB device info data structures
- Cross-platform USB watcher abstraction

### Changed

- Enhanced package metadata in Cargo.toml

### Fixed

- Removed unnecessary files and logs

---

## Navigation

- [← Previous: FAQ & Troubleshooting](FAQ‐Troubleshooting)
- [Home](Home)
