# Installation Guide

This guide will help you set up **spectro-rs** on your system.

## Prerequisites

Before installing, ensure you have the following:
- **Rust Toolchain**: Install from [rustup.rs](https://rustup.rs/).
- **Git**: To clone the repository.

## Platform Specific Setup

### Windows
Windows requires a specific USB driver to communicate with the ColorMunki.
1. Download [Zadig](https://zadig.akeo.ie/).
2. Connect your ColorMunki.
3. In Zadig, go to `Options` -> `List All Devices`.
4. Select `ColorMunki` from the dropdown.
5. Select `WinUSB` as the driver and click `Replace Driver`.
6. See [Driver Setup](Driver-Setup) for more details.

### Linux
On Linux, you need to grant permissions to access the USB device.
1. Create a udev rule file: `/etc/udev/rules.d/99-colormunki.rules`.
2. Add the following line:
   ```text
   SUBSYSTEM=="usb", ATTR{idVendor}=="0765", ATTR{idProduct}=="5020", MODE="0666"
   ```
3. Reload udev rules: `sudo udevadm control --reload-rules && sudo udevadm trigger`.

### macOS
No special drivers are usually required for macOS as it uses the native HID/USB stack.

## Building from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/Tinnci/spectro-rs.git
   cd spectro-rs
   ```

2. Build the project:
   ```bash
   cargo build --release
   ```

3. Run the GUI:
   ```bash
   cargo run --release -p spectro-gui
   ```

## Using as a Library

Add this to your `Cargo.toml`:
```toml
[dependencies]
spectro-rs = "0.3.4"
```
