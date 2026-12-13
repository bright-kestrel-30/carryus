# Roadmap

MarketPulse's long-term direction: **from a web workstation to an iOS app, launching on Apple's App Store**.

> This roadmap is directional. Phase order and timing may change with feedback and resources; see this file and the [Changelog](../CHANGELOG.md) for the latest status.

## Overview

| Phase | Goal | Status |
| --- | --- | --- |
| 1. Web app launch | Single-file app, custom domain, seven tools | ✅ Done |
| 2. Open-source repository | Source archive, README, docs, license, contributing guide | ✅ Done |
| 3. Repository quality | English docs, issue templates, GitHub Actions CI, v1.1 release | ✅ Done |
| 4. Mobile experience polish | Phone browsing refinements, preparing for the app | 🔜 Next |
| 5. iOS app development | Native experience, reusing module logic | 📋 Planned |
| 6. TestFlight beta | Early-user testing and iteration | 📋 Planned |
| 7. App Store launch | Submit for review and release | 📋 Planned |
| 8. Ongoing iteration | Data sources, analysis models, personalization | 📋 Long term |

## Phase 1: Web App Launch ✅

- [x] Workstation home: All Tools menu, favorite tools, my favorites
- [x] Seven modules: Market Dashboard, National Team Tracking, K-Line Training, Jin10 Plus, Smart Analysis, Stock Diagnosis, Double Dragon
- [x] Dark / light themes
- [x] Responsive layout for desktop and mobile
- [x] GitHub Pages deployment with the custom domain [carryus.ccwu.cc](https://carryus.ccwu.cc)

## Phase 2: Open-Source Repository ✅

- [x] Source archive `MarketPulse-最新源文件.zip` (`src/modules` seven modules + `design` styles + `shell.html`, Python build)
- [x] Repository improvement pack `repo-pack.zip`
- [x] Professional README (features, quick start, tech stack, roadmap, FAQ)
- [x] MIT License and `.gitignore`
- [x] `docs/` documentation: user guide, architecture, screenshots, roadmap
- [x] `CHANGELOG.md` and `CONTRIBUTING.md`

## Phase 3: Repository Quality ✅

- [x] English description, README, and documentation
- [x] Issue templates and pull request template under `.github/`
- [x] GitHub Actions CI that validates required files and the live app entry
- [x] Release v1.1 with release notes

## Phase 4: Mobile Experience Polish 🔜

- [ ] Phone layout and gesture refinements (navigation, cards, chart touch interactions)
- [ ] Loading performance: first paint, asset size, caching
- [ ] Add screenshots to `docs/images/` (see [Screenshots](screenshots.md))
- [ ] Collect mobile feedback and scope the app's first release

## Phase 5: iOS App Development 📋

**Goal: turn MarketPulse into an iOS app.**

- [ ] Decide the tech approach; reuse the seven-module structure and analysis logic
- [ ] Rebuild the UI to iOS design guidelines: workstation home, tool navigation, dark/light themes
- [ ] Port the seven tools one by one
- [ ] Native capabilities: push notifications (major news / unusual moves), home-screen widgets (market temperature at a glance), share extension
- [ ] Keep the data layer consistent with the web version, with clear delay and disclaimer messaging
- [ ] App icon, launch screen, store screenshots, and listing copy (see [Screenshots](screenshots.md))

## Phase 6: TestFlight Beta 📋

- [ ] Apple Developer account and App Store Connect setup
- [ ] TestFlight build for early users
- [ ] Fix crashes, performance, and UX issues from feedback
- [ ] Privacy policy and data-use disclosures for store review

## Phase 7: App Store Launch 📋

**Goal: launch on Apple's App Store.**

- [ ] Store listing: name, subtitle, description, keywords, screenshots, preview video if any
- [ ] Submit for App Store review and address reviewer feedback
- [ ] Release MarketPulse for iOS alongside the web version
- [ ] Add download links to the README and website

## Phase 8: Ongoing Iteration 📋

- [ ] More data sources and analysis models based on feedback
- [ ] Personalization: watchlists, synced favorites, custom alert rules
- [ ] Evaluate Android and other platforms
- [ ] Keep the web version updated as the zero-install entry point

## Get Involved

Ideas and suggestions are welcome via [Issues](https://github.com/bright-kestrel-30/carryus/issues). To contribute code, start with the [Contributing Guide](../CONTRIBUTING.md).
