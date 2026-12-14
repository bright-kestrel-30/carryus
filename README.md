# MarketPulse

> An intelligent market workstation — market dashboard, capital-flow tracking, K-line training, and stock diagnosis in one ready-to-use web app.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-carryus.ccwu.cc-blue)](https://carryus.ccwu.cc)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-green)](https://github.com/bright-kestrel-30/carryus)

**Live demo: [https://carryus.ccwu.cc](https://carryus.ccwu.cc)**

MarketPulse is an intelligent workstation for individual investors, deployed as a single-page web app on GitHub Pages. No installation is required — just open it in a browser. It brings together the things you check most often while watching the market: major indices and sectors, capital flows, K-line practice, financial news flashes, and stock diagnosis, all in one interface with dark/light themes and a responsive layout for desktop and mobile.

---

## ✨ Features

Seven built-in tools, switchable from the "All Tools" menu at the top:

| Tool | Description |
| --- | --- |
| 📊 **Market Dashboard** | Major indices, advancers/decliners, and sector heat at a glance |
| 🏦 **National Team Tracking** | Tracks major capital and institutional position movements |
| 🕯️ **K-Line Training** | Practice reading historical candlestick charts and review decisions |
| ⚡ **Jin10 Plus** | Aggregated financial news flashes with enhanced reading |
| 🤖 **Smart Analysis** | Structured, intelligent analysis of the market and individual stocks |
| 🩺 **Stock Diagnosis** | Enter a stock code to get a diagnostic report |
| 🐉 **Double Dragon** | A signature stock-screening / pattern strategy tool |

More details:

- 🌗 **Dark / light themes** with one-click switching
- 📱 **Responsive layout** for phones, tablets, and desktops
- 🚀 **Zero installation** — fully static, fast, no backend required
- 🔖 Save favorite tools to build your own personal workstation

## 🖼️ Screenshots

The home screen is an "intelligent workstation" layout: brand and tool navigation on top, favorite-tool shortcuts in the middle, followed by market overview cards and feature sections.

See [docs/screenshots.md](docs/screenshots.md) for screenshot guidelines, naming conventions, and per-screen descriptions.

| Home | Market Board |
| --- | --- |
| ![Home](screenshots/home.png) | ![Market Board](screenshots/market-board.png) |
| **National Team ETF Tracker** | **K-Line Training** |
| ![National Team ETF Tracker](screenshots/etf-tracker.png) | ![K-Line Training](screenshots/kline-training.png) |

## 🚀 Quick Start

### Use it online (recommended)

Visit **[carryus.ccwu.cc](https://carryus.ccwu.cc)** — no sign-up, no installation.

### Run locally

The `index.html` in the repository root is the built single-file app. Clone the repo and serve it with any static server:

```bash
git clone https://github.com/bright-kestrel-30/carryus.git
cd carryus
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser. You can also open `index.html` directly, though some browsers restrict local files, so the static-server approach is recommended.

### Build from source

The full source code is archived in the repository root as **`MarketPulse-最新源文件.zip`**. After extraction:

```text
MarketPulse-最新源文件/
├── shell.html        # App shell (entry template)
├── design/           # Design and styling assets (CSS / themes)
├── src/
│   └── modules/      # Seven tool modules (HTML / CSS / JavaScript)
└── ...               # Python build scripts, etc.
```

A Python build script assembles the `shell.html` shell, the `design/` styles, and the seven modules under `src/modules/`, inlining everything into the final single-file `index.html` published to GitHub Pages. See the scripts and notes inside the archive for the exact build commands.

## 🧱 Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5 / CSS3 / JavaScript (vanilla, no framework) |
| Build | Python scripts that assemble modules into a single file |
| Hosting | GitHub Pages with a custom domain (`CNAME` → carryus.ccwu.cc) |
| Form | Single-page app (SPA), dark/light themes, responsive layout |

## 📂 Repository Layout

```text
carryus/
├── index.html                    # Live app (build output — do not delete)
├── CNAME                         # GitHub Pages custom domain
├── MarketPulse-最新源文件.zip     # Full source archive (src/modules + design + shell.html)
├── repo-pack.zip                 # Repository improvement pack
├── README.md                     # This file
├── CHANGELOG.md                  # Changelog
├── CONTRIBUTING.md               # Contribution guide
├── LICENSE                       # MIT License
├── .gitignore                    # Git ignore rules
└── docs/                         # Project documentation
    ├── README.md                 # Documentation index
    ├── usage.md                  # User guide
    ├── architecture.md           # Architecture and build notes
    ├── screenshots.md            # Screenshot guide
    └── roadmap.md                # Detailed roadmap
```

## 📚 Documentation

- [User Guide](docs/usage.md) — how to use the seven tools and a suggested daily workflow
- [Architecture](docs/architecture.md) — module layout, build, and deployment
- [Screenshots](docs/screenshots.md) — screenshot guidelines and descriptions
- [Roadmap](docs/roadmap.md) — from web app to iOS app
- [Changelog](CHANGELOG.md) — version history
- [Contributing](CONTRIBUTING.md) — how to get involved

## 🗺️ Roadmap

MarketPulse is evolving from a web tool into a native app, with the goal of launching on Apple's App Store:

- [x] **Web app launch** — single-file app on GitHub Pages with the custom domain carryus.ccwu.cc
- [x] **Seven tool modules** — Market Dashboard, National Team Tracking, K-Line Training, Jin10 Plus, Smart Analysis, Stock Diagnosis, Double Dragon
- [x] **Open-source repository** — source archive, README, docs, changelog, contributing guide, MIT License
- [ ] **Mobile experience polish** — layout, gestures, and loading speed on phones, preparing for the app
- [ ] **iOS app development** — rebuild the workstation as an iOS app, reusing module logic, with native notifications and home-screen widgets
- [ ] **TestFlight beta** — invite early users and iterate on feedback
- [ ] **App Store launch** — submit for review and release MarketPulse for iOS
- [ ] **Ongoing iteration** — more data sources, analysis models, and personalization

See [docs/roadmap.md](docs/roadmap.md) for the detailed plan.

## ❓ FAQ

**Do I need an account?** No. Open [carryus.ccwu.cc](https://carryus.ccwu.cc) and use every tool right away.

**Is the data real-time?** Market and news data come from public sources and may be delayed. They are for learning and research only.

**Can I build on this project?** Yes. It is open-sourced under the MIT License; the source is in `MarketPulse-最新源文件.zip`. Forks and contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

**When is the app coming?** It is on the roadmap: an iOS app headed for Apple's App Store. See [docs/roadmap.md](docs/roadmap.md) for progress.

## ⚠️ Disclaimer

This project is for learning, research, and technical exchange only. Market data, analysis, and diagnosis results shown here do not constitute investment advice. Markets carry risk; invest with care and at your own risk. Data comes from public sources, with no guarantee of accuracy or timeliness.

## 🤝 Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before getting started.

## 📄 License

Released under the [MIT License](LICENSE).
