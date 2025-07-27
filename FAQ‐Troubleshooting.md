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

## Troubleshooting Steps

- Enable debug logging: `RUST_LOG=debug usbwatch-rs ...`
- Check platform-specific documentation
- Review [Development](Development) for build and test instructions

## Advanced Troubleshooting

- Debug async event handling with `tokio-console`
- Use platform-specific tools (e.g., `udevadm` on Linux, Device Manager on Windows)
- Report issues with detailed logs and system information

---

## Navigation

- [← Previous: Development](Development)
- [Next: Changelog →](Changelog)
