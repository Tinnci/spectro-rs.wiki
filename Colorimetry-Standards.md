# Colorimetry Standards

This page explains the available illuminants and observers used in spectro-rs and when to choose them.

## Illuminants

- **D65**: Daylight (6500 K). Common for sRGB and display workflows.
- **D50**: Daylight (5000 K). Common for print/ICC workflows and viewing conditions.
- **A**: Incandescent (tungsten) illuminant.
- **F2, F7, F11**: Standard fluorescent illuminants used in some industry workflows.

## Observers

- **CIE 1931 2° (2-degree)**: Standard small-field observer; typically used for color of small patches and displays.
- **CIE 1964 10° (10-degree)**: Large-field observer for larger samples or viewing conditions > 4°.

## Choosing options

- Displays and sRGB workflows: **D65 + 2°**.
- Printing and ICC profiles: **D50 + 2°** (ICC PCS uses D50 white point internally).
- Lighting analysis: choose the illuminant closest to the real-world light source or measure the ambient SPD.

## How to change

- In the GUI: Settings -> Illuminant / Observer selection.
- Programmatically: pass `Illuminant` and `Observer` to conversion functions such as `SpectralData::to_xyz_ext` and `to_lab`.

Example:

```rust
let xyz = spectrum.to_xyz_ext(spectro_rs::Illuminant::D65, spectro_rs::Observer::CIE1931_2);
let lab = xyz.to_lab(spectro_rs::colorimetry::illuminant::D65_2);
```

## Notes

- Be consistent: when comparing measurements, use the same illuminant and observer for all conversions.
- The library provides standard CMFs and weighting factors for conversions (ASTM E308 weighting for reflectance measurements).
