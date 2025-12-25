# Language Settings

spectro-rs and spectro-gui support runtime language switching (English and Simplified Chinese by default).

## Change language (GUI)

1. Open spectro-gui and open Settings.
2. Under Language, choose **Auto**, **English**, or **简体中文 (Chinese)**.
3. The UI updates immediately and the choice is persisted.

## Change language (config)

The theme/config file `spectro_theme.json` in the project root contains a `language` key (default: `"Auto"`). You can change it manually and the GUI will respect the setting on next start.

## Translating

- Localization files live in `crates/spectro-gui/i18n/` (`en-US/` and `zh-CN/` directories).
- To add or update translations, edit the `.ftl` files and open a PR.
- CI runs checks that validate i18n assets.
