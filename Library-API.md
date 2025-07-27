# Library API

## Getting Started

Add `usbwatch-rs` to your project:

```bash
cargo add usbwatch-rs
```

## Example: Monitor USB Events

```rust
use usbwatch_rs::{UsbWatcher, UsbDeviceInfo, AsDeviceHandle};
use tokio::sync::mpsc;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let (tx, mut rx) = mpsc::channel(100);
    let watcher = UsbWatcher::new(tx)?;
    tokio::spawn(async move {
        watcher.start_monitoring().await.unwrap();
    });
    while let Some(event) = rx.recv().await {
        println!("USB event: {}", event);
        // Platform-specific handle example
        match event.as_device_handle() {
            #[cfg(target_os = "linux")]
            usbwatch_rs::DeviceHandle::Linux { sysfs_path, device_node } => {
                println!("Linux sysfs path: {}", sysfs_path);
                if let Some(node) = device_node {
                    println!("Device node: {}", node);
                }
            }
            #[cfg(target_os = "windows")]
            usbwatch_rs::DeviceHandle::Windows { instance_id, interface_path } => {
                println!("Windows instance ID: {}", instance_id);
                if let Some(path) = interface_path {
                    println!("Interface path: {}", path);
                }
            }
            #[cfg(target_os = "macos")]
            usbwatch_rs::DeviceHandle::Macos { device_id } => {
                println!("macOS device ID: {}", device_id);
            }
            _ => println!("No platform-specific handle available"),
        }
    }
    Ok(())
}
```

## Device Handle Trait

- Use `AsDeviceHandle` to access platform-specific device handles.
- See crate documentation for details.

## Advanced Library Usage

- Integrate with async logging systems
- Filter events by device type or vendor
- Use in GUI applications

---

## Navigation

- [← Previous: Usage](Usage)
- [Next: Development →](Development)
