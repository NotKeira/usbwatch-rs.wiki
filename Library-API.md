# Library API

## Getting Started

Add `usbwatch-rs` as a dependency in your `Cargo.toml`.

## Example: Monitor USB Events

```rust
use usbwatch_rs::{UsbWatcher, UsbDeviceInfo};
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(100);
    let watcher = UsbWatcher::new(tx).unwrap();
    tokio::spawn(async move {
        watcher.start_monitoring().await.unwrap();
    });
    while let Some(event) = rx.recv().await {
        println!("USB event: {}", event);
    }
}
```

## Device Handle Trait

- Use `AsDeviceHandle` to access platform-specific device handles.
- See crate docs for details.
