# FAQ & Troubleshooting

## Q: How do I install usbwatch-rs?

See [Installation](Installation). You can use:

```bash
cargo install usbwatch-rs
# or add to your Cargo.toml
cargo add usbwatch-rs
```

## Q: What platforms are supported?

- Linux (udev with async I/O)
- Windows (WinAPI with Unicode support)
- macOS (IOKit)

## Q: How do I use the library?

See [Library API](Library-API).

## Q: Why is coloured output not working?

- Make sure your terminal supports ANSI colours.
- The CLI uses the `coloured` crate and detects colour support with `atty`.
- Some terminals may require explicit enabling of colour.

## Q: How do I get platform-specific device handles?

- Use the `AsDeviceHandle` trait on `UsbDeviceInfo`.
- See crate documentation for details.

## Q: Why do device names appear garbled or with strange characters?

This was a known issue in earlier versions that has been fixed in v0.4.9:

- Windows now uses Unicode (UTF-16) APIs to properly handle international characters
- Device names with Chinese, Japanese, Arabic, or accented characters should display correctly
- If you're still seeing issues, ensure you're using the latest version

## Q: Why does usbwatch-rs require administrator/root privileges?

USB device monitoring often requires access to system-level APIs:

- **Linux**: You may need to add udev rules or run as root
- **Windows**: Administrator privileges may be required for device notifications
- **macOS**: Some system access may require elevated permissions

## Q: How do I filter for specific USB devices?

Use the library API to filter events by vendor ID, product ID, or device class. See [Library API](Library-API) for examples.

## Q: The CLI does not show any events!

**Linux:**

- Ensure you have the correct udev rules
- Try running with `sudo`
- Check kernel logs for errors

**Windows:**

- Ensure you have administrator privileges
- Check Device Manager for device status

**macOS:**

- Check system permissions
- Try running with `sudo` if needed

## Q: How do I run tests?

Run:

```bash
cargo test
```

## Q: Where can I find more examples?

See [Usage](Usage).
