# Screenshots

This document describes the MarketPulse screens, screenshot guidelines, and file naming conventions — for the README, documentation, and future App Store listing assets.

Live app: [carryus.ccwu.cc](https://carryus.ccwu.cc)

## Screen Inventory

| Screen | What the screenshot should show | Suggested file name |
| --- | --- | --- |
| Workstation home | Brand and All Tools navigation, favorite tools, my favorites, market overview cards | `home.png` |
| All Tools menu | The seven tools: Market Dashboard, National Team Tracking, K-Line Training, Jin10 Plus, Smart Analysis, Stock Diagnosis, Double Dragon | `all-tools.png` |
| Market Dashboard | Indices, advancers/decliners, sector heat | `market-board.png` |
| National Team Tracking | Major capital and institutional movements | `national-team.png` |
| K-Line Training | Candlestick chart, training controls, decision buttons | `kline-training.png` |
| Jin10 Plus | News flash list and enhanced reading view | `jin10.png` |
| Smart Analysis | Structured analysis results | `smart-analysis.png` |
| Stock Diagnosis | Code input and diagnostic report | `stock-diagnosis.png` |
| Double Dragon | Strategy results | `double-dragon.png` |
| Dark / light themes | The same screen in both themes, side by side | `theme-dark.png` / `theme-light.png` |

## Location

Screenshots live in `docs/images/` and are referenced like this:

```markdown
![Workstation home](images/home.png)
```

> Screenshot files are still to be captured. Once they are placed in `docs/images/` following the table above, uncomment the references below and in the README.

<!-- Uncomment when screenshots are ready:
![Workstation home](images/home.png)
![All Tools](images/all-tools.png)
![Market Dashboard](images/market-board.png)
![K-Line Training](images/kline-training.png)
![Stock Diagnosis](images/stock-diagnosis.png)
-->

## Capture Guidelines

- **Device and size** — desktop at 1440×900 or higher; mobile in portrait at a mainstream phone resolution
- **Theme** — dark by default; theme comparisons use the same screen and data state
- **Data state** — capture during trading hours with complete data; avoid blank or loading states
- **Privacy** — hide personal accounts, position sizes, and any real trading credentials
- **Format** — PNG preferred, ideally under 1 MB each; lowercase English file names with hyphens
- **Consistency** — same device, zoom level, and theme within a batch

## App Store Screenshots (Preparation)

The roadmap includes an iOS app for Apple's App Store. Listing screenshots can be prepared as follows:

1. Lead with the workstation home and the seven tools.
2. Follow with Market Dashboard, Stock Diagnosis, K-Line Training, and other core screens.
3. Pair each screenshot with a one-line feature headline.
4. Follow the current App Store Connect screenshot specifications, and re-check them before submission.

See the [Roadmap](roadmap.md) for details.
