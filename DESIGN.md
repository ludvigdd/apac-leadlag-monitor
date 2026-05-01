# DESIGN.md

Architecture and methodology for the APAC Cross-Market Lead-Lag Monitor.
This document is the source of truth for *why* the system is built the
way it is. If a decision here changes, this file changes.

## Research questions

**Q1 — Descriptive.** During overlapping or adjacent trading hours, do
liquid Asian equity index instruments exhibit lead-lag relationships with
each other and with US markets? Does the relationship vary by time of
day, instrument pair, or volatility regime?

**Q2 — Predictive.** Do US session moves systematically predict next-day
Asian session opens, beyond what is already priced into overnight ADRs
and futures? Is there exploitable information in the *path* of US prices,
not just the close?

**Q3 — Executable.** If Q1 or Q2 yields predictability, does the signal
survive realistic transaction costs, FX hedging costs, and execution
friction in an ETF or futures strategy?

Honest expected outcomes: Q1 yes with caveats, Q2 partially, Q3 mostly
no. The findings, well-defended, are the contribution.

## Universe

**Asian equity index exposures (primary, via US-listed ETFs):**
- EWJ — Japan (Nikkei 225 / TOPIX exposure)
- EWY — Korea (KOSPI 200)
- EWH — Hong Kong (Hang Seng)
- FXI — China H-shares (HSCEI)
- INDA — India (Nifty 50)
- EWA — Australia (ASX 200)
- EWS — Singapore (STI)

**US benchmarks:**
- SPY — S&P 500
- QQQ — NASDAQ 100

**FX (for hedging cost models in later phases):**
- USDJPY, USDKRW, USDHKD, USDCNH, USDINR, USDSGD, AUDUSD

**Phase 2 (post-application or if time permits):**
- Local Asian index futures via Yahoo, with rollover handling
- ADRs of large Asian companies for cross-listing analysis

## Data sources

- Primary: Yahoo Finance via yfinance — daily OHLCV, adjusted close
- FX historical: ECB or Yahoo FX
- All data treated as untrusted; ingestion validates before storage

## Methodology

**Returns construction**
- Daily log returns from adjusted close
- Decomposition into overnight (open vs. prior close) and intraday
  (close vs. open) where applicable
- Synchronization across markets uses UTC timestamps

**Lead-lag estimation**
- Phase 1: Cross-correlation at lags -5 to +5 days, with HAC standard
  errors for significance
- Phase 1: Lagged OLS regression of asset Y on asset X with Newey-West
  standard errors
- Phase 2: Granger causality tests
- Phase 2: Vector Autoregression (VAR) for multivariate lead-lag

**Cointegration**
- Engle-Granger two-step on key Asian-US ETF pairs
- Johansen test for multivariate cointegration in Phase 2
- Half-life of mean reversion via OU process fit

**Regime conditioning**
- GARCH(1,1) on SPY returns to define volatility regimes
- Recompute lead-lag relationships within high-vol vs. low-vol regimes

**Backtesting**
- Walk-forward methodology with strict separation between in-sample
  parameter estimation and out-of-sample evaluation
- Look-ahead bias is the primary risk; every step is reviewed for it
- Daily-resolution decisions; no intraday execution modeled

**Cost model**
- ETF bid-ask spread (estimated from typical quoted spreads)
- Commission (assume retail-realistic ~$0 for liquid US ETFs)
- Slippage (next-day open execution, no fills at the close)
- FX hedging cost when relevant (forward points + transaction cost on FX)

**Statistical inference**
- Bootstrap confidence intervals on Sharpe (block bootstrap to preserve
  serial correlation)
- Permutation tests for signal significance
- Multiple-comparison awareness when testing many pairs

## Architecture
apac-leadlag-monitor/
├── data/
│   ├── ingestion/      # Yahoo client, FX client, universe definition
│   └── storage/        # SQLite schema and access layer
├── analysis/
│   ├── returns.py
│   ├── lead_lag.py
│   ├── cointegration.py
│   └── regime.py
├── backtest/
│   ├── signals.py
│   ├── engine.py
│   ├── costs.py
│   └── metrics.py
├── dashboard/
│   ├── app.py          # FastAPI
│   ├── charts.py
│   └── templates/      # Jinja2
├── tests/
├── notebooks/
│   └── exploration/
├── scripts/
│   ├── daily_update.py
│   └── run_backtest.py
├── CLAUDE.md
├── DESIGN.md
├── ROADMAP.md
├── STATE.md
├── README.md
├── LICENSE
├── pyproject.toml
├── uv.lock
└── .python-version

**Storage**: SQLite for development and Phase 1. Migrate to Postgres only
if deployment scale requires it (it won't).

**Dashboard**: FastAPI backend with Jinja2 templates. No SPA framework.
Plotly or matplotlib for charts. Hosted on Railway/Fly.io free tier with
a daily-scheduled update job.

## Known limitations

- Yahoo Finance data quality is mediocre; survivorship bias is not
  controlled at the universe level (mitigated by using only continuously
  listed major ETFs)
- ETFs are imperfect proxies for underlying index futures; tracking
  error and timing differences exist
- Daily resolution misses intraday lead-lag dynamics that are likely
  the most economically meaningful
- No transaction cost data from a real broker; spread/cost assumptions
  are estimates
- Sample period is constrained by ETF inception dates (most usable from
  ~2008-2010 onward)

These limitations are documented honestly in WRITEUP.md (created Week 13).

## What this project is not

- A live trading system
- A statement that any documented effect is profitable
- A research paper (no claim to novel academic contribution)
- A complete model of cross-market dynamics
