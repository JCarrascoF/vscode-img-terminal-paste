# Changelog

All notable changes to **Img Terminal Paste** will be documented in this file.

## [0.1.3] - 2026-12-04

### Fixed

- Detect additional clipboard image types (`WEBP`, `AVIF`, `JP2`, `TPIC`, `PICT` and `«class …»`/`… picture` formats) so more image payloads are forwarded to terminal TUIs via `Ctrl+V`.

## [0.1.2] - 2026-12-03

### Changed

- Update extension icon.
- Upgrade release workflow actions to Node 24 (`actions/checkout` v6, `actions/setup-node` v6, `softprops/action-gh-release` v3).

## [0.1.1] - 2026-12-03

### Changed

- Add extension icon to README header.
- Align install instructions with marketplace publisher.
- Publish the release automatically when a bump PR is merged.
- Fail the marketplace publish step when `VSCE_PAT` is not configured.

## [0.1.0] - 2026-12-03

### Added

- Initial release of Img Terminal Paste for macOS.
- Intercept `Cmd+V` in the VS Code integrated terminal (`terminalFocus && !terminalFindFocused`).
- Paste text normally via `workbench.action.terminal.paste` when text is in the clipboard.
- Detect image data on the macOS clipboard via `osascript -e 'clipboard info'` and forward `Ctrl+V` (`\x16`) to the active terminal for TUI apps and AI agents.
- Extension icon, MIT license, and automated VSIX release workflow.
