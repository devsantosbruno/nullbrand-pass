# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/). The version stays `0.x` until an independent security audit (see [SECURITY.md](SECURITY.md)).

## [Unreleased]

## [0.1.2] - 2026-12-31

### Changed
- The package `homepage` is now <https://pass.nullbrand.dev/>.

### Security
- Desktop app: Electron 44.9.0 → 45.8.2. Build tooling: electron-builder 26.18.0, TypeScript 7.1.2, and updated `cross-spawn`, `js-yaml` and `tar` to clear the high and critical `npm audit` findings in `desktop/`.

## [0.1.1] - 2026-10-22

### Added
- Type declarations for the npm package: `nullbrand-pass`, `nullbrand-pass/generator` and `nullbrand-pass/formats` now have a `types` condition and ship their `.d.ts`, usable under `strict` without `@types/node`. The README documents the public surface ("Use as a library").
- A consumer test (`scripts/consumer-types.test.mjs`) packs the project, installs the tarball in an empty project and compiles an import of every entry point; the CI `package` job also checks that the declarations are present and that tests, web sources and the `bin` and `public` declarations stay out.

### Changed
- Repository hardening, no change to the package contents: Dependabot and a high-severity `npm audit` now cover `desktop/`, release tags `v*` are protected by a ruleset and the release checklist is documented (`docs/releasing.md`).
- The branded byte types (`DerivedKey`, `Salt`, …) are declared over a small structural interface instead of `Buffer`, so the public declarations do not depend on Node's types. Types only: the compiled JavaScript is unchanged.

## [0.1.0] - 2026-10-22

First public version: AES-256-GCM vault with scrypt key derivation, local web interface on `127.0.0.1`, CLI, JSON import, encrypted backups and English/Portuguese localization. It also ships the desktop app (installers for macOS on Intel and Apple Silicon, Windows and Linux) and the npm package. The installers are not code-signed: verify them with `SHA256SUMS` (README, "How to verify your download"). The details of the release candidates are under 0.1.0-rc.1 and 0.1.0-rc.2 below.

## [0.1.0-rc.2] - 2026-10-21

Second release candidate: adds the Intel macOS installer missing from rc.1. Published to npm under the `next` tag only.

### Fixed
- The macOS installer is built for both Intel (`x64`) and Apple Silicon (`arm64`) in every build, not only for the architecture of the machine that builds it.

## [0.1.0-rc.1] - 2026-10-21

Release candidate to validate the release pipeline (installers, checksums, signatures). Published to npm under the `next` tag only.

### Added
- Import by file layout, with no source to choose: `import <file.json>` (CLI), `POST /api/import` and a web dialog detect the layout from its structure. Options: destination folder and ignoring the folders of the file. A dry run (`dryRun`) shows what would be imported.
- Unencrypted `.json` export (`export <file.json> --unencrypted`, `POST /api/export`, web dialog), behind the master password and an explicit confirmation, written with mode `0600`.
- Cards are imported as cards instead of notes.
- `nullbrand-pass/formats` subpath export.
- CI on Linux, macOS and Windows, community health files and a release guide.
- Trademark policy (`TRADEMARKS.md`) and written name-conflict review (`docs/trademark-check.md`).
- Release workflow: pushing a `vX.Y.Z` tag verifies, packs and publishes a GitHub release with `SHA256SUMS`, a Sigstore signature and a build provenance attestation. `scripts/release-notes.mjs` checks the tag against `package.json` and `CHANGELOG.md`.
- "How to verify your download" in the README, and `docs/releasing.md` with the versioning and update policy (no update checks).
- Security policy (`SECURITY.md`), CodeQL and Scorecard workflows, coverage thresholds for `crypto` and `vault`, and a package-contents check in CI.
- Tests for the real clipboard and for Windows behavior.
- Desktop app shell (`desktop/`, Electron): runs the existing server and UI in one hardened window with no external browser. `npm run package` in `desktop/` builds an unsigned installer for the host OS. Decision recorded in `docs/adr/0001-desktop-packaging.md`.
- Published to npm (`npx nullbrand-pass`, `npm install -g nullbrand-pass`); the command is `nullbrand-pass` by the release workflow, last and from the checksummed tarball, with a provenance statement and no stored npm token (npm trusted publishing).
- Desktop installers in the release workflow. Signing is switched on with the repository variable `SIGN_RELEASES=true`; without it the installers are unsigned and the release notes say so. Signed: macOS `.dmg` (x64 and arm64) signed with a Developer ID certificate, hardened runtime, notarized and stapled; Windows `.exe` signed with Azure Trusted Signing (OIDC, timestamped); Linux `.AppImage` and `.deb` covered by the Sigstore-signed `SHA256SUMS` and the build attestation. `desktop/scripts/verify-signatures.mjs` fails the release if an installer is unsigned. Key custody and rotation are documented in `SECURITY.md` and `docs/releasing.md`.
- Desktop authentication: a per-launch secret held only by the app's main process is required on every request, and the vault locks on system sleep and screen lock. The browser flow of the CLI is unchanged.

### Changed
- The web interface code is split into `app.ts` (composition), `features/` (one per area) and `ui/` (reusable components: confirm dialog, popup menu, icons, reveal toggle). Same screens and behavior. `npm run check` now also rejects `innerHTML`, `eval` and inline styles under `src/web/`.
- The import response now carries `ignored` and `warnings`.
- Removed wording that positioned the project against another product, and the matching npm keyword.
- The code base is TypeScript, compiled to `dist/`, with typed API payloads and runtime guards.

### Fixed
- Editing a stored SSH key item no longer generates a new key that replaces the stored one in the form.
- Locking the vault (button, idle lock, session end) now clears the edit form, so a password, card number or SSH private key typed or loaded there does not stay in the page.
- The test suite passes on Windows checkouts with CRLF line endings; `.gitattributes` keeps LF on every OS.

### Removed
- The import command, route and subpath that named a specific source; use `import <file.json>` and `POST /api/import`.

### Fixed
- Copying to the clipboard on Windows no longer adds a byte order mark to the text.
- README pointed to a non-existent `public/i18n.js`; the language list lives in `src/shared/i18n.ts`.
- `SECURITY.md` referred to an e-mail address that does not exist; reports go through GitHub private vulnerability reporting.
