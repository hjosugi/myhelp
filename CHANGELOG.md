# Changelog

<!-- markdownlint-disable MD024 -->

All notable user-visible changes to MyHelp are recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
MyHelp is still pre-1.0, so minor versions may change public behavior.

## [Unreleased]

## [0.9.2-alpha.1] - 2026-12-26

- Update vulnerable frontend and Rust dependencies.

## [0.9.1] - 2026-10-24

- Update reviewed frontend and Rust dependencies and include the verified GLib soundness backport.

## [0.9.0] - 2026-09-25

### Added

- Add Japanese to the desktop editor. The editor follows the operating-system
  language, and a **Language** menu overrides it. All labels, accessible names,
  status messages, confirmations, conflict banners, and onboarding are
  translated; storage errors show a translated label followed by the original
  detail. Missing translations fall back to English.
- Localize CLI error lines on stderr and the `pick` prompt from `MYHELP_LANG`,
  `LC_ALL`, `LC_MESSAGES`, `LANG`, or the operating-system language. Stdout,
  JSON, `--help`, completion scripts, and exit codes do not change with the
  locale.
- Document locale selection, fallback rules, Japanese typography, and a
  translator guide in `docs/localization.md`.
- Add opt-in Git sync for a vault: `myhelp sync status|enable|disable|commit|
  pull|push` runs the installed Git without handling credentials, commits new
  pages only with `--include-new`, keeps conflict copies and recovery files out
  of Git, and never force-pushes, rebases, or resolves conflicts. ADR 0004
  records the credential, privacy, and conflict boundaries.

### Changed

- Search now matches every whitespace-separated term anywhere in a page's
  topic, title, or content instead of one exact phrase, treats the ideographic
  space as a separator, and folds full-width ASCII, so mixed Japanese and
  English queries such as `git ブランチ` find pages.

### Distribution status

This is a prerelease. Distribution channels are unchanged from 0.8.0: tested
CLI archives are the binary download channel, and native desktop bundles remain
explicitly unsigned evaluation artifacts. The optional `myhelp sync` commands
need Git on `PATH`; nothing else requires it.

## [0.8.0] - 2026-09-24

### Added

- Add a versioned manifest, portable-path and safety-label checks, and
  cross-platform CLI integration coverage for the language workflow starter
  pack.
- Document a machine-independent personal Nix overlay pattern and keep
  framework-specific workflows in separate optional packs.

### Changed

- Run the frontend test suite on Vitest 5, which requires Node.js 22 or newer
  for development. Release assets and runtime behavior are unchanged.
- Move the transitive undici and postcss development dependencies to patched
  releases.

### Fixed

- Accept several commands under one example description in
  `myhelp tldr validate`. tealdeer renders them, so rejecting them made
  validation stricter than the client the pages are written for. Such a block
  counts as one example rather than one per command; a command with no
  description above it at all is still reported.
- Prevent `uv init` from downloading Python in the starter command by using
  `--no-python-downloads`; `--no-pin-python` only controls `.python-version`.
- Require dependency-update examples to tell readers to review generated
  lockfile or module-file changes.

### Distribution status

This is a prerelease. Distribution channels are unchanged from 0.7.0: tested
CLI archives are the binary download channel, and native desktop bundles remain
explicitly unsigned evaluation artifacts.

## [0.7.0] - 2026-07-19

### Added

- Add tested CLI release archives for Linux x64, macOS Apple Silicon, and
  Windows x64 with stable target-based names.
- Add clean archive install/use/uninstall checks, native desktop bundle
  install/uninstall checks, SHA-256 checksums, an SPDX JSON source SBOM, and
  GitHub artifact provenance.
- Add a gated tag workflow that assembles a draft, uploads the complete asset
  set, and only then publishes a prerelease.
- Add cargo-binstall metadata matching the tested CLI archive layout.
- Document the release decision, signing-key threat model, channel lifecycle,
  rollback boundary, and maintainer release procedure.

### Changed

- Keep CLI archives and desktop bundles visibly separate. Desktop filenames
  retain an `unsigned` marker until operating-system signing and notarization
  are deployed.
- Treat only channels whose exact artifact and removal path pass CI as
  advertised channels.

### Fixed

- Reject release archives with extra entries, tampered or malformed checksum
  manifests, internal dependency version drift, and invalid SemVer
  prerelease identifiers.
- Connect release tags to the native build, assembly, attestation, draft
  verification, and prerelease publication jobs instead of leaving the
  release contract as unused tooling.

### Security

- Pin the SBOM, artifact-download, provenance-attestation, and Nix installer
  actions to reviewed commit SHAs.
- Disable package and compiler caches in the workflow that also publishes tags
  so a release cannot restore runtime state written by a less-trusted run.
- Keep signing credentials out of pull-request and ordinary `main` jobs;
  publishing receives only scoped GitHub permissions after every build and
  smoke check succeeds.

### Distribution status

This is a prerelease. The CLI archives are the first tested binary download
channel. Native desktop bundles are attached as explicitly unsigned evaluation
artifacts and may trigger operating-system warnings; they are not yet an
advertised desktop installation channel.

## [0.6.0] - 2026-07-19

### Added

- Add a safe, typed navi conversion preview and honest compatibility boundaries
  for navi, cheat, and pet.

## [0.5.0] - 2026-07-19

### Added

- Add loss-aware tldr validation, import, export, and tealdeer interoperability.

## [0.4.0] - 2026-07-19

### Added

- Add terminal rendering, paging, fuzzy selection, JSON output, completions,
  portable editor parsing, and stable exit behavior.

## [0.3.0] - 2026-07-19

### Added

- Add the full desktop editor workflow, semantic design tokens, keyboard and
  screen-reader behavior, recoverable deletion, and vault switching.

## [0.2.2] - 2026-07-19

### Added

- Add unsigned native desktop packaging smoke builds on Linux, macOS, and
  Windows.

## [0.2.1] - 2026-07-19

### Added

- Add the desktop CSP, narrow Tauri capabilities, inert Markdown rendering,
  resource limits, and desktop threat model.

## [0.2.0] - 2026-07-19

### Added

- Add revision-aware atomic storage, conflict recovery, vault watching, and
  cross-platform link and traversal defenses.

## [0.1.1] - 2026-07-19

### Added

- Add the original MyHelp brand mark, generated native icons, and asset checks.

## [0.1.0] - 2026-07-19

### Added

- Add the initial local-first Rust core, CLI, Tauri desktop scaffold, Nix
  development environment, and plaintext format contract.

[Unreleased]: https://github.com/hjosugi/myhelp/compare/v0.9.0...HEAD
[0.9.0]: https://github.com/hjosugi/myhelp/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/hjosugi/myhelp/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/hjosugi/myhelp/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/hjosugi/myhelp/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/hjosugi/myhelp/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/hjosugi/myhelp/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/hjosugi/myhelp/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/hjosugi/myhelp/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/hjosugi/myhelp/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/hjosugi/myhelp/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/hjosugi/myhelp/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/hjosugi/myhelp/releases/tag/v0.1.0
