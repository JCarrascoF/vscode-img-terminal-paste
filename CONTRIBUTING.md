# Contributing

## Development & Local Testing

1. Symlink the repo into your VS Code extensions folder:
   ```bash
   ln -s "$(pwd)" ~/.vscode/extensions/jcarrascof.img-terminal-paste-0.1.0
   ```
2. Reload VS Code (`Cmd+Shift+P` → `Developer: Reload Window`) after making changes.
3. Validate syntax and packaging before committing:
   ```bash
   node -c extension.js
   npm run package
   ```

## Branching & Commits

- Never push directly to `main`. Open a PR from a branch:
  - `feat/<scope>` — new functionality
  - `fix/<scope>` — bug fixes
  - `docs/<scope>` — documentation only
  - `chore/<scope>` — tooling, CI, or release bumps
- Keep commits atomic using imperative lowercase messages (`<type>(<scope>): <desc>` or `<type>: <desc>`).

## Versioning & Releases

`package.json` (`version`) is the single source of truth. Follow SemVer:

- `patch` (`0.1.x`): bug fixes or minor compatibility adjustments.
- `minor` (`0.x.0`): backward-compatible features or configuration options.
- `major` (`1.0.0`, `2.0.0`): first stable release or breaking changes (e.g., default keybinding or minimum VS Code version).
- No bump required: changes affecting only `README.md`, docs, or `.github/`, unless a new release is intentionally cut (e.g., to update the published Marketplace README/icon or trigger a release).

### Release Flow

1. After merging feature/fix PRs into `main`, create a dedicated bump branch from `main` (e.g. `chore/bump-vX.Y.Z`) and open a PR (**without** creating a git tag):
   ```bash
   git checkout main && git pull
   git checkout -b chore/bump-vX.Y.Z
   npm version <patch|minor|major> --no-git-tag-version
   # Update CHANGELOG.md with the release notes for vX.Y.Z
   git add package.json CHANGELOG.md
   git commit -m "chore(release): bump to vX.Y.Z"
   ```
2. Merging the bump PR into `main` automatically creates and pushes the `vX.Y.Z` tag and triggers [`.github/workflows/release.yml`](.github/workflows/release.yml), which builds the `.vsix`, publishes to the Visual Studio Marketplace, and creates a GitHub Release. The publish step fails the workflow if the `VSCE_PAT` secret is not configured. The `push: tags: 'v*'` trigger remains as a fallback for manual tag pushes.
