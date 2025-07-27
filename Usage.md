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
usbwatch install
```

Uninstall the tool:

```bash
usbwatch uninstall
```

## Output Formats

- Plain text (default)
- JSON (`--json`)

## Example Output

Plain text:

```
[2025-07-27 10:30:15 UTC] CONNECTED - SanDisk Ultra USB 3.0 (VID: 0781, PID: 5583) Serial: 4C530001234567891234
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
