# Changelog

All notable changes to App Store Preflight are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The plugin version lives in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json).

Check changes are listed with their check ID, so you can look one up with `scripts/show_checks.py <ID>`.

## [Unreleased]

### Added

- **Expo support:** the scanner reads Info.plist keys and purpose strings from `app.json` (`expo.ios.infoPlist`), so Expo apps no longer show empty purpose strings before prebuild. `app.config.js` and `app.config.ts` are noted but never executed ([#6](https://github.com/ilan-uzan/app-store-preflight/pull/6), closes [#1](https://github.com/ilan-uzan/app-store-preflight/issues/1)). Thanks [@kaviyarasu-codes](https://github.com/kaviyarasu-codes)!
- **IAP-129**: a promotional image must represent the In-App Purchase or offer it promotes. Added from a real rejection of a win-back offer image, and quotes App Store Connect Help. Total checks: **1,774**.

### Fixed

- The test suite passes on Windows: tests open files as UTF-8 instead of the system default encoding ([#8](https://github.com/ilan-uzan/app-store-preflight/pull/8), closes [#7](https://github.com/ilan-uzan/app-store-preflight/issues/7)). Thanks [@kaviyarasu-codes](https://github.com/kaviyarasu-codes)!
- The scanner reads JSON files saved with a UTF-8 byte order mark, which some Windows editors add. Before, such an `app.json` or `package.json` failed to parse.

## [1.2.0] - 2026-10-30

### Added

- Test suite (`tests/`) with a fixture app, covering `scan_project.py`, `build_checks.py`, `plan_checks.py`, `render_report.py` and the verbatim-quote check. CI runs it on every push and pull request ([#2](https://github.com/ilan-uzan/app-store-preflight/issues/2)).

### Changed

- The report groups failed checks that point to the same place into one issue.
- Warnings now show whether a skeptic upheld them, with confirmed warnings listed first.
- The App Store Connect and "only you can confirm" lists are collapsed and show counts.

### Fixed

- The scanner ignored build-setting keys that contain lowercase letters (for example `INFOPLIST_KEY_NSPhotoLibraryUsageDescription`), so purpose strings defined in build settings never reached `facts.json`.

## [1.1.0] - 2026-10-30

### Added

- **5.6-07**: dismiss controls must dismiss, with no upsell behind a "Close" button. It was backtested on a build App Review rejected under 5.6: it fails the rejected build and passes the fixed resubmission.
- The Simulator pass walks real flows with [AXe](https://github.com/cameroncooke/AXe) when it's installed: onboarding, permission prompts with their exact purpose strings, paywall controls, settings and restore.
- `scripts/plan_checks.py`: a profile-based planner that skips a check only when the app's profile rules out every feature the check requires. It records each skipped check as N/A with the reason.
- `**Requires:**` tags on 155 reference units, added only where Apple's own scope limits a unit to apps with a given feature. Each tag was adversarially verified.
- A skeptic also cross-examines App Store Connect failures and warnings, against the browser agent's page snapshot.

### Changed

- Cheaper runs: standard mode uses one skeptic per failure and one shared skeptic for each batch's warnings. On a real subscription app, the planner skipped 180 checks, and a re-run found the same failure with about 25% fewer agents.
- Auditors load their checks by batch number from `checks.json`, so the workflow arguments no longer carry every check ID. A run can also cover a subset of batches.
- Builds go to the run folder (`-derivedDataPath`) instead of the shared DerivedData.
- The profiler must cite what it searched before it rules a feature out.
- Fresh-install walks in the Simulator run only after the developer allows a reinstall, because uninstalling erases that Simulator copy's data.
- The marketplace entry now has a description, which fixes a `claude plugin validate` warning.

### Fixed

- Fix mode keeps only real check IDs from the fixers' results.

## [1.0.0] - 2026-10-30

### Added

- First release: a Claude Code skill and plugin with a multi-agent workflow. It profiles the app, audits it against every App Review Guideline and App Store Connect requirement, and cross-examines every failure.
- The checks quote Apple word for word, and CI verifies every quoted passage against the bundled sources in `skills/app-store-preflight/source/`.
- A read-only App Store Connect pass in the browser (Claude in Chrome or Playwright MCP), and an optional Simulator run.
- Fix mode: confirmed code failures are fixed on a new git branch, then the app is rebuilt and each fix is independently re-verified.
- A weekly `guidelines-watch` action, plus `scripts/update_sources.sh`, to keep the sources current when Apple updates its pages.

[Unreleased]: https://github.com/ilan-uzan/app-store-preflight/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/ilan-uzan/app-store-preflight/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ilan-uzan/app-store-preflight/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ilan-uzan/app-store-preflight/releases/tag/v1.0.0
