# Color Analysis

This page explains the common colorimetric outputs provided by spectro-rs and how to interpret them.

## Key concepts

- **Spectral Power Distribution (SPD)**: The raw spectral measurement across wavelength bands.
- **CIE XYZ**: A device-independent tristimulus representation computed from SPD and chosen illuminant/observer.
- **CIE L*a*b***: Perceptually uniform coordinates derived from XYZ (good for color difference measurements).
- **Correlated Color Temperature (CCT)**: A measure of the color appearance of a light source (in Kelvins).
- **Delta E**: A numeric representation of color difference between two colors (supports CIE76 and CIEDE2000 methods).

## Typical workflow

1. Acquire a spectral measurement (Reflective, Emissive or Ambient).
2. Convert SPD to XYZ using a chosen Illuminant & Observer (e.g., D65 + 2°).
3. Convert XYZ to L*a*b* for reporting and comparison.
4. Use Delta E (e.g., CIEDE2000) to quantify differences between two L*a*b* values.

## Using in code

The library exposes conversion utilities (see `SpectralData::to_xyz` and `XYZ::to_lab` and `illuminant`/`observer` enums). Example:

```rust
let xyz = spectrum.to_xyz();
let lab = xyz.to_lab(spectro_rs::colorimetry::illuminant::D65_2);
let dE = spectro_rs::colorimetry::delta_e::ciede2000(&lab1, &lab2);
```

## Notes
- Choose the illuminant and observer appropriate for your application (D65/2° is commonly used for displays and sRGB workflows; D50 is common in printing/ICC workflows).
- For perceptual comparisons in industry workflows, prefer CIEDE2000 for better agreement with human perception.

For more details, see the API Reference and the `crates/spectro-core` documentation on docs.rs.
