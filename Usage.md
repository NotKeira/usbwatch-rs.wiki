# Usage

## Command-Line Usage

Monitor USB devices in real time:

```bash
usbwatch
```

Output events in JSON format:

```bash
usbwatch --json
```

Log events to a file:

```bash
usbwatch --logfile usb-events.log
```

Install the tool:

```bash
cargo install usbwatch-rs
usbwatch install
```

Uninstall the tool:

```bash
usbwatch uninstall
```

Add as a library:

```bash
cargo add usbwatch-rs
```

## Output Formats

- Plain text (default, colored if supported)
- JSON (`--json`)

## Example Output

Plain text:

```
🔌 Linux 6.1.0-37-amd64 xhci-hcd xHCI Host Controller | VID: 1d6b PID: 0003 | Serial: 0000:0b:00.0 | Event: Connected | 2025-07-27 23:32:59.715578588 UTC
```

JSON:

```
{"device_name":"SanDisk Ultra USB 3.0","vendor_id":"0781","product_id":"5583","serial_number":"4C530001234567891234","timestamp":"2025-07-27T10:30:15.123456789Z","event_type":"Connected"}
```

## Advanced Usage

- Use with systemd or as a background service
- Combine with other tools (e.g., `jq` for JSON parsing)
- Custom logging scripts

---

## Navigation

- [← Previous: Installation](Installation)
- [Next: Library API →](Library-API)
