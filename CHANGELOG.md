# Changelog

All notable changes to Codex Smart RTL are documented here.

## [Unreleased]

- No unreleased changes.

## [1.8.5] - 2026-12-23

### Added

- **Patch status:** `--status` gives a read-only report of the detected desktop app, app build, RTL patch state/version, backup availability, and the next safe action.
- **Safe reapply:** `--reapply` restores the matching official backup before applying the current patch. Legacy patches without embedded version metadata are identified and can be refreshed.
- **Broader sidebar title support:** current Codex conversation controls are recognized by stable route, data-id, and test-id patterns. Persian, Arabic, and Hebrew titles are right-aligned, while unrelated sidebar controls stay unchanged.

### Fixed

- **Live-bundle protection:** macOS now inspects the actual process list for every process inside the selected app bundle. Patching, restoring, update preparation, and reapply are refused while the app is running.

### Validation

- Source-only test run passes all 79 tests, including status metadata, safe process blocking, Arabic/Hebrew sidebar titles, and unrelated-sidebar-control regression coverage.

## [1.8.1] - 2026-12-14

### Changed

- **Explicit settings panel:** The purple globe button now opens and closes the panel on click. Hover no longer opens it; a visible × button and the Escape key close it. The closed panel is excluded from keyboard navigation.

### Validation

- `npm test` passes all 65 tests, including panel click, close-button, and Escape-key coverage.
- `npm pack --dry-run` produces the publishable v1.8.1 package.

## [1.8.0] - 2026-12-14

### Added

- **Safe macOS update preparation:** `--prepare-update` restores the complete official bundle backup, verifies the publisher signature, then opens ChatGPT for its normal Sparkle update flow. It fails closed if the app is running, a backup is missing or incomplete, or signature verification fails.
- **Widget controls:** Accessible RTL on/off control, explicit Smart detection / Force RTL mode, font presets, text-size control, and a live app/patch status line.

### Fixed

- **macOS ChatGPT 26.1201+ Support:** Preserve all `ElectronAsarIntegrity` entries when refreshing the framework-level integrity digest. Newer builds include `Resources/webview.asar` alongside `Resources/app.asar`; omitting it causes Electron to reject the patched app at launch.

### Validation

- `npm test` passes all 64 tests, including the safe-update success and fail-closed paths.
- `npm pack --dry-run` produces the publishable v1.8.0 package.

## [1.6.5] - 2026-09-26

### Fixed

- **macOS ChatGPT 26.924+ Support**: Fixed launch crash (`Trace/BPT trap: 5`) caused by Electron's new framework-level ASAR integrity validation (#15).
- Automatically patches the Mach-O integrity slot inside `Codex Framework` with the new archive digest.
- Recursively signs all helper applications (`Helpers/*.app`), the framework bundle, and the main app bundle ad-hoc with `disable-library-validation`.
- Upgraded backup and restore (`--restore`) mechanism to preserve official binaries and code signatures, allowing 100% round-trip restoration back to Apple-notarized official OpenAI signature.

### Validation

- `npm test` passes all 51 tests.
- Live macOS integration test on `/Applications/ChatGPT.app` confirmed clean launch, full rendering, and round-trip restore.
- `npm pack --dry-run` produces the publishable v1.6.5 package.

## [1.6.4] - 2026-08-28

### Added

- Support macOS ChatGPT/Codex installations located in the user's `~/Applications` directory alongside system-wide `/Applications` (#8).
- Added a helpful tip in CLI success output and updated documentation in English, Persian, and Arabic regarding official app updates and Sparkle code signature requirements (#6).

### Validation

- `npm test` passes all 48 tests.
- `npm pack --dry-run` produces the publishable v1.6.4 package.

## [1.6.3] - 2026-08-04

### Changed

- The configured Code Font now also applies to Codex terminal rows, which are rendered outside the conversation scope.

### Validation

- Added a payload smoke test for the terminal Code Font rule.
- `npm test` passes all 48 tests.
- `npm pack --dry-run` produces the publishable v1.6.3 package.

## [1.6.2] - 2026-08-04

### Security

- Hardened Windows shortcut creation by invoking PowerShell directly and passing shortcut paths through child-process environment variables. Paths are no longer interpreted as PowerShell source code.

### Added

- Focused regression tests for Windows paths containing quotes, semicolons, hash characters, and spaces.

### Validation

- `npm test` passes all 47 tests.
- `npm pack --dry-run` includes the Windows shortcut helper in the publishable package.

## [1.6.1] - 2026-08-03

### Fixed

- Fixed a false-positive "Please quit ChatGPT before patching" error on macOS caused by the orphaned `codex app-server` helper process. The running-app check now only matches the main Electron process (`Contents/MacOS/`), not unrelated helper binaries under `Contents/Resources/`.

## [1.6.0] - 2026-08-03

### Added

- Smart, per-script RTL detection that handles mixed Arabic, Persian, Hebrew, and LTR content safely.
- LTR isolation for LaTeX and bare arithmetic, correct RTL table handling, and streaming-safe conversation updates.
- Conversation-only RTL scoping so the sidebar, menus, and app chrome retain their native LTR layout.
- A Windows main-process UI-direction fix for correctly positioned window controls on RTL system locales.
- Source modules, a payload build step, unit tests, and a jsdom end-to-end payload smoke test.
- Arabic README documentation alongside the existing English and Persian guides.

### Changed

- README language sections now appear in English, Persian, then Arabic order.

### Security

- Updated the transitive `brace-expansion` dependency from 5.0.7 to 5.0.9 to address high-severity denial-of-service advisories.

### Validation

- `npm test` passes all 40 tests.
- `npm pack --dry-run` produces the expected publishable package.
