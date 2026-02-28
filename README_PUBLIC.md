# Grey Swan Signals (GSS)

A real-time market stress monitoring system that tracks financial conditions across multiple domains to detect elevated tail-risk environments before they fully materialize.

## What It Does

The GSS Index aggregates dozens of financial signals into a single composite score (0-100) that reflects the current level of systemic stress in US financial markets. It is designed to provide early warning of conditions that historically precede significant market drawdowns — the kind of grey swan events that are plausible but underpriced.

The system produces a self-contained HTML dashboard updated on a regular schedule, showing the composite score, domain-level breakdowns, and individual signal readings.

**Live dashboard:** [gss-bry.pages.dev](https://gss-bry.pages.dev)

## Scoring Tiers

| Tier | Range | Interpretation |
|------|-------|---------------|
| BASELINE | 0 - 25 | Normal conditions. No elevated systemic risk signals. |
| WATCH | 26 - 50 | Emerging stress in one or more domains. Warrants closer monitoring. |
| ALERT | 51 - 75 | Multiple stress signals active. Conditions consistent with historical pre-drawdown periods. |
| CRITICAL | 76 - 100 | Broad systemic stress across domains. Historically rare; associated with major market dislocations. |

## Signal Domains

The GSS tracks signals across **8 domains**, each capturing a distinct dimension of financial stress:

### Credit & Funding
Measures the cost and availability of corporate and interbank borrowing. Includes high-yield and investment-grade credit spreads, short-term funding market stress indicators, and commercial paper premiums.

**Sample signals:**
- **US HY Option-Adjusted Spread** — Extra yield investors demand to hold junk bonds over Treasuries. Widening signals higher default risk.
- **SOFR-OIS Spread** — Gap between overnight bank borrowing rate and Fed policy rate. Widening indicates stress in money market plumbing.
- **Commercial Paper Spread** — Premium corporations pay for short-term borrowing. Spikes indicate companies struggling to roll debt.

### Market Volatility
Tracks implied volatility across equity and fixed-income markets, capturing both the level and rate of change in market fear.

**Sample signals:**
- **VIX Rate of Change** — How fast fear is rising in the stock market. Sudden spikes often mark stress onset earlier than absolute level.
- **MOVE Index** — Bond market's equivalent of VIX. High MOVE with moderate VIX signals rate-driven stress.
- **CBOE SKEW Index** — Measures demand for extreme downside protection. Rising SKEW with calm VIX suggests sophisticated hedging ahead of trouble.

### Macro Conditions
Broad economic and financial indicators that shape the backdrop for market stress.

**Sample signals:**
- **2Y/10Y Treasury Yield Spread** — Yield curve inversion has preceded every US recession since 1955.
- **National Financial Conditions Index** — Composite of 105 financial variables measuring overall US financial conditions.
- **Crude Oil Price Shock** — Upward oil shocks raise economy-wide costs and precede credit and equity deterioration.

### Liquidity Plumbing
Monitors the structural plumbing of the US financial system — the reserves, balances, and settlement mechanisms that underpin all other markets.

**Sample signals:**
- **Fed Overnight Reverse Repo Usage** — Cash that money market funds park at the Federal Reserve. Very low balances signal exhausted liquidity buffers.
- **Treasury General Account Balance** — US Treasury's operating account at the Fed. Refills after debt ceilings drain bank reserves and tighten conditions.
- **Treasury Settlement Fails** — Persistent spikes indicate collateral scarcity or dealer funding stress.

### Cross-Asset Contagion
Detects stress transmission channels between global markets, with particular attention to yen carry trade dynamics and European sovereign risk.

**Sample signals:**
- **USD/JPY Rate of Change** — Rapid yen strengthening signals unwinding of carry trades that can cascade globally.
- **Nikkei 225 Drawdown** — Sharp declines confirm carry trade unwinding at scale.
- **Italy/Spain Spread over Bunds** — Widening signals resurgent European sovereign debt stress.
- **Equity-Treasury Correlation** — Positive correlation signals regime breakdown where traditional diversification no longer works.

### Valuation & Fragility
Captures the degree to which elevated valuations and narrow market breadth amplify vulnerability to any trigger event.

**Sample signals:**
- **Shiller CAPE Ratio** — Stock prices relative to 10-year average earnings. High valuations amplify damage from any shock.
- **Equity Risk Premium** — Earnings yield minus Treasury yield. Near zero means stocks offer no premium over bonds.
- **S&P 500 Top-10 Concentration** — Extreme mega-cap concentration means stress in 1-2 names can trigger systemic drawdowns.
- **Market Breadth** — Equal-weight vs cap-weight S&P 500. Below 1.0 signals fragile narrow leadership.

### Banking Sector Stress
Tracks large and regional bank equities as real-time proxies for the health of the banking system.

**Sample signals:**
- **Large Bank Relative Performance** — Bank stocks underperforming the S&P 500 reflect early awareness of counterparty or credit stress.
- **Regional Bank ETF Drawdown** — Regional banks are more exposed to commercial real estate and duration risk; led the 2023 SVB failure by weeks.
- **Large/Regional Bank Divergence** — Regional decline alone is idiosyncratic; both falling is systemic.

### Safe Haven Dynamics
Context-only domain that interprets gold and bond flows conditionally rather than directionally.

- **Gold rising + Treasuries rising** = flight-to-safety
- **Gold rising + equities rising** = inflation hedge demand
- **Gold rising + dollar weakening** = dollar confidence erosion

## Architecture Overview

The system follows a pipeline architecture:

1. **Data Collection** — Automated fetchers pull daily readings from public financial data sources
2. **Signal Processing** — Raw data is normalized into 0-100 sub-scores with domain-specific logic
3. **Scoring** — Sub-scores are aggregated into domain scores, then into the composite GSS Index
4. **Dashboard** — A self-contained HTML report is generated and deployed to the web

The system runs on a schedule aligned to US market hours and updates the live dashboard automatically.

## License

This project is proprietary. The dashboard output is shared for informational purposes only. Source code is not publicly available.

---

*Built as a personal research tool. Not financial advice.*
# GSS-public
