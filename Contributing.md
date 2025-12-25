# Contributing

Thanks for your interest in contributing to spectro-rs! Small contributions like documentation fixes, bug reports, and tests are welcome.

## How to contribute

1. Fork the repository and create a feature branch.
2. Run `cargo fmt` and `cargo clippy` and make sure tests pass (`cargo test`).
3. Open a Pull Request with a clear description and screenshots (if UI-related).

## Development tips

- Use the workspace `cargo` commands to build individual crates, e.g. `cargo run -p spectro-gui`.
- Keep changes scoped and add tests for behavior changes.
- For GUI text changes, update localization files in `crates/spectro-gui/i18n` (FTL files) and run the i18n tooling.

## Code style

- Follow Rust idioms and project conventions.
- Run `cargo fmt` before committing.

## Reporting bugs & feature requests

- Open an issue at https://github.com/Tinnci/spectro-rs/issues and include: environment, steps to reproduce, expected vs actual behavior, and relevant logs.

## License

This project is licensed under GPLv3; by contributing you confirm your contributions are compatible with this license.
