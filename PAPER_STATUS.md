# BOOTSTRAPPING PAPER STATUS — VOLUME PRICING $100 USDT

**BOOTSTRAPPING · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-02 19:24:30 UTC
- Latest workflow run: [46950779067](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/46950779067) · run #45, attempt 1 · failure · push
- Latest processed daily candle: 2026-12-01 00:00 UTC
- Latest account event: 2026-12-02 19:23:59 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **BOOTSTRAPPING**
- Active USDT-settled cross-margin perpetuals: 1091
- Strategy-eligible crypto/unclassified contracts: 609
- Excluded tokenized-stock suffix contracts (overlaps category counts): 449
- Excluded non-crypto categories: {'commodity': 14, 'equity': 150, 'fx': 6}
- MEXC tickers received: 1091
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1796083200000
- Portfolio decision: `BLOCKED_INCOMPLETE_MARKET_DATA`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 514/611
- Market-cap API calls: CoinPaprika 13/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- No eligible positive-change candidate.

**Highest-ranked negative 24-hour change candidates (short side):**
- No eligible negative-change candidate.

Portfolio entry remains blocked until MEXC history and ticker coverage pass.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **100.00000000 USDT** |
| Total return | +0.000% |
| Cash | 100.00000000 USDT |
| Unrealized P&L | +0.00000000 USDT |
| Fees paid | 0.00000000 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 0.00000000 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 0.000× NAV |
| Net exposure | 0.000× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | +0.000% |
| Worst risk-session maximum drawdown | +0.000% |
| Sharpe ratio | Unavailable — sample gate not met |
| Sortino ratio | Unavailable — sample gate not met |
| Annualized daily volatility | Unavailable — sample gate not met |

### Maximum drawdown by risk session

| Session start (UTC) | Starting NAV | Latest NAV | Max drawdown | Marks |
|---|---:|---:|---:|---:|
| 2026-12-02 00:00:00 UTC | 100.00000000 | 100.00000000 | +0.000% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| No open positions yet | — | — | — | — | — |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **50.0% / 50.0%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+0.00%**.
- Volatility observations used: **0**; status: `AWAITING_FIRST_PAIR`.

![Inverse-volatility alternative equity curve](alternative_path_equity_curve.svg)

**Model limitations:** the counterfactual scales observed primary entry/exit fees and funding by shadow notional. It does not model additional nonlinear market impact, depth constraints, liquidation limits or exchange leverage caps for larger hypothetical exposure. It is not an executable leverage recommendation.

## Next workflow action

The next daily decision requires a newer completed UTC candle and a passing data-coverage gate.

The daily-candle watermark is not advanced by this report. Only the paper workflow can consume a completed candle after full-history and execution gates pass. A blocked or incomplete run remains visible.

## Historical separation

The prior v2 account is retained unchanged on the state-coinpaprika-v2 branch, including its negative-NAV loss event and emergency-stop history. This v3 account is a separate 100 USDT paper generation using the isolated-margin loss cap; v2 performance is excluded from v3 NAV, returns, and equity curves. The current immutable v3 paper ledger is on the state-coinpaprika-v3 branch.

## Alternative-path reconstruction notes

- No reconstruction warnings.

This is the current live status page for the isolated CoinPaprika-only v3 paper simulation.
