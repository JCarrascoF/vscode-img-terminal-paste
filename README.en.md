<p align="center">
  <img src="./icon.png" alt="Img Terminal Paste icon" width="128" height="128">
</p>

<h1 align="center">Img Terminal Paste</h1>

<p align="center">
  <a href="README.md">Español</a> | <strong>English</strong>
</p>

Make `Cmd+V` work seamlessly for **both text and images** in the VS Code integrated terminal on macOS.

## Why

On macOS, VS Code intercepts `Cmd+V` in the integrated terminal (`workbench.action.terminal.paste`) and only handles plain text. Terminal-based AI agents and TUIs that natively read clipboard images on `Ctrl+V` (such as **Pi** or **Claude Code**) never receive the shortcut when you press `Cmd+V`.

Unlike extensions that save clipboard images into your project folder and insert file paths, **Img Terminal Paste** simply forwards `Ctrl+V` when an image is in your clipboard—keeping your workspace clean and letting your terminal app handle the image natively.

## How It Works

When you press `Cmd+V` inside the VS Code integrated terminal (`terminalFocus && !terminalFindFocused`):

1. **Text in clipboard:** Runs the standard `workbench.action.terminal.paste` command.
2. **No text, image in clipboard:** Checks the macOS clipboard via `osascript -e 'clipboard info'` for image data (`PNG`, `TIFF`, `JPEG`, `GIF`, `BMP`, `HEIC`, `HEIF`, `WEBP`, `AVIF`, `JP2`, `TPIC`, `PICT`) and forwards `Ctrl+V` (`\x16`) to the active terminal.
3. **Anything else:** Falls back to `workbench.action.terminal.paste`.

No files are written to your repository, and no `.gitignore` changes are needed.

## Requirements

- **macOS**
- **VS Code** `>= 1.80.0`
- A terminal application / TUI that handles `Ctrl+V` for clipboard image paste

## Installation

### From Visual Studio Marketplace

> Marketplace publishing is pending the first release.

1. Open the **Extensions** view in VS Code (`Cmd+Shift+X`).
2. Search for **Img Terminal Paste** (`JCarrascoF.img-terminal-paste`) and click **Install**.

Or install via CLI:

```bash
code --install-extension JCarrascoF.img-terminal-paste
```

### From `.vsix` package

Download the `.vsix` from [GitHub Releases](https://github.com/JCarrascoF/vscode-img-terminal-paste/releases) or build it locally:

```bash
npx @vscode/vsce package
code --install-extension img-terminal-paste-0.1.0.vsix
```

### From source (local symlink)

```bash
git clone https://github.com/JCarrascoF/vscode-img-terminal-paste.git
ln -s "$(pwd)/vscode-img-terminal-paste" ~/.vscode/extensions/jcarrascof.img-terminal-paste-0.1.0
```

Then reload VS Code (`Cmd+Shift+P` → `Developer: Reload Window`).

## License

[MIT](LICENSE)
