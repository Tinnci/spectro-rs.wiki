# Architecture

spectro-rs is organized as a small workspace with two main crates:

- `spectro-rs` (core library / `crates/spectro-core`):
  - Device abstraction and the `Spectrometer` trait.
  - Transport layer and device drivers (e.g., `munki.rs` for ColorMunki).
  - Colorimetry engine (XYZ, Lab, TM-30, CCT, Delta E).
  - Persistence for calibration/settings.

- `spectro-gui` (GUI / `crates/spectro-gui`):
  - Built with `egui`/`eframe` for a cross-platform interface.
  - Uses the core library via public types (`BoxedSpectrometer`, `SpectralData`, `Illuminant`, `Observer`).
  - Provides runtime language switching, theme persistence, and visualizations.

## Key design points

- **Trait-based device abstraction**: the `Spectrometer` trait provides a unified interface so new hardware can be added with small adapter code.
- **Transport separation**: low-level USB transport is abstracted for testability and to support multiple backends.
- **Colorimetry engine**: conversions and color metrics are centralized and reused across CLI and GUI.

## Where to explore the code

- `crates/spectro-core/src/device.rs` — `Spectrometer` trait and device interfaces.
- `crates/spectro-core/src/munki.rs` — ColorMunki implementation.
- `crates/spectro-core/src/colorimetry.rs` — Color calculations and constants.
- `crates/spectro-gui/src/app.rs` — UI and settings.

This organization keeps the measurement logic and algorithms testable and independent from the UI.