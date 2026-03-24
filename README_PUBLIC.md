# Grey Swan Signals (GSS)

A real-time market stress monitoring system that tracks financial conditions across multiple dimensions to detect elevated tail-risk environments before they fully materialize.

## What It Does

The GSS Index aggregates dozens of financial signals into a single composite score (0-100) that reflects the current level of systemic stress in US financial markets. It is designed to provide early warning of conditions that historically precede significant market drawdowns — the kind of grey swan events that are plausible but underpriced.

The system powers an interactive web dashboard updated daily on US market hours, featuring:

- **Composite GSS Index** with domain-level breakdowns
- **Individual signal pages** with historical trend charts, S&P 500 and Nasdaq overlays, and stress period annotations
- **Drawdown event analysis** covering 13 major equity drawdowns from 1987 to present
- **Movers feed** surfacing signals that recently crossed into a new status tier or moved sharply
- Light and dark mode

**Live site:** [greyswansignals.com](https://greyswansignals.com)

## Scoring Tiers

| Tier | Range | Interpretation |
|------|-------|---------------|
| BASELINE | 0–25 | Normal conditions. No elevated systemic risk signals. |
| WATCH | 26–50 | Emerging stress in one or more domains. Warrants closer monitoring. |
| ALERT | 51–75 | Multiple stress signals active. Conditions consistent with historical pre-drawdown periods. |
| CRITICAL | 76–100 | Broad systemic stress across domains. Historically rare; associated with major market dislocations. |

## Signal Vectors

The GSS tracks signals across **7 vectors**, each capturing a distinct dimension of financial stress:

### Volatility
Tracks implied volatility and macro conditions across equity, fixed-income, and commodity markets — capturing both the level and rate of change in market fear and broad economic headwinds.

**Sample signals:**
- **Fear Index** — Equity market implied volatility. Sudden spikes often mark stress onset.
- **Bond Market Volatility** — The bond market's equivalent of VIX. High bond vol with moderate equity vol signals rate-driven stress.
- **Tail Risk Hedging** — Measures demand for extreme downside protection. Rising demand with calm headlines suggests sophisticated positioning ahead of trouble.
- **Yield Curve** — Yield curve inversion has preceded every US recession since 1955.
- **Oil Prices** — Upward oil shocks raise economy-wide costs and precede credit and equity deterioration.

### Credit Risks
Measures appetite for corporate credit risk across the quality spectrum, from the weakest speculative-grade borrowers to investment-grade issuers. Stress that originates at the lowest-quality rung and migrates upward is the signature of a credit cycle turning.

**Sample signals:**
- **High Yield OAS** — Extra yield investors demand to hold junk bonds over Treasuries. Widening signals higher default risk.
- **CCC & Lower OAS** — The most distressed tier of corporate debt. First to crack in a credit cycle downturn.
- **Investment Grade OAS** — When stress migrates from junk to IG, it signals broad credit deterioration.
- **Commercial Paper Spread** — Premium corporations pay for short-term borrowing. Spikes indicate companies struggling to roll debt.

### Bank Stress
Monitors stress in the institutions that intermediate credit — bank equity performance and private credit proxies that price in balance sheet deterioration months before it appears in official data.

**Sample signals:**
- **Large Banks Underperformance** — Bank stocks underperforming the S&P 500 reflect early awareness of counterparty or credit stress.
- **Regional Bank Drawdown** — Regional banks are more exposed to commercial real estate and duration risk; led the 2023 SVB failure by weeks.
- **Private Credit Stress** — Business development company drawdowns signal stress in private lending markets.
- **Leveraged Loan ETF Drawdown** — Falling leveraged loan prices indicate tightening conditions for the most indebted borrowers.

### Contagion
Detects stress transmission channels between global markets, with particular attention to yen carry trade dynamics and European sovereign risk.

**Sample signals:**
- **JPY/USD Exchange Rate** — Rapid yen strengthening signals unwinding of carry trades that can cascade globally.
- **Nikkei 225 Drawdown** — Sharp declines confirm carry trade unwinding at scale.
- **Hedge Fund Positioning in Yen Futures** — Extreme short-yen positioning by speculators increases the risk of a disorderly unwind.
- **Italy/Spain Spread over Bunds** — Widening signals resurgent European sovereign debt stress.

### Valuation
Measures how much cushion the market has against a shock — combining the margin of safety in price terms with the breadth and structural integrity of demand supporting the current level.

**Sample signals:**
- **Shiller CAPE Ratio** — Stock prices relative to 10-year average earnings. High valuations amplify damage from any shock.
- **Equity Risk Premium** — Earnings yield minus Treasury yield. Near zero means stocks offer no premium over bonds.
- **Market Breadth** — Equal-weight vs cap-weight S&P 500. Below 1.0 signals fragile narrow leadership.
- **Inflation Expectations** — Extreme readings in either direction — runaway inflation or deflation fears — signal macro regime stress.

### Liquidity
Monitors the structural plumbing of the US financial system — the reserves, balances, funding rates, and settlement mechanisms that underpin all other markets.

**Sample signals:**
- **Overnight Reverse Repo Level** — Cash that money market funds park at the Federal Reserve. Very low balances signal exhausted liquidity buffers.
- **Bank Reserve Balances** — Total reserves in the banking system. Declining reserves tighten conditions across the board.
- **Interbank Funding Stress** — Gap between overnight bank borrowing rate and Fed policy rate. Widening indicates stress in money market plumbing.
- **Treasury Repo Settlement Fails** — Persistent spikes indicate collateral scarcity or dealer funding stress.

### Safe Haven
Context-only vector that interprets gold and bond flows conditionally rather than directionally. Safe Haven readings provide context to the other vectors but do not contribute to the composite GSS Index score.

- **Gold rising + Treasuries rising** → flight-to-safety
- **Gold rising + equities rising** → inflation hedge demand
- **Gold rising + dollar weakening** → dollar confidence erosion

## Drawdown Events

The GSS tracks signal behavior across 13 major equity drawdown events, providing historical context for how stress patterns developed in prior crises:

1987 Black Monday · 1990 S&L Crisis · 2000 Dot-com Bust · 2001 Sept 11 · 2007 Global Financial Crisis · 2011 Euro Crisis · 2015 China Shock · 2018 Q4 Selloff · 2020 COVID Crash · 2022 Fed Hikes · 2023 SVB Crisis · 2024 Yen Carry Unwind · 2025 Liberation Day

Signal trend charts display these events as stress period overlays, making it easy to see how individual signals behaved during past dislocations.

## How It Works

The system follows a daily pipeline:

1. **Data Collection** — Automated fetchers pull readings from public financial data sources
2. **Signal Processing** — Raw data is scored into normalized 0–100 sub-scores
3. **Scoring** — Sub-scores are aggregated into vector scores, then into the composite GSS Index
4. **Dashboard** — An interactive web application is updated and deployed

The system runs daily on a schedule aligned to US market hours.

## License

This project is proprietary. The dashboard is shared for informational purposes only. Source code is not publicly available.

---

*Built as a personal research tool. Not financial advice.*
