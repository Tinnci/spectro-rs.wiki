# Getting Started with spectro-gui

**spectro-gui** is the graphical interface for the spectro-rs project. It provides a user-friendly way to perform color measurements and analyze spectral data.

## Launching the App

If you have built the project from source, you can run the GUI using:
```bash
cargo run --release -p spectro-gui
```

## Interface Overview

The application is divided into several key areas:

1. **Toolbar**: Contains device connection status and main action buttons.
2. **Spectral Plot**: A live view of the measured spectral power distribution (SPD).
3. **Color Information**: Displays calculated values like CIE L*a*b*, XYZ, and CCT.
4. **Settings Sidebar**: Configure language, theme, and colorimetry standards.

## Your First Measurement

Follow these steps to take your first measurement:

1. **Connect Device**: Plug in your ColorMunki. The status indicator should turn green.
2. **Calibrate**: Click the **Calibration** button. Follow the on-screen instructions to rotate the dial to the white tile position.
3. **Select Mode**: Choose between **Reflective**, **Emissive**, or **Ambient** mode.
4. **Measure**: Press the measurement button on the device or click **Measure** in the UI.

## Tips for Success

- **Warm up**: Let the device warm up for a few minutes for the most stable readings.
- **Cleanliness**: Ensure the white tile and the device lens are clean.
- **Positioning**: For emissive measurements, ensure the device is flat against the screen to avoid light leakage.

Next: [Calibration Guide](Calibration)
