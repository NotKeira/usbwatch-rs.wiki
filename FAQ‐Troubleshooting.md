# FAQ & Troubleshooting

## Frequently Asked Questions

### Why does usbwatch-rs require administrator/root privileges?

USB device monitoring often requires access to system-level APIs. On Linux, you may need to add udev rules or run as root. On Windows, administrator privileges may be required for device notifications.

### How do I filter for specific USB devices?

Use the library API to filter events by vendor ID, product ID, or device class. See [Library API](Library-API) for examples.

### The CLI does not show any events on Linux!

- Ensure you have the correct udev rules
- Try running with `sudo`
- Check kernel logs for errors

### The CLI does not show any events on Windows!

- Ensure you have administrator privileges
- Check Device Manager for device status

# FAQ & Troubleshooting

## Q: How do I install usbwatch-rs?

See [Installation](Installation). You can use:

```bash
cargo install usbwatch-rs
# or add to your Cargo.toml
cargo add usbwatch-rs
```

## Q: What platforms are supported?

- Linux (udev)
- Windows (WinAPI)
- macOS (IOKit)

## Q: How do I use the library?

See [Library API](Library-API).

## Q: Why is colored output not working?

- Make sure your terminal supports ANSI colors.
- The CLI uses the `colored` crate and detects color support with `atty`.
- Some terminals may require explicit enabling of color.

## Q: How do I get platform-specific device handles?

- Use the `AsDeviceHandle` trait on `UsbDeviceInfo`.
- See crate documentation for details.

## Q: How do I run tests?

Run:

```bash
cargo test
```

## Q: Where can I find more examples?

See [Usage](Usage).
