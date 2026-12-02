# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-02 19:45:24 UTC
- Latest workflow run: [46955409543](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/46955409543) · run #47, attempt 1 · success · push
- Latest processed daily candle: 2026-12-01 00:00:00 UTC
- Latest account event: 2026-12-02 19:44:49 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **READY**
- Active USDT-settled cross-margin perpetuals: not refreshed in snapshot mode
- Strategy-eligible crypto/unclassified contracts: —
- Excluded tokenized-stock suffix contracts (overlaps category counts): —
- Excluded non-crypto categories: {}
- MEXC tickers received: 2
- Missing tickers: 0
- History bootstrap remaining: not refreshed in snapshot mode
- API failures: 0
- Latest completed daily candle (UTC ms): 1796083200000
- Portfolio decision: `MONITORING_ONLY_NO_STRATEGY_DECISIONS`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 514/611
- Market-cap API calls: CoinPaprika 13/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- EVAA_USDT: ratio=169.2051199010543782422282435%, MEXC 24h change=0.0778, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- RIVER_USDT: ratio=41.61045455752353680560012928%, MEXC 24h change=0.068, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LAB_USDT: ratio=38.52822682402560022328480636%, MEXC 24h change=0.0114, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=17.36082285810794508649600695%, MEXC 24h change=0.0221, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- EUL_USDT: ratio=17.31816075842195829201558566%, MEXC 24h change=0.0123, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BTR_USDT: ratio=14.17477125174635083793232061%, MEXC 24h change=0.0053, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BULLA_USDT: ratio=12.56216513784612279706476300%, MEXC 24h change=0.018, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GUN_USDT: ratio=12.51549655645369818660131086%, MEXC 24h change=0.0013, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ESPORTS_USDT: ratio=9.770386342201540103848186802%, MEXC 24h change=0.0015, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BERA_USDT: ratio=9.019789737266570102288757444%, MEXC 24h change=0.0013, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- BLESS_USDT: ratio=47.31466264712228573982211984%, MEXC 24h change=-0.014, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=24.34908160450812051893564153%, MEXC 24h change=-0.0601, market-cap source=coingecko match=exact_coingecko_top_2000
- HANA_USDT: ratio=16.25761803731922509396783267%, MEXC 24h change=-0.0626, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- H_USDT: ratio=12.35604644505434056720763680%, MEXC 24h change=-0.0413, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AKE_USDT: ratio=10.65759757270984190306290867%, MEXC 24h change=-0.0172, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- UAI_USDT: ratio=7.429223231546963417774603688%, MEXC 24h change=-0.0017, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=7.381312335106387180230029799%, MEXC 24h change=-0.0165, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AGT_USDT: ratio=6.465622387322093496432067965%, MEXC 24h change=-0.0329, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=6.039999280939519936350773846%, MEXC 24h change=-0.1909, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TOWNS_USDT: ratio=5.776842408978161329449537055%, MEXC 24h change=-0.0066, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **101.26434857 USDT** |
| Total return | +1.264% |
| Cash | 99.98005857 USDT |
| Unrealized P&L | +1.28429000 USDT |
| Fees paid | 0.01994143 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 0.00000000 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.970× NAV |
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
| 2026-12-02 00:00:00 UTC | 100.00000000 | 100.00000000 | +0.000% | 2 |
| 2026-12-02 19:39:37 UTC | 100.23226857 | 101.26434857 | +0.000% | 2 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| EVAA_USDT | long | 5.6 | 17.5782 | 17.8087 | 99.728720 |
| BLESS_USDT | short | 6510 | 0.015316 | 0.015317 | 99.713670 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **32.6% / 67.4%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+16.87%**.
- Volatility observations used: **30**; status: `INVERSE_VOLATILITY_UNLEVERED`.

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
