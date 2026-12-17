# App Store Preflight | Catch App Store Rejections Before Apple Does

<p align="center">
  <img src="assets/banner.svg" alt="App Store Preflight: 1,774 checks, 10,916 quotes verified verbatim, 132 guideline sections" width="100%" />
</p>

[![GitHub stars](https://img.shields.io/github/stars/ilan-uzan/app-store-preflight?style=for-the-badge&logo=github&label=Stars&color=gold&labelColor=24292f)](#star-history)
[![Latest release](https://img.shields.io/github/v/tag/ilan-uzan/app-store-preflight?label=release&style=for-the-badge&labelColor=24292f&color=0969da)](CHANGELOG.md)
[![validate](https://img.shields.io/github/actions/workflow/status/ilan-uzan/app-store-preflight/validate.yml?branch=main&label=validate&style=for-the-badge&labelColor=24292f)](https://github.com/ilan-uzan/app-store-preflight/actions/workflows/validate.yml)
[![Checks: 1,774](https://img.shields.io/badge/checks-1%2C774-18794e?style=for-the-badge&labelColor=24292f)](#whats-covered)
[![App Review Guidelines: Oct 16, 2026](https://img.shields.io/badge/guidelines-Oct%2016%2C%202026-0969da?style=for-the-badge&logo=apple&logoColor=white&labelColor=24292f)](https://developer.apple.com/app-store/review/guidelines/)
[![License: MIT](https://img.shields.io/badge/License-MIT-18794e?style=for-the-badge&labelColor=24292f)](#license)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=for-the-badge&labelColor=24292f)](#installation)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-ilanuzan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=24292f)](https://buymeacoffee.com/ilanuzan)

App Store Preflight is a Claude Code plugin that reviews your app against **every App Store Review Guideline** and **every App Store Connect submission requirement** before you submit. It marks each of its **1,774 checks** ✅ or ❌ with `file:line` evidence from your code, compares your App Store Connect listing with the app, and then **fixes what fails**.

**Every check quotes Apple word for word.** The source texts ship with the repo, and CI fails if any of the 10,916 quoted passages doesn't appear in them verbatim. Nothing comes from memory, blog posts or "I heard App Review rejects…".

> [!TIP]
> Already using Claude Code? Run `/plugin marketplace add ilan-uzan/app-store-preflight`, then type `/app-store-preflight` in your app's folder.

### Start here

- [**Install the plugin**](#installation) in two commands.
- [**Run your first preflight**](#usage) and read the [report](#the-report).
- [**Report a rejection preflight missed**](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=missed-rejection.yml). It's the most valuable thing you can share.

### Supported projects

<table>
  <tr>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/swift/F05138" width="24" height="24" align="middle" alt=""> <strong>Swift / SwiftUI</strong></td>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/xcode/147EFB" width="24" height="24" align="middle" alt=""> <strong>Xcode projects</strong></td>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/swift/F05138" width="24" height="24" align="middle" alt=""> <strong>Swift packages</strong></td>
  </tr>
  <tr>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/react/61DAFB" width="24" height="24" align="middle" alt=""> <strong>React Native</strong></td>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/expo/000020" width="24" height="24" align="middle" alt=""> <strong>Expo</strong></td>
    <td align="center" width="200"><img src="https://cdn.simpleicons.org/flutter/02569B" width="24" height="24" align="middle" alt=""> <strong>Flutter</strong></td>
  </tr>
</table>

### About the project

- **Name** · App Store Preflight, a [Claude Code](https://claude.com/claude-code) plugin and standalone skill.
- **Official links** · [GitHub repository](https://github.com/ilan-uzan/app-store-preflight) · [Changelog](CHANGELOG.md) · [Discussions](https://github.com/ilan-uzan/app-store-preflight/discussions)
- **License** · [MIT](LICENSE). Apple's quoted texts in [`source/`](skills/app-store-preflight/source) remain Apple's.
- **Independence** · Community-run and not affiliated with or endorsed by Apple.

<details>
<summary><strong>Release details</strong></summary>

**Current release: v1.2.0.** The release history is in the [CHANGELOG](CHANGELOG.md), and each version is tagged in git (`v1.0.0`, `v1.1.0`, `v1.2.0`).

This README tracks `main`. Changes listed under [Unreleased](CHANGELOG.md#unreleased) ship in the next release.

</details>

## Table of Contents

- [Support the Project](#support-the-project)
- [Why Preflight](#why-preflight)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [The Report](#the-report)
- [What's Covered](#whats-covered)
- [Staying Current](#staying-current)
- [Development](#development)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Community](#community)
- [Credits & Sources](#credits--sources)
- [Top Contributors](#top-contributors)
- [Repo Contributors](#repo-contributors)
- [Star History](#star-history)
- [License](#license)

## Support the Project

App Store Preflight is free and open source. If it saved you a rejection, you can help keep the checks current every time Apple changes its rules.

<a href="https://buymeacoffee.com/ilanuzan">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Support App Store Preflight on Buy Me a Coffee" width="217" />
</a>

- ⭐ **Star the repo** so other developers find it.
- 🚫 **Share a rejection** preflight missed, so the next release catches it.
- 🛠️ **Send a pull request**: see [Contributing](#contributing).

## Why Preflight

A rejection costs you days. You wait in the queue, get back a one-line guideline number, guess what it means, fix it, resubmit and wait again.

Most rejections come from things you could have checked yourself:

- a missing purpose string
- no in-app account deletion
- a paywall without Restore Purchases
- privacy labels that don't match the SDKs you ship
- no demo account for the reviewer
- placeholder text
- a required-reason API missing from the privacy manifest

App Store Preflight checks all of it with one command.

## Features

| | |
|---|---|
| 📜 **Nothing is invented** | Every check quotes Apple, from the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [App Review Help](https://developer.apple.com/help/app-review/), [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) and Apple's developer documentation. CI verifies all **10,916 quoted passages** against the bundled sources. |
| 📚 **Every guideline, not a top 10** | **1,774 checks** in total. They cover all 132 numbered guideline sections (1 to 5.6.4), plus privacy manifests and required-reason APIs, App Privacy labels and ATT, and metadata limits and screenshot specs. They also cover age rating, export compliance, EU DSA trader status, in-app purchase and subscription setup, and account deletion. The rest span Sign in with Apple, purpose strings, TestFlight and build statuses, agreements, tax and banking, pricing and availability, App Clips, Game Center, in-app events and custom product pages. |
| 🔎 **It reads your app first** | A profiler works out what your app actually does: login, subscriptions, user-generated content, kids, health, location, AI. Guidelines that don't apply are marked N/A with a reason instead of padding the report. |
| ⚖️ **Failures are cross-examined** | For every ❌, a separate skeptic agent tries to prove it wrong. Maybe the deletion flow is on another screen, the SDK ships its own manifest, or the purpose string is set in build settings. Only the failures that survive are reported. |
| 🌐 **It checks App Store Connect too** | With Claude in Chrome or the Playwright MCP, a read-only browser agent goes through your listing and compares it with the code. It checks that your privacy labels match the data your code collects and that the IAP product IDs in code exist in App Store Connect. It also checks for a demo account when login is required, an age rating that fits the content, and screenshots for every required size. |
| 🎯 **Backtested on real rejections** | Run against a build that App Review rejected under guideline 5.6 (a paywall "Close" button that opened a discount offer instead of closing), preflight fails that build with `file:line` evidence and passes the fixed resubmission. |
| 🔧 **Then it fixes** | Confirmed code failures are fixed on a new git branch, one fixer at a time. Then the app is rebuilt and every fix is independently re-verified. App Store Connect changes are only proposed, and applied only with your approval. **It never submits for you.** |

## Installation

### Requirements

| Requirement | Why |
| --- | --- |
| [Claude Code](https://claude.com/claude-code) | runs the skill and the multi-agent workflow |
| Python 3.9 or later | runs the scanner and scripts (standard library only, no `pip install`) |
| macOS with Xcode | runs the build and Simulator steps |
| [Claude in Chrome](https://claude.com/chrome) or the [Playwright MCP](https://github.com/microsoft/playwright-mcp) *(optional)* | runs the App Store Connect pass |
| [AXe](https://github.com/cameroncooke/AXe) *(optional)* | lets the Simulator pass tap through your app: `brew install cameroncooke/axe/axe` |

### As a Claude Code plugin (recommended)

```text
/plugin marketplace add ilan-uzan/app-store-preflight
/plugin install app-store-preflight@app-store-preflight
```

### As a standalone skill

```bash
git clone https://github.com/ilan-uzan/app-store-preflight.git
ln -s "$PWD/app-store-preflight/skills/app-store-preflight" ~/.claude/skills/app-store-preflight
```

## Usage

From your app's folder, run:

```text
/app-store-preflight
```

You can also just ask:

> *"Will my app get rejected?"*
> *"Run an App Store preflight."*
> *"Check my app against the App Store guidelines before I submit."*

Preflight asks four questions, then runs in the background:

| Question | Choices |
| --- | --- |
| Mode | audit only, or audit + fix |
| App Store Connect | check the listing in the browser, or skip it |
| Simulator | build and walk the app, or skip it |
| Depth | standard or thorough |

To watch the run, use `/workflows`.

## How It Works

<p align="center">
  <img src="assets/how-it-works.svg" alt="Pipeline: scanner, profiler and planner, then auditors, App Store Connect agent and Simulator run in parallel, then skeptics, fixers, and the report" width="100%" />
</p>

<details>
<summary><strong>Text version of the diagram</strong></summary>

```
                ┌──────────────┐
   your app ──▶ │   scanner    │  Info.plist, purpose strings, entitlements, privacy manifests,
                │  (python)    │  required-reason APIs, SDKs, StoreKit, login, feature signals
                └──────┬───────┘
                       ▼
                ┌──────────────┐
                │   profiler   │  what the app really does → which guidelines apply
                └──────┬───────┘
        ┌──────────────┼──────────────────────────┐
        ▼              ▼                          ▼
 ┌─────────────┐ ┌───────────────┐        ┌───────────────┐
 │ auditors ×N │ │ App Store     │        │ Simulator run │ (optional)
 │ (per check  │ │ Connect agent │        │ build, launch,│
 │  batch)     │ │ (read-only)   │        │ walk flows    │
 └──────┬──────┘ └───────┬───────┘        └───────┬───────┘
        ▼                │                        │
 ┌─────────────┐         │                        │
 │ skeptic per │         │                        │
 │ ❌ and ⚠️    │         │                        │
 └──────┬──────┘         │                        │
        └────────────────┴──────────┬─────────────┘
                                    ▼
                    ┌──────────────────────────────┐
                    │ fixers (sequential) → build  │  audit + fix mode
                    │ → independent re-verify      │
                    └──────────────┬───────────────┘
                                   ▼
                        PREFLIGHT_REPORT.md
```

</details>

| Stage | What it does |
| --- | --- |
| **Scanner** | A dependency-free Python script that reads your project's facts without running any of its code. |
| **Planner** | Skips only the checks whose required features the profile rules out, and records each one as N/A with the reason. |
| **Auditors** | Run in parallel, one per batch of checks, and cite `file:line` evidence. |
| **Skeptics** | Try to overturn each failure and warning before it reaches the report. |
| **Fixers** | Run one at a time on a new branch. Each fix is followed by a rebuild and an independent re-verification. |

> [!IMPORTANT]
> Preflight lowers your rejection risk but doesn't guarantee approval. App Review makes the final call, and the App Store Connect agent never changes or submits anything without your approval.

## The Report

<p align="center">
  <img src="assets/report-example.svg" alt="Example report: NOT READY, one blocking issue under guideline 5.6 with PaywallView.swift:212 as evidence" width="100%" />
</p>

<p align="center"><sub>An example report, modeled on the guideline 5.6 rejection preflight was backtested on. The app name and line number are illustrative.</sub></p>

Each run writes `.preflight/<timestamp>/PREFLIGHT_REPORT.md` in your project. It contains:

- **Status:** ❌ NOT READY, ⚠️ READY AFTER YOU CONFIRM, or ✅ READY TO SUBMIT
- ❌ **Blocking issues:** the guideline, the problem, `file:line` evidence and how to fix it. Failures that point to the same place are grouped into one issue.
- 🔧 **Fixed by preflight:** what changed, in which files, and how to verify it
- 🌐 **Check in App Store Connect** and ✋ **Only you can confirm:** questions about legal, business or content facts that only you can answer
- **Draft notes for App Review**, ready to paste
- **Full checklist:** every check, grouped by guideline

## What's Covered

<details>
<summary><strong>Every area preflight checks, with Apple's source</strong></summary>

| Area | Source |
| --- | --- |
| App Review Guidelines 1 Safety · 2 Performance · 3 Business · 4 Design · 5 Legal, plus Before / After You Submit | [guidelines](https://developer.apple.com/app-store/review/guidelines/) |
| App Review Help: complete review, IAP review, compatible devices, account deletion, purpose strings, screenshots, copycats, appeals | [help/app-review](https://developer.apple.com/help/app-review/) |
| Privacy manifests, required-reason APIs and approved reasons, third-party SDK requirements | [privacy manifest docs](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files) |
| App Privacy details (nutrition labels), App Tracking Transparency | [app privacy details](https://developer.apple.com/app-store/app-privacy-details/) |
| Product page metadata limits, screenshot and preview specifications, App Review Information | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| Submission, age ratings, export compliance, EU DSA trader status, upcoming SDK requirements | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| In-App Purchase and subscription configuration, disclosures, pricing, offers, server notifications | [subscriptions](https://developer.apple.com/app-store/subscriptions/) |
| TestFlight, Beta App Review, build upload and build statuses, app and submission statuses, phased release | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| Agreements, tax, banking, pricing, availability, distribution methods, roles, China and Korea compliance | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| watchOS, iMessage, visionOS, Mac App Sandbox, App Clips, asset packs, Game Center | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| In-app events, custom product pages, accessibility nutrition labels, EULA, medical device declaration | [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) |
| Account deletion, Sign in with Apple, purpose strings, app icons, ATS | [developer docs](https://developer.apple.com/documentation/) |

</details>

## Staying Current

Apple revises the guidelines several times a year. On every run, the skill compares its bundled copy with Apple's live page and warns you if Apple's copy is newer. A weekly [`guidelines-watch`](.github/workflows/guidelines-watch.yml) GitHub Action opens an issue when that happens. `scripts/update_sources.sh` then re-scrapes the sources and diffs them.

## Development

<details>
<summary><strong>Project layout</strong></summary>

```text
app-store-preflight/
├── .claude-plugin/              plugin and marketplace manifests
├── skills/app-store-preflight/
│   ├── SKILL.md                 the skill Claude Code loads
│   ├── references/              the checks: guidelines/ and asc/ (App Store Connect)
│   ├── source/                  Apple's text, scraped verbatim; every quote must appear here
│   ├── scripts/                 scanner, check builder, planner, report renderer, validators
│   └── workflow/preflight.js    the multi-agent workflow
├── workflows/preflight.js       copy of the workflow for the plugin install (CI keeps them identical)
└── tests/                       unittest suite and fixture apps
```

</details>

Run the same checks CI runs:

```bash
skills/app-store-preflight/scripts/validate.sh       # verbatim quotes, unique IDs, well-formed checks, workflow copies match
python3 -I -m unittest discover -s tests -v          # script tests
```

Try the scanner and the checks on your own app:

```bash
python3 -I skills/app-store-preflight/scripts/scan_project.py /path/to/YourApp /tmp/facts.json
python3 -I skills/app-store-preflight/scripts/build_checks.py skills/app-store-preflight/references /tmp/checks.json
python3 -I skills/app-store-preflight/scripts/show_checks.py /tmp/checks.json 5.6-07
```

## Roadmap

Open work is tracked in [issues](https://github.com/ilan-uzan/app-store-preflight/issues). Highlights:

- [x] Read purpose strings from Expo `app.json` ([#1](https://github.com/ilan-uzan/app-store-preflight/issues/1)): merged in [#6](https://github.com/ilan-uzan/app-store-preflight/pull/6), thanks @kaviyarasu-codes
- [ ] Confirm App Store Connect field labels against the live UI ([#3](https://github.com/ilan-uzan/app-store-preflight/issues/3))
- [ ] Show an estimate of agents and time before launching a run ([#4](https://github.com/ilan-uzan/app-store-preflight/issues/4))
- [ ] Review tvOS- and macOS-specific coverage ([#5](https://github.com/ilan-uzan/app-store-preflight/issues/5))
- [x] Make the test suite pass on Windows ([#7](https://github.com/ilan-uzan/app-store-preflight/issues/7)): merged in [#8](https://github.com/ilan-uzan/app-store-preflight/pull/8), thanks @kaviyarasu-codes

## Contributing

Contributions are welcome, and **you don't need to write code to help**. The most valuable input is what App Review actually did.

| You have… | Do this |
| --- | --- |
| 🚫 A rejection preflight didn't catch | [Report a missed rejection](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=missed-rejection.yml). The guideline number and the redacted message are enough. |
| 🤔 A verdict that's wrong | [Report a wrong verdict](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=false-positive.yml) with the check ID. |
| 📜 An Apple change you spotted | [Report an Apple update](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=apple-change.yml). |
| 🛠️ A bit of time and some Python or JavaScript | Pick a [`good first issue`](https://github.com/ilan-uzan/app-store-preflight/labels/good%20first%20issue) or a [`help wanted`](https://github.com/ilan-uzan/app-store-preflight/labels/help%20wanted) issue. |

- **The one rule:** every check must quote Apple's own text, and CI enforces it.
- Follow [`CONTRIBUTING.md`](CONTRIBUTING.md), and run `validate.sh` and the tests before opening a PR.
- Keep PRs small: one check or one fix per PR is perfect. Your first PR can be a single check.

## Community

- [Discussions](https://github.com/ilan-uzan/app-store-preflight/discussions) for questions, ideas and redacted reports.
- [Issues](https://github.com/ilan-uzan/app-store-preflight/issues) for missed rejections, wrong verdicts and reproducible bugs.
- Never post credentials, private app details or App Review reviewer names.

## Credits & Sources

Every check stands on Apple's own documentation:

- **[App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)**: all 132 numbered sections
- **[App Review Help](https://developer.apple.com/help/app-review/)** and **[App Store Connect Help](https://developer.apple.com/help/app-store-connect/)**: submission, metadata, IAP, TestFlight and account requirements
- **[Apple Developer Documentation](https://developer.apple.com/documentation/)**: privacy manifests, required-reason APIs, purpose strings, Sign in with Apple and ATS

Tooling that powers the optional passes:

- **[Claude in Chrome](https://claude.com/chrome)** and **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** drive the read-only App Store Connect pass.
- **[AXe](https://github.com/cameroncooke/AXe)** drives the Simulator pass.

## Top Contributors

Thanks to everyone who has helped make App Store Preflight better, whether by reporting rejections, fixing verdicts or writing code. Merged pull requests are credited in the [CHANGELOG](CHANGELOG.md).

### Community Contributors

| Contributor | Contribution |
| --- | --- |
| <a href="https://github.com/kaviyarasu-codes"><img src="https://github.com/kaviyarasu-codes.png?size=64" width="40" height="40" alt="" /></a><br>[@kaviyarasu-codes](https://github.com/kaviyarasu-codes) | 📱 Expo support: the scanner reads purpose strings from `app.json` ([#6](https://github.com/ilan-uzan/app-store-preflight/pull/6))<br>🪟 Windows support for the test suite ([#8](https://github.com/ilan-uzan/app-store-preflight/pull/8)) |

*Want to be on this list? Pick a [`good first issue`](https://github.com/ilan-uzan/app-store-preflight/labels/good%20first%20issue).*

## Repo Contributors

<a href="https://github.com/ilan-uzan/app-store-preflight/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ilan-uzan/app-store-preflight" alt="Repository contributors" />
</a>

Made with [contrib.rocks](https://contrib.rocks). *(The image may be cached; [view live contributors](https://github.com/ilan-uzan/app-store-preflight/graphs/contributors) on GitHub.)*

## Star History

<a href="https://www.star-history.com/#ilan-uzan/app-store-preflight&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ilan-uzan/app-store-preflight&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ilan-uzan/app-store-preflight&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ilan-uzan/app-store-preflight&type=Date" />
  </picture>
</a>

## License

[MIT](LICENSE) © Ilan Uzan.

Not affiliated with or endorsed by Apple. App Store, App Store Connect, TestFlight and Xcode are trademarks of Apple Inc.
