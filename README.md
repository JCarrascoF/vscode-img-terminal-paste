<p align="center">
  <img src="./icon.png" alt="Icono de Img Terminal Paste" width="128" height="128">
</p>

<h1 align="center">Img Terminal Paste</h1>

<p align="center">
  <strong>Español</strong> | <a href="README.en.md">English</a>
</p>

Haz que `Cmd+V` funcione sin fricciones tanto para **texto como para imágenes** en la terminal integrada de VS Code en macOS.

## Por qué

En macOS, VS Code intercepta `Cmd+V` en la terminal integrada (`workbench.action.terminal.paste`) y solo gestiona texto plano. Los agentes de IA y TUIs en terminal que leen imágenes del portapapeles de forma nativa con `Ctrl+V` (como **Pi** o **Claude Code**) nunca reciben el atajo cuando pulsas `Cmd+V`.

A diferencia de otras extensiones que guardan las imágenes del portapapeles en la carpeta de tu proyecto e insertan rutas de archivo, **Img Terminal Paste** simplemente reenvía `Ctrl+V` cuando hay una imagen en el portapapeles, manteniendo tu espacio de trabajo limpio y dejando que tu aplicación de terminal gestione la imagen de forma nativa.

## Cómo funciona

Cuando pulsas `Cmd+V` dentro de la terminal integrada de VS Code (`terminalFocus && !terminalFindFocused`):

1. **Texto en el portapapeles:** Ejecuta el comando estándar `workbench.action.terminal.paste`.
2. **Sin texto, con imagen en el portapapeles:** Comprueba el portapapeles de macOS mediante `osascript -e 'clipboard info'` buscando datos de imagen (`PNG`, `TIFF`, `JPEG`, `GIF`, `BMP`, `HEIC`, `HEIF`, `WEBP`, `AVIF`, `JP2`, `TPIC`, `PICT`) y reenvía `Ctrl+V` (`\x16`) a la terminal activa.
3. **Cualquier otro caso:** Recurre a `workbench.action.terminal.paste`.

No se escriben archivos en tu repositorio ni hace falta modificar `.gitignore`.

## Requisitos

- **macOS**
- **VS Code** `>= 1.80.0`
- Una aplicación de terminal / TUI que soporte `Ctrl+V` para pegar imágenes del portapapeles

## Instalación

### Desde Visual Studio Marketplace

> La publicación en el Marketplace está pendiente del primer lanzamiento.

1. Abre la vista de **Extensiones** en VS Code (`Cmd+Shift+X`).
2. Busca **Img Terminal Paste** (`JCarrascoF.img-terminal-paste`) y haz clic en **Install**.

O instálala desde la terminal:

```bash
code --install-extension JCarrascoF.img-terminal-paste
```

### Desde paquete `.vsix`

Descarga el `.vsix` desde [GitHub Releases](https://github.com/JCarrascoF/vscode-img-terminal-paste/releases) o compílalo en local:

```bash
npx @vscode/vsce package
code --install-extension img-terminal-paste-0.1.0.vsix
```

### Desde el código fuente (enlace simbólico local)

```bash
git clone https://github.com/JCarrascoF/vscode-img-terminal-paste.git
ln -s "$(pwd)/vscode-img-terminal-paste" ~/.vscode/extensions/jcarrascof.img-terminal-paste-0.1.0
```

Después recarga VS Code (`Cmd+Shift+P` → `Developer: Reload Window`).

## Licencia

[MIT](LICENSE)
