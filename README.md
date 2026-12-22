# 5 Stars Setup — Market Dashboard

**Live App:** https://lssee003.github.io/trading-dashboard/#/

A real-time market quality dashboard for swing traders. Aggregates 30+ indicators across five categories into a single **Market Quality Score (0–100)** with a clear **YES / CAUTION / NO** trade decision.

## What It Does

Pulls data from Yahoo Finance (S&P 500 breadth, sector ETFs, VIX, Treasury yields, dollar index) and Google Sheets (primary breadth indicators) and scores current market conditions across:

| Category | Weight | Key Indicators |
|----------|--------|----------------|
| **Volatility** | 20% | VIX level, VIX vs 20d MA, VIX term structure, intraday range |
| **Momentum** | 20% | 10-day relative strength, sector rotation, RS participation |
| **Trend** | 20% | SPY vs moving averages (8/21/50/200d), QQQ trend, slope |
| **Breadth** | 30% | % above 50d/200d MA, A/D ratio, 52-week highs/lows, 4% burst ratio, 10% study, quarterly breadth |
| **Macro** | 10% | 10Y yield trend, DXY trend, yield/equity divergence |

Each indicator has a hover tooltip explaining what it measures and why it matters.

## Launch Video

https://github.com/user-attachments/assets/3767b6c6-6625-468a-ad43-69343770521d

*30-second tour (with sound): the Monitor verdict, Sectors rotation, Stock RS, Market Breadth and the AI stack.*

## Stack

- **Frontend:** React + TypeScript, Tailwind CSS, TanStack Query, wouter, Radix UI primitives, Three.js; charts are hand-drawn SVG/canvas
- **Backend:** Express + TypeScript, yahoo-finance2
- **Build:** Vite, tsx
- **Tests:** Vitest
- **Production:** GitHub Actions (scheduled data refresh) + GitHub Pages (static hosting)

## Getting Started

### Local Development

```bash
npm install
npm run dev
```

The dev server starts on `http://localhost:3000` with hot reload. The Express backend fetches live data from Yahoo Finance and Google Sheets and serves the React frontend.

### Production (GitHub Pages)

Production runs as a fully static site — no server needed. The "Refresh Market Data & Deploy" workflow (`.github/workflows/refresh.yml`) fetches market data, pre-computes all scores, and deploys to GitHub Pages. It runs on three triggers:

- **Schedule:** 09:00 SGT Tue–Sat (01:00 UTC, i.e. the evening after each US session), after the [relative-strength](https://github.com/lssee003/relative-strength) pipeline commits its ~07:55 SGT stock RS data
- **EP scan push:** any push to `client/public/data/ep/**` on `main`, so the pre-market EP scan (~08:45 ET) triggers a fresh pre-open build
- **Manual:** `workflow_dispatch`

```
GitHub Action
  → script/refresh.ts
      → Yahoo Finance: quotes, breadth, sector/ETF RS (10/25/50/90-day lookbacks)
      → Google Sheets: 4% burst, quarterly/monthly breadth
      → lssee003/relative-strength CSVs: stock & industry RS ratings
      → Compute scores → write JSON to client/public/data/
  → script/build-static.ts → deploy dist/public to GitHub Pages

User visits site
  → React app loads
  → Reads pre-computed /data/dashboard.json, rs-{10,25,50,90}.json,
    sheets.json, rs-stocks.json, ep/latest.json
  → No polling, no server
```

#### Manual refresh

```bash
npm run refresh        # Fetch data and write JSON to client/public/data/
npm run build:static   # Build client-only static site to dist/public/
```

#### Deploy setup

1. Push to GitHub
2. Go to repo **Settings → Pages → Source → GitHub Actions**
3. Manually trigger the "Refresh Market Data & Deploy" workflow, or wait for the next scheduled run

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server (Express + Vite HMR) |
| `npm run build` | Full production build (client + server bundle) |
| `npm start` | Run server production build |
| `npm run refresh` | Fetch market data and write static JSON files |
| `npm run build:static` | Build client-only for GitHub Pages |
| `npm run check` | Type-check with `tsc` |
| `npm test` | Run unit tests (offline; skips the live breadth snapshot test) |
| `npm run test:watch` | Run unit tests in watch mode |
| `npm run test:live` | Run the breadth snapshot test against live Yahoo data |

## Environment

| Variable | Dev | Prod | Effect |
|----------|-----|------|--------|
| `VITE_DATA_MODE` | unset | `static` | unset: fetch from the Express `/api/*` routes. `static`: fetch from `/data/*.json`, no polling |

No `.env` file is needed: `script/build-static.ts` injects `VITE_DATA_MODE=static` at build time, and the dev server leaves it unset.

## Features

The default UI (`client/src/v2/`) is a dark financial terminal with six pages: **Monitor · EP scan · Sectors · Stocks · Breadth · AI stack**. A dot-matrix aura behind the content takes its colour from the current score.

- **Monitor**
  - The answer first: a **verdict** ("Trade." / "Caution." / "Avoid." plus a sizing line) and the **Market Quality gauge**, which counts up to today's score
  - A plain-language narrative of the market regime, regime and stance chips, and **bounce alerts** when oversold conditions meet reversal criteria
  - **Five category panels** (Volatility, Momentum, Trend, Breadth, Macro) with weights, point contributions and every underlying indicator; 4% Burst (5D/10D) and Breadth (Month/Quarter) toggle in place
  - SPY / VIX / 10Y / DXY notes, a sector bar chart for the 11 SPDR ETFs, and a scrolling ticker tape
- **EP scan**: the daily pre-market Episodic Pivot scan, written by an AI agent (see [EP scan agent](#ep-scan-agent))
  - Market environment first (VIX, S&P year to date, S&P vs 50/200-day), then the verdict and watch list
  - Every gapper on one grid, scored against nine criteria, with excluded names and the trap that excluded them
  - Run health and the full source list for each run
- **Sectors**: ~90 sector, industry-group, thematic and index ETFs
  - **List** view: Leaders / Laggards panels, plus a table with RS histogram, RS Pulse and lookback return
  - **Rotation** view: a Relative Rotation Graph with 7-session trails and Leading / Improving / Weakening / Lagging groups
  - Benchmark (SPY / RSP / IWM), window (10 / 25 / 50 / 90-day), universe filter and search
- **Stocks**: IBD-style RS-percentile ranking across the full ~5,900-stock US market, computed daily by [lssee003/relative-strength](https://github.com/lssee003/relative-strength) and read from its CSV output
  - Stocks or Industries view
  - RS ≥ 70 / 80 / 90, market cap ≥, volume ≥ and sector filters
  - Ticker / industry search, 1M / 3M / 6M RS, % off 52-week high
- **Breadth**
  - Regime and stance line
  - Up / down 4% today, 5- and 10-day ratios, T2108 and quarterly breadth
  - Year-to-date chart switchable between 4% daily movers, 25% quarter, 25% / 50% month and 13% / 34 days, with a Commentary view
  - The full daily breadth log from Google Sheets
- **AI stack**: 15 layers of the AI buildout, from raw materials, power and data centers through fab equipment and chips to hyperscalers and applications
  - ~100 companies, each with a one-line role and its stock RS rating
  - Each layer is tagged with its closest ETF proxy and that ETF's 25-day RS histogram
  - Searchable, with expand / collapse all
- **Classic UI**: the original terminal UI (light, dark and Liquid Glass themes) sits behind the **Classic UI** pull-tab on the right edge; the choice is remembered in `localStorage`
- **Auto-refresh** in dev, or a daily pre-market snapshot in production
- **Mobile layout**: on small screens, a compact header with a full-screen page menu, plus single-column panels

## EP scan agent

An **episodic pivot** (EP) is a stock that gaps up on news big enough to re-rate it: a blowout quarter, a new contract, a drug approval. The EP scan page is written each trading morning by an AI agent (Claude, running as a scheduled cloud task) before the US open.

How a run works:

1. **Environment.** Read VIX, the S&P 500's year-to-date return and where it sits against its 50- and 200-day averages. If the market is hostile (Trap #8), every candidate drops one tier.
2. **Screen.** Pull pre-market gappers from the TradingView scanner, cross-checked against a second list from stockanalysis.com.
3. **Catalyst.** Confirm each gap has real news: SEC EDGAR 8-K filings and press releases, plus TradingView news. Gaps with no verified catalyst are excluded.
4. **Score.** Score the survivors against nine criteria (catalyst size, forward visibility, neglect, record volume, float, short interest, fund ownership, theme, close strength), with a maximum of 9.5 points. Nine known traps (priced-in extension, buyout at deal price, gap-and-fade history, and others) exclude or downgrade names.
5. **Publish.** Write the result to `client/public/data/ep/latest.json` and commit it as `data(ep): scan <date>, <PASS|PARTIAL|FAIL>`.

How it checks its data:

- **Numbers only come from tools.** The agent never fills in a figure from its own memory. Every price, float and short-interest number comes from a script (`ep_tools.py`) that calls a live source.
- **Every number has a source.** Each run records the command, the URL and the fetch time for every figure, in `sources`. The page shows them under *Sources*.
- **Stale data gets discarded.** For example, if the second screen's pre-market date doesn't match today's date, that list is thrown out and the run says so in `cross_check`, instead of using old data quietly.
- **Missing data is shown as missing.** A missing reading shows as *Unverified*, not a guess, and any failed command is listed under *Run health*.

## Google Sheets Integration

The 4% burst ratio and quarterly breadth indicators in Market Monitor are sourced directly from a Google Sheet (publicly readable). The Market Breadth tab displays the full sheet with conditional formatting applied client-side.

### Data pulled from the sheet

| Column | Used for |
|--------|----------|
| Stocks up 4%+ today | Display (today's breakout count) |
| Stocks down 4%+ today | Display (today's breakdown count) |
| 5-day ratio | 4% Burst 5D display + scoring |
| 10-day ratio | 4% Burst 10D display + scoring |
| Stocks up 25% (quarterly) | Quarterly breadth scoring |
| Stocks down 25% (quarterly) | Quarterly breadth scoring |
| Stocks up/down 25% (monthly) | Display only |

### Sheet ID

Configured in `server/sheetsData.ts` via `SHEET_ID` and `GID` constants. The sheet must be publicly readable (anyone with the link can view).

### Caching

The sheet is not cached: the dev server fetches it on each `/api/sheets` request, and production reads the `sheets.json` snapshot written by `npm run refresh`. (The Yahoo-derived breadth metrics in `server/breadthData.ts` are cached for 4 hours.)

### Conditional formatting (classic Market Breadth tab)

Colors are computed client-side from cell values in `client/src/pages/GoogleSheets.tsx` — no dependency on the sheet's own formatting. See `computeCellColor()` for the full rule set.

## Documentation

See [INDICATORS.md](./INDICATORS.md) for a full technical reference of every indicator, scoring formula, and how the final score is computed.

## License

MIT
