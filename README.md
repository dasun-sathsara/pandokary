# pandokary

<p align="center">
  <img src="assets/pandokary-icon.svg" width="96" alt="pandokary icon">
</p>

<p align="center"><strong>Render Markdown documents with Pandoc using a polished, self-contained reader.</strong></p>

<p align="center">
  <a href="https://github.com/dasun-sathsara/pandokary/actions"><img src="https://img.shields.io/github/actions/workflow/status/dasun-sathsara/pandokary/ci.yml?branch=main&label=CI" alt="CI status"></a>
  <a href="https://github.com/dasun-sathsara/pandokary/blob/main/LICENSE"><img src="https://img.shields.io/github/license/dasun-sathsara/pandokary" alt="License"></a>
</p>

pandokary (pdy) turns Markdown into readable HTML with Pandoc, bundled themes, responsive controls, and optional offline assets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/preview-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/preview-light.svg">
  <img src="docs/screenshots/preview-light.svg" alt="pandokary rendered document preview">
</picture>

## Highlights

- Six built-in themes with matching Mermaid palettes
- Responsive reader controls, diagrams, code, math, and reading time
- cdn and offline asset modes
- Embedded runtime assets with PDY_ASSETS_DIR override
- Safe exports that preserve existing files, permissions, and symlinks
- Markdown formatting through dprint by default

## Install

### Unix

~~~sh
git clone https://github.com/dasun-sathsara/pandokary.git
cd pandokary
./scripts/install.sh
~~~

### Windows

~~~powershell
git clone https://github.com/dasun-sathsara/pandokary.git
cd pandokary
.\scripts\install_windows.ps1
~~~

The installers check for Git, Go 1.21+, Pandoc, and dprint, then install pdy to a user-local directory.

## Use

~~~sh
pdy notes.md
pdy notes.md --asset-mode offline
pdy notes.md --no-fmt
~~~

Use --embed with cdn mode for a self-contained export. Use --no-embed with offline mode to keep other embeddable resources external.

Relative images and attachments resolve from the source Markdown directory. Exports are staged and replaced only after Pandoc succeeds.

## Development

~~~sh
go test ./...
npm test
~~~

Browser checks require Go, Pandoc, and agent-browser:

~~~sh
npm run check:mermaid
npm run check:mermaid -- --offline
~~~

See [CONTRIBUTING.md](CONTRIBUTING.md) for project conventions.

## Themes

Lumina · Porcelain · Parchment · Obsidian · Midnight Fjord · Evergreen

## License

See [LICENSE](LICENSE).