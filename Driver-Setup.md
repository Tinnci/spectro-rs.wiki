# Driver Setup

This page explains how to install drivers and set permissions so spectro-rs can access ColorMunki devices.

## Windows (Zadig)

1. Download Zadig from https://zadig.akeo.ie/.
2. Connect your ColorMunki to a USB port.
3. In Zadig: Options -> List All Devices.
4. Select **ColorMunki** in the device list.
5. Choose **WinUSB** as the driver and click **Replace Driver**.
6. After replacing the driver, verify the device appears in Device Manager under USB devices.

Notes:
- If the device still doesn't appear, try a different USB cable/port and re-run Zadig.
- Undoing the replacement requires reinstalling the original vendor driver.

## Linux (udev rules)

To allow non-root access to the USB device, add a udev rule:

1. Create `/etc/udev/rules.d/99-colormunki.rules` with the following content:

```text
SUBSYSTEM=="usb", ATTR{idVendor}=="0765", ATTR{idProduct}=="5020", MODE="0666"
```

2. Reload rules and trigger:

```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

3. Verify the device with `lsusb`. If permissions still block access, reconnect the device.

## macOS

macOS typically does not require additional drivers for ColorMunki devices (uses native HID stack). If the device is not detected, try different USB ports and check System Information > USB.

## Troubleshooting

- Device not detected: try different USB cable/port; verify with `lsusb` (Linux) or Device Manager (Windows).
- Permission denied on Linux: confirm the udev rule is present and reloaded; check ownership and file modes.
- If you need help, see the main [Installation](Installation) page or open an issue at https://github.com/Tinnci/spectro-rs/issues.
