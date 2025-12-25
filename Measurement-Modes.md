# Measurement Modes

spectro-rs supports three primary measurement modes. Choose the mode that matches your target and measurement intent.

## Reflective
- Measures reflected light from a surface (paper, printed patches, textiles).
- Requires calibration with a white tile for accurate absolute reflectance.
- Typical use cases: color profiling of prints and materials.

## Emissive (Display)
- Measures spectral power distribution from emissive sources (monitor, phone screen).
- Device must be pressed flat against the screen to avoid light leakage.
- Typical use cases: display calibration, gamut analysis.

## Ambient
- Measures ambient light conditions in the environment.
- Useful for evaluating room lighting or measuring illuminant SPD.

## Measurement parameters and tips
- Integration time and averaging will affect accuracy and noise — use higher integration time or averages in low-light situations.
- For emissive measurements, ensure the device is aligned and contact is firm.
- For reflective measurements, use the white tile for calibration and avoid external light contamination.

## Programmatic usage
- Use `MeasurementMode::Reflective`, `MeasurementMode::Emissive`, or `MeasurementMode::Ambient` when calling `device.measure(mode)` (see API Reference).

Example (Rust):

```rust
let mut device = spectro_rs::discover()?;
let spec = device.measure(spectro_rs::MeasurementMode::Emissive)?;
```