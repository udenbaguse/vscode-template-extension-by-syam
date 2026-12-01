# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- Added `a` keyboard shortcut in the CLI language selector to toggle all languages at once.
- Added optional `"language"` field support per hover doc entry and automatic codeblock syntax highlighting matching the active editor language.

### Changed
- Deobfuscated `scripts/merge-docs.js` and `scripts/minify-docs.js` for readability and maintainability.
- Replaced `copy-webpack-plugin` with a built-in `CopyDocsPlugin` in `webpack.config.js`, removed unused `esbuild`, and switched `npm run package` to invoke `@vscode/vsce` on demand via `npx` so `npm install` stays free of deprecation warnings and audit vulnerabilities.
- Updated `hoverProvider.js` codeblock heading from `### Contoh` to `### Example` and updated `README.md`.
- Added `src/docs/docs.json` and `src/docs/docs.min.json` to `.gitignore` and generated `.gitignore` templates.

### Fixed
- Fixed `handleKeypress` crash in `bin/cli.js` when `key` is `undefined`, added `setRawMode` capability check, `SIGINT`/`Ctrl+D` handling, and cursor visibility cleanup.
- Fixed `merge-docs.js` and `docsLoader.js` to ignore `docs.min.json` so deleted hover entries are not resurrected on subsequent builds.
- Fixed prototype lookup bug in `hoverProvider.js` (e.g., hovering `toString` or `constructor` showing `## undefined`) and switched `docsLoader.js` to null-prototype objects.
- Fixed template literal `${...}` detection, multi-language comment handling (Python `#`, HTML/Markdown `<!-- -->`), and added `MAX_SCAN_CHARS` scan bound for large files in `hoverProvider.js`.

## [1.1.1] - 2026-05-24

### Fixed
- Fixed error merger when one doc .json file is present.


## [1.1.0] - 2026-05-24

### Added
- Use `webpack.config.js`, docs build scripts, and `icon.ico` in generated projects and the npm package file list.
- Pointed generated extension manifests to the webpack output at `out/extension.js`.

## [1.0.1] - 2026-05-09

### Changed
- Updated example.json with improved hover documentation examples

## [1.0.0] - 2026-05-09

### Added
- **CLI Generator**: Interactive command-line tool for scaffolding VS Code extension templates
  - Prompts for extension metadata: name, displayName, description, version, publisher, license
  - Optional repository URL configuration
  - Multi-language activation events selection with checkbox interface
  - Supports 16 languages: JavaScript, TypeScript, JavaScript React, TypeScript React, HTML, CSS, SCSS, JSON, Markdown, Python, PHP, Java, C#, C++, Go, Rust
  - Confirmation prompt before overwriting existing files

- **Generated Extension Files**:
  - `package.json`: Complete VS Code extension manifest with user-provided metadata and activation events
  - `src/extension.js`: Extension entry point with hover provider registration
  - `src/hoverProvider.js`: Reusable hover provider supporting multiple languages
  - `src/docsLoader.js`: JSON-based documentation loader from `src/docs` directory
  - `src/docs/example.json`: Example hover documentation data
  - `.vscode/launch.json`: Debug configuration for Extension Host
  - `.vscodeignore`: Packaging ignore rules for vsce
  - `.gitignore`: Standard Node.js and VS Code extension ignore patterns
  - `LICENSE`: Auto-generated license file (supports MIT and custom licenses)
  - `jsconfig.json`: JavaScript configuration with checkJs enabled
  - `README.md`: Starter documentation template

- **Hover Documentation Features**:
  - Markdown-based hover content with title, description, syntax, and example sections
  - JSON-based documentation storage for easy maintenance
  - Language-aware hover provider that respects activation events
  - Smart detection to avoid showing hover inside strings or comments
