# Architecture

MarketPulse follows a "modular source + Python build + single-file release" architecture: tools are maintained as separate modules during development, then assembled and inlined into a single `index.html` for deployment on GitHub Pages.

## Overview

```text
Source (MarketPulse-最新源文件.zip)        Build                 Release
┌──────────────────────────────┐   ┌──────────────┐   ┌────────────────────┐
│ shell.html     app shell      │   │              │   │ index.html          │
│ design/        design/styles  │──▶│ Python build │──▶│ GitHub Pages        │
│ src/modules/   seven modules  │   │ assemble +   │   │ carryus.ccwu.cc     │
└──────────────────────────────┘   │ inline       │   └────────────────────┘
                                   └──────────────┘
```

## Source Layout

The full source is archived in the repository root as `MarketPulse-最新源文件.zip`. After extraction:

```text
MarketPulse-最新源文件/
├── shell.html        # App shell: top navigation, All Tools menu, theme
│                     # toggle, favorites, home workstation layout
├── design/           # Design and styling: global CSS, dark/light theme
│                     # variables, components, responsive breakpoints
├── src/
│   └── modules/      # Seven tool modules, each with its own HTML/CSS/JS
└── ...               # Python build scripts, etc.
```

### The Seven Modules

| Module | Responsibility |
| --- | --- |
| Market Dashboard | Indices, advancers/decliners, sector heat |
| National Team Tracking | Major capital and institutional movements |
| K-Line Training | Historical candlestick practice and review |
| Jin10 Plus | Financial news aggregation and enhanced reading |
| Smart Analysis | Structured analysis of market and stocks |
| Stock Diagnosis | Diagnostic report from a stock code |
| Double Dragon | Signature screening / pattern strategy |

Modules are coordinated by the shell: the shell owns navigation, themes, and favorites, while each module owns its own UI and logic. This keeps modules decoupled, easy to iterate independently, and reusable for the future iOS app.

## Technology Choices

| Layer | Technology | Notes |
| --- | --- | --- |
| Frontend | HTML5 / CSS3 / JavaScript (vanilla) | No framework; small and fast |
| Build | Python scripts | Assemble shell, styles, and modules into one file |
| Hosting | GitHub Pages | Static hosting; push to publish |
| Domain | Custom domain | `CNAME` in the repo root points to carryus.ccwu.cc |
| Form | Single-page app (SPA) | Dark/light themes, responsive layout |

### Why a Single-File Release

- **Simple deployment** — one `index.html` goes live; no server or pipeline needed
- **Reliable loading** — no multi-file request failures or path issues
- **Easy distribution** — the file can be saved, shared, and opened offline
- **App-ready** — module boundaries are already clear for the iOS app; see the [Roadmap](roadmap.md)

## Build and Release Flow

1. Extract `MarketPulse-最新源文件.zip` and edit `src/modules/`, `design/`, or `shell.html`.
2. Run the Python build script inside the archive to generate a new single-file `index.html` (see the notes in the archive for exact commands).
3. Verify locally with a static server: `python3 -m http.server 8000`.
4. Commit the new `index.html` to `main`; GitHub Pages publishes it to carryus.ccwu.cc automatically.
5. Update the source archive, `CHANGELOG.md`, and related docs.

## Repository Files

| File | Description |
| --- | --- |
| `index.html` | Live app build output — **do not delete** |
| `CNAME` | Custom domain config — **do not delete or change** |
| `MarketPulse-最新源文件.zip` | Full source archive |
| `repo-pack.zip` | Repository improvement pack |
| `README.md` / `docs/` | Project overview and documentation |
| `CHANGELOG.md` / `CONTRIBUTING.md` | Changelog and contribution guide |
| `LICENSE` / `.gitignore` | MIT License and ignore rules |
| `.github/` | Issue templates, pull request template, GitHub Actions workflows |

## Future Direction

See the [Roadmap](roadmap.md): mobile polish → iOS app development → TestFlight beta → launch on Apple's App Store. The app will reuse the current module boundaries and data/analysis logic, with the UI rebuilt to iOS design guidelines.
