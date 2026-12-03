# AGENTS.md

Follow all branching, commit, validation, and release rules defined in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Agent-Specific Rules

- Never bump versions inside feature or fix PR branches; always perform version bumps in a dedicated `chore/bump-vX.Y.Z` branch from `main` (updating `package.json` and `CHANGELOG.md`) after asking the user for confirmation before applying `npm version <patch|minor|major> --no-git-tag-version`.
- Never create git tags on feature branches; tags (`vX.Y.Z`) are only created on `main` after merging.
- Validate changes with `node -c extension.js` and `npm run package` before committing.
- Keep all code, comments, commit messages, and technical documentation in English, except `README.md` (Spanish, primary) paired with `README.en.md` (English).
