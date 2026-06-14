# 1C Analytics

> Web application for forensic-style analysis of 1C accounting exports — risk scoring, Benford's Law, period comparison, and holding-mode analytics. Runs entirely in the browser as a single HTML file.

🔗 **[Live demo](https://YOUR-USERNAME.github.io/1c-analytics/)** · 📄 [Download standalone HTML](https://github.com/YOUR-USERNAME/1c-analytics/releases) · 🇷🇺 [Русская версия](./README.ru.md)

![Dashboard screenshot](./screenshots/dashboard.png)

---

## The problem

Finance analysts in companies running on 1C (the dominant accounting platform across CIS countries) regularly need to scan accounting exports for unusual operations — large or round amounts, weekend bookings, sudden new counterparties, duplicates, suspicious end-of-month activity.

The standard options are limited:

- **Power BI** requires server access, IT involvement, and time to set up — not realistic for ad-hoc audit work.
- **Excel** doesn't scale beyond simple conditional formatting and lacks proper risk-scoring logic.
- **Specialized forensic tools** (IDEA, ACL) are expensive and overkill for routine internal review.

This tool fills the gap: drop a 1C export into the browser, get an interactive dashboard with risk scoring, statistical anomaly detection, and an Excel report — in seconds, with zero installation.

## Features

**Risk engine** — eight configurable criteria with weighted scoring:
- Large amounts (configurable threshold)
- Round numbers (configurable divisor)
- Weekend operations
- Keyword matches in descriptions (sales reversal, manual correction, etc.)
- End-of-month bookings
- Duplicate operations (same counterparty + amount + day)
- **New counterparties** — comparison against a baseline period
- **Statistical outliers** — operations exceeding `mean + k·σ` for a given counterparty (requires ≥5 prior operations per counterparty)

Each operation gets a risk score = sum of weights for triggered criteria. Classification: high / medium / low / clean, with a configurable threshold.

**Benford's Law analysis** for both first and second digit of operation amounts:
- Compares actual distribution against the theoretical Benford distribution
- Uses Mean Absolute Deviation (MAD) with Nigrini's thresholds for forensic accounting
- Returns a verdict: conforming / acceptable / borderline / significant deviation

**Holding mode** — load multiple files at once, each representing a company in the group. The dashboard shows a comparative view across all entities, identifying which company contributes the most risk-flagged operations.

**Period comparison** — load a baseline period to see deltas on KPIs (with red/green indicators based on direction), enable the "new counterparty" criterion, and view side-by-side monthly turnover charts.

**Interactive dashboard:**
- Five KPI cards with trend arrows
- Eight visualizations (monthly turnover, risk distribution, top counterparties, account correspondences, Benford charts, and more)
- Click-through drill-down by counterparty
- Live filters (date range, company, risk level, counterparty search, account)
- Auditor review marks with comments, persisted across sessions

**Exports:**
- Excel report with six sheets (summary, companies, risk operations, monthly, Benford 1st digit, Benford 2nd digit)
- PDF via browser print dialog (UI controls hidden in print mode)
- CSV/JSON for criteria profiles (portable between machines)

**Built-in templates** for common Kazakh 1C export formats (journal entries, account cards, sales management module) — one click to map columns correctly.

## Tech stack

- **React 18** — UI
- **Recharts** — all charts and visualizations
- **SheetJS** — Excel/CSV parsing and export
- **Tailwind CSS** — styling (built locally, only used classes shipped)
- **No build step at runtime** — JSX is pre-compiled, all libraries inlined

The entire application is a single 1.6 MB HTML file. No installation, no internet required after first download, no CDN dependencies.

## Running it

**Option 1 — open the file:**
1. Download `1c-analytics.html` from the latest release
2. Double-click to open in Chrome (or any modern browser)
3. That's it

**Option 2 — install as a PWA:**
1. Open the file in Chrome
2. Click the install icon in the address bar (or Menu → Install "1C Analytics")
3. The app gets a desktop shortcut and opens in its own window

**Option 3 — use the live demo:**
Just visit the [live demo link](https://YOUR-USERNAME.github.io/1c-analytics/) above. Everything runs client-side; no data ever leaves your browser.

## Try it without real data

Click **"Demo: 2 companies"** in both upload zones to load synthetic data: two companies (StroyInvest and GrandHotel) with 320 and 240 operations for the current period, plus a comparison period. This loads the full dashboard with all features active.

## Methodology

**Risk scoring** uses a weighted sum approach. Each criterion contributes its weight if triggered; the total determines classification. This is intentionally simple — it's auditable by hand and easy to tune for a specific company's profile.

**Benford's Law thresholds** follow Nigrini (2012):
- First digit: MAD ≤ 0.006 conforming, ≤ 0.012 acceptable, ≤ 0.015 borderline, otherwise significant
- Second digit: MAD ≤ 0.008 / 0.010 / 0.012 / above

Second-digit testing requires ≥50 operations and is generally more sensitive than first-digit alone — useful when first-digit analysis returns inconclusive results.

**Statistical outliers** are computed per counterparty using a simple mean + k·σ rule, requiring at least 5 prior operations for that counterparty. This catches cases where an operation is anomalously large *for that specific counterparty*, rather than just absolutely large.

## Project structure

```
.
├── index.html              # The application (open this)
├── src/
│   └── app.jsx             # Source code, for reading
├── icon/                   # Application icons (SVG + PNG sizes)
├── screenshots/            # README screenshots
├── README.md               # This file
└── README.ru.md            # Russian version
```

## Privacy

All processing happens in your browser. Files you load, criteria you configure, and review marks you add are stored only in your browser's local storage. Nothing is sent anywhere.

## License

MIT

## Acknowledgments

Built as a personal project to learn frontend development while solving a real-world analytics problem. Inspired by commercial forensic accounting tools but designed to be free, instant, and obvious to use.
