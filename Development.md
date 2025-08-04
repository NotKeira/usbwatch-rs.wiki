# Development

## Building the Project

Ensure you have Rust 1.75+ installed. Clone the repository and run:

```sh
cargo build --release
```

## Running Tests

Run all tests with:

```sh
cargo test
```

## Platform Support

- Linux: udev (via sysfs with async I/O)
- Windows: WinAPI (with Unicode support for international characters)
- macOS: IOKit (via core-foundation, io-kit-sys, objc)

## Features

- CLI and library usage
- Coloured output (uses `colored` crate)
- Async event monitoring (tokio)
- Platform-specific device handles
- Integration tests
- Advanced CI (matrix builds, caching)
- Unicode support for international device names
- Optimised async file operations

## Advanced Development

- Cross-platform event handling (Linux, Windows, macOS)
- Async integration with `tokio`
- Add new device filters or event types
- Extend CLI with custom subcommands
- Unicode character handling for device names
- Performance optimisations with async I/O

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a pull request
4. Follow the code style and commit guidelines

## Debugging

- Use `RUST_LOG=debug` for verbose output
- Platform-specific troubleshooting in [FAQ & Troubleshooting](FAQ‐Troubleshooting)

---

## Navigation

- [← Previous: Library API](Library-API)
- [Next: FAQ & Troubleshooting →](FAQ‐Troubleshooting)
