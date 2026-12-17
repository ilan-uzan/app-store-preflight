<div align="center">

# 🛫 App Store Preflight

**Catch App Store rejections before Apple does.**

A Claude Code plugin and multi-agent workflow that reviews your app against **every App Store Review Guideline** and **every App Store Connect submission requirement**. It marks each check ✅ or ❌ with evidence from your code, compares your App Store Connect listing with the app, and then **fixes what fails**.

[![validate](https://github.com/ilan-uzan/app-store-preflight/actions/workflows/validate.yml/badge.svg)](https://github.com/ilan-uzan/app-store-preflight/actions/workflows/validate.yml)
[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Filan-uzan%2Fapp-store-preflight%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=blue)](CHANGELOG.md)
[![Guidelines](https://img.shields.io/badge/App%20Review%20Guidelines-Oct%2016%2C%202026-blue)](https://developer.apple.com/app-store/review/guidelines/)
![Checks](https://img.shields.io/badge/checks-1%2C774-success)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![GitHub stars](https://img.shields.io/github/stars/ilan-uzan/app-store-preflight?style=social)](https://github.com/ilan-uzan/app-store-preflight/stargazers)

[Quick start](#quick-start) ·
[How it works](#how-it-works) ·
[What's covered](#whats-covered) ·
[Contributing](#contributing) ·
[Changelog](CHANGELOG.md)

</div>

---

## Table of contents

- [Why](#why)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [How it works](#how-it-works)
- [The report](#the-report)
- [What's covered](#whats-covered)
- [Staying current](#staying-current)
- [Development](#development)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Contributors](#contributors)
- [License](#license)
- [Disclaimer](#disclaimer)

## Why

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
| 📜 **Nothing is invented** | Every check quotes Apple word for word, from the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [App Review Help](https://developer.apple.com/help/app-review/), [App Store Connect Help](https://developer.apple.com/help/app-store-connect/) and Apple's developer documentation. The scraped source texts ship in [`source/`](skills/app-store-preflight/source), and CI fails if any of the **10,916 quoted passages** doesn't appear in them verbatim. |
| 📚 **Every guideline, not a top 10** | **1,774 checks** in total. They cover all 132 numbered guideline sections (1 to 5.6.4), plus privacy manifests and required-reason APIs, App Privacy labels and ATT, and metadata limits and screenshot specs. They also cover age rating, export compliance, EU DSA trader status, in-app purchase and subscription setup, and account deletion. The rest span Sign in with Apple, purpose strings, TestFlight and build statuses, agreements, tax and banking, pricing and availability, App Clips, Game Center, in-app events and custom product pages. |
| 🔎 **It reads your app first** | A profiler works out what your app actually does: login, subscriptions, user-generated content, kids, health, location, AI. Guidelines that don't apply are marked N/A with a reason instead of padding the report. |
| ⚖️ **Failures are cross-examined** | For every ❌, a separate skeptic agent tries to prove it wrong. Maybe the deletion flow is on another screen, the SDK ships its own manifest, or the purpose string is set in build settings. Only the failures that survive are reported. |
| 🌐 **It checks App Store Connect too** | With Claude in Chrome or the Playwright MCP, a read-only browser agent goes through your listing and compares it with the code. It checks that your privacy labels match the data your code collects and that the IAP product IDs in code exist in App Store Connect. It also checks for a demo account when login is required, an age rating that fits the content, and screenshots for every required size. |
| 🎯 **Backtested on real rejections** | Run against a build that App Review rejected under guideline 5.6 (a paywall "Close" button that opened a discount offer instead of closing), preflight fails that build with `file:line` evidence and passes the fixed resubmission. |
| 🔧 **Then it fixes** | Confirmed code failures are fixed on a new git branch, one fixer at a time. Then the app is rebuilt and every fix is independently re-verified. App Store Connect changes are only proposed, and applied only with your approval. **It never submits for you.** |

## Quick start

### Requirements

- [Claude Code](https://claude.com/claude-code)
- Python 3.9 or later (standard library only, no `pip install`)
- macOS with Xcode, for the build and Simulator steps

The following are optional:

- [Claude in Chrome](https://claude.com/chrome) or the [Playwright MCP](https://github.com/microsoft/playwright-mcp), for the App Store Connect pass
- [AXe](https://github.com/cameroncooke/AXe) (`brew install cameroncooke/axe/axe`), so the Simulator pass can tap through your app

### Install as a Claude Code plugin (recommended)

```text
/plugin marketplace add ilan-uzan/app-store-preflight
/plugin install app-store-preflight@app-store-preflight
```

### Install as a standalone skill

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

1. **Mode:** audit only, or audit + fix
2. **App Store Connect:** check the listing in the browser, or skip it
3. **Simulator:** build and walk the app, or skip it
4. **Depth:** standard or thorough

To watch the run, use `/workflows`.

Supported projects: native Xcode projects (Swift, SwiftUI, Objective-C), Swift packages, React Native, Expo and Flutter.

## How it works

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

| Stage | What it does |
|---|---|
| **Scanner** | A dependency-free Python script that reads your project's facts without running any of its code. |
| **Planner** | Skips only the checks whose required features the profile rules out, and records each one as N/A with the reason. |
| **Auditors** | Run in parallel, one per batch of checks, and cite `file:line` evidence. |
| **Skeptics** | Try to overturn each failure and warning before it reaches the report. |
| **Fixers** | Run one at a time on a new branch. Each fix is followed by a rebuild and an independent re-verification. |

## The report

Each run writes `.preflight/<timestamp>/PREFLIGHT_REPORT.md` in your project. It contains:

- **Status:** ❌ NOT READY, ⚠️ READY AFTER YOU CONFIRM, or ✅ READY TO SUBMIT
- ❌ **Blocking issues:** the guideline, the problem, `file:line` evidence and how to fix it. Failures that point to the same place are grouped into one issue.
- 🔧 **Fixed by preflight:** what changed, in which files, and how to verify it
- 🌐 **Check in App Store Connect** and ✋ **Only you can confirm:** questions about legal, business or content facts that only you can answer
- **Draft notes for App Review**, ready to paste
- **Full checklist:** every check, grouped by guideline

## What's covered

| Area | Source |
|---|---|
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

## Staying current

Apple revises the guidelines several times a year. On every run, the skill compares its bundled copy with Apple's live page and warns you if Apple's copy is newer. A weekly [`guidelines-watch`](.github/workflows/guidelines-watch.yml) GitHub Action opens an issue when that happens. `scripts/update_sources.sh` then re-scrapes the sources and diffs them.

## Development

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

- [ ] Read purpose strings from Expo `app.json` ([#1](https://github.com/ilan-uzan/app-store-preflight/issues/1)): a community PR is in review
- [ ] Confirm App Store Connect field labels against the live UI ([#3](https://github.com/ilan-uzan/app-store-preflight/issues/3))
- [ ] Show an estimate of agents and time before launching a run ([#4](https://github.com/ilan-uzan/app-store-preflight/issues/4))
- [ ] Review tvOS- and macOS-specific coverage ([#5](https://github.com/ilan-uzan/app-store-preflight/issues/5))
- [ ] Make the test suite pass on Windows ([#7](https://github.com/ilan-uzan/app-store-preflight/issues/7)): a community PR is in review

See [CHANGELOG.md](CHANGELOG.md) for what has shipped.

## Contributing

Contributions are welcome, and **you don't need to write code to help**. The most valuable input is what App Review actually did.

| You have… | Do this |
|---|---|
| 🚫 A rejection preflight didn't catch | [Report a missed rejection](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=missed-rejection.yml). The guideline number and the redacted message are enough. |
| 🤔 A verdict that's wrong | [Report a wrong verdict](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=false-positive.yml) with the check ID. |
| 📜 An Apple change you spotted | [Report an Apple update](https://github.com/ilan-uzan/app-store-preflight/issues/new?template=apple-change.yml). |
| 🛠️ A bit of time and some Python or JavaScript | Pick a [`good first issue`](https://github.com/ilan-uzan/app-store-preflight/labels/good%20first%20issue) or a [`help wanted`](https://github.com/ilan-uzan/app-store-preflight/labels/help%20wanted) issue. |
| 💬 A report, an idea or a question | Start a [discussion](https://github.com/ilan-uzan/app-store-preflight/discussions). |

**The one rule:** every check must quote Apple's own text, and CI enforces it. Read [CONTRIBUTING.md](CONTRIBUTING.md) before your first PR. Your first PR can be a single check.

## Contributors

Thanks to everyone who has helped make App Store Preflight better, whether by reporting rejections, fixing verdicts or writing code. ❤️

<a href="https://github.com/ilan-uzan/app-store-preflight/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ilan-uzan/app-store-preflight" alt="Contributors" />
</a>

## License

[MIT](LICENSE) © Ilan Uzan

## Disclaimer

Not affiliated with or endorsed by Apple. App Store, App Store Connect, TestFlight and Xcode are trademarks of Apple Inc. This tool lowers your rejection risk but doesn't guarantee approval. App Review makes the final call.

---

<div align="center">

**If preflight saved you a rejection, a ⭐ helps other developers find it.**

</div>
