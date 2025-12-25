# Calibration

Calibration is required to ensure accurate reflective measurements. The device stores calibration data and spectro-gui provides a calibration wizard.

## When to calibrate

- Before the first measurement with a new device.
- Whenever device performance is questioned.
- After transport or significant environmental changes (temperature, lighting).
- As a routine (daily or weekly) for critical workflows.

## Calibration steps (GUI)

1. Open spectro-gui and connect your ColorMunki.
2. Click the **Calibration** button in the toolbar.
3. Follow on-screen instructions: usually position the device on the white tile and trigger calibration.
4. Allow the wizard to complete; the calibration will be saved automatically.

## Calibration (CLI / library)

If using the library or CLI, call the `calibrate()` method on the discovered device. Example (Rust):

```rust
let mut device = spectro_rs::discover()?;
device.calibrate()?;
```

## Tips

- Warm up the device for a few minutes before calibrating.
- Ensure the white tile (or reference) is clean and free of fingerprints.
- Recalibrate when the measurement mode changes (reflective vs emissive).

## Troubleshooting

- Calibration fails: clean the white tile and retry.
- Calibration unstable: perform several calibrations and compare results; check device hardware.
