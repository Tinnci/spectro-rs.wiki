# API Reference

Full API documentation is available on https://docs.rs/spectro-rs. This page summarizes the most commonly used types and quick examples.

## Quick example

```rust
use spectro_rs::{discover, MeasurementMode};

fn main() -> spectro_rs::Result<()> {
    let mut device = discover()?; // Auto-discover connected spectrometer
    let info = device.info()?;
    println!("Found: {} ({})", info.model, info.serial);

    // Calibrate for reflective measurements if needed
    device.calibrate()?;

    // Take a measurement
    let spectrum = device.measure(MeasurementMode::Reflective)?;

    // Convert to XYZ and L*a*b*
    let xyz = spectrum.to_xyz();
    let lab = xyz.to_lab(spectro_rs::colorimetry::illuminant::D65_2);
    println!("L*={:.2}, a*={:.2}, b*={:.2}", lab.l, lab.a, lab.b);
    Ok(())
}
```

## Important types

- `discover()`: Auto-discovers and connects to the first supported spectrometer, returning a boxed `Spectrometer`.
- `Spectrometer` trait: unified interface implemented by hardware drivers (discover, info, calibrate, measure, etc.).
- `MeasurementMode`: `Reflective`, `Emissive`, `Ambient` — used when calling `measure`.
- `SpectralData` methods: conversions such as `to_xyz`, `to_xyz_ext` (which takes an `Illuminant` and `Observer`).
- `XYZ` methods: `to_lab` (takes a white point XYZ).
- `Illuminant` & `Observer` enums: select white points and CMFs used for conversions.

## Where to find more

- Full API docs: https://docs.rs/spectro-rs
- Examples and CLI: `crates/spectro-core/README.md`

If you need a specific code snippet or API detail, ask and I can add it here.