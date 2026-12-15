# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-15 08:08:06 UTC
- Latest workflow run: [49493757323](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/49493757323) · run #72, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-13 00:00:00 UTC
- Latest account event: 2026-12-15 08:05:54 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **EXECUTION_BLOCKED**
- Active USDT-settled cross-margin perpetuals: 1101
- Strategy-eligible crypto/unclassified contracts: 606
- Excluded tokenized-stock suffix contracts (overlaps category counts): 457
- Excluded non-crypto categories: {'commodity': 15, 'equity': 164, 'fx': 6}
- MEXC tickers received: 1101
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1797206400000
- Portfolio decision: `DAILY_REFRESH_BLOCKED:MEXCExecutionUnavailable:No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: GANG_USDT: ExecutionImpactExceeded: Modeled shortfall 139.600622044`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- GANG_USDT: ratio=18.95434830417238517106203927%, MEXC 24h change=0.0843, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=1.650581299227441561261195222%, MEXC 24h change=0.0167, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- PREDICT_USDT: ratio=0.5011528957673895933117971309%, MEXC 24h change=0.1055, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- USDC_USDT: ratio=0.001016040039991817848279356103%, MEXC 24h change=0.0002, market-cap source=coingecko match=exact_coingecko_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=74.52248924268943882985123852%, MEXC 24h change=-0.0913, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=4.493271781587040246984227785%, MEXC 24h change=-0.0406, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.148906838244715024744588590%, MEXC 24h change=-0.0486, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=3.009977309195823395934526175%, MEXC 24h change=-0.0541, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=2.372179841488875606116998913%, MEXC 24h change=-0.012, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=2.289860436074733831521032415%, MEXC 24h change=-0.0225, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=2.225465961361184912744754178%, MEXC 24h change=-0.046, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=2.138253390683310456788512475%, MEXC 24h change=-0.0454, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=2.045548770222482164229317557%, MEXC 24h change=-0.08, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=1.854655591470860669258827551%, MEXC 24h change=-0.0877, market-cap source=coingecko match=exact_coingecko_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **77.98962831 USDT** |
| Total return | -22.010% |
| Cash | 67.54654231 USDT |
| Unrealized P&L | +10.44308600 USDT |
| Fees paid | 0.18862569 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.747× NAV |
| Net exposure | 0.133× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -33.326% |
| Worst risk-session maximum drawdown | -25.754% |
| Sharpe ratio | Unavailable — sample gate not met |
| Sortino ratio | Unavailable — sample gate not met |
| Annualized daily volatility | Unavailable — sample gate not met |

### Maximum drawdown by risk session

| Session start (UTC) | Starting NAV | Latest NAV | Max drawdown | Marks |
|---|---:|---:|---:|---:|
| 2026-12-02 00:00:00 UTC | 100.00000000 | 100.00000000 | +0.000% | 2 |
| 2026-12-02 19:39:37 UTC | 100.23226857 | 101.26434857 | +0.000% | 2 |
| 2026-12-03 00:00:00 UTC | 101.26434857 | 87.00380857 | -14.082% | 1 |
| 2026-12-04 00:00:00 UTC | 87.00380857 | 69.41524712 | -20.216% | 2 |
| 2026-12-05 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 3 |
| 2026-12-06 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 4 |
| 2026-12-07 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 2 |
| 2026-12-08 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 2 |
| 2026-12-09 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 2 |
| 2026-12-10 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 2 |
| 2026-12-11 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 1 |
| 2026-12-11 10:25:51 UTC | 69.95279537 | 69.95279537 | +0.000% | 1 |
| 2026-12-12 00:00:00 UTC | 90.54582537 | 90.54582537 | +0.000% | 1 |
| 2026-12-12 03:35:57 UTC | 90.93706837 | 67.51687837 | -25.754% | 2 |
| 2026-12-13 00:00:00 UTC | 67.51687837 | 67.57352334 | +0.000% | 2 |
| 2026-12-14 00:00:00 UTC | 67.57352334 | 67.57352334 | +0.000% | 1 |
| 2026-12-14 10:54:02 UTC | 67.53547631 | 67.53547631 | +0.000% | 1 |
| 2026-12-15 00:00:00 UTC | 67.53547631 | 77.98962831 | +0.000% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| EDEN_USDT | long | 481 | 0.14016 | 0.15243 | 73.318830 |
| CORE_USDT | short | 11888 | 0.005677 | 0.005295 | 62.946960 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **20.4% / 79.6%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+50.27%**.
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
