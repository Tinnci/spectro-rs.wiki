# Theme Settings

spectro-gui supports light and dark themes and persists theme settings between sessions.

## Change theme (GUI)

1. Open spectro-gui and open Settings.
2. Choose between Light or Dark theme.
3. Optionally set automatic theme if your OS has a preferred appearance.

## Configuration

- Theme and language settings are persisted in the app configuration (project-specific storage using `directories` crate).
- `spectro_theme.json` (project root) contains default theme and language; you can edit it directly if needed.

## Tips

- The dark theme is optimized for measurement workflows when ambient light is dim to reduce glare and improve visibility.
- If UI colors appear incorrect, try toggling the theme or restarting the application.
