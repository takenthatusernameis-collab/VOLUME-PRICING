# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-30 07:06:36 UTC
- Latest workflow run: [52699929663](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/52699929663) · run #134, attempt 1 · success · schedule
- Latest processed daily candle: 2026-12-29 00:00:00 UTC
- Latest account event: 2026-12-30 07:05:40 UTC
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
- Latest completed daily candle (UTC ms): 1798502400000
- Portfolio decision: `MONITORING_ONLY_NO_STRATEGY_DECISIONS`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 43/44
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- AXIS_USDT: ratio=3.836166340761327313993704560%, MEXC 24h change=0.0135, market-cap source=coingecko match=exact_coingecko_top_2000
- BLUR_USDT: ratio=3.050235032956000540668261844%, MEXC 24h change=0.0069, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=2.054161516338854949270046359%, MEXC 24h change=0.0802, market-cap source=coingecko match=exact_coingecko_top_2000
- TRB_USDT: ratio=1.483577857740779114726283553%, MEXC 24h change=0.0014, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=1.475260427743873528495373820%, MEXC 24h change=0.0258, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.393668461625348743519300593%, MEXC 24h change=0.0127, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GALA_USDT: ratio=1.154258965169965783168461832%, MEXC 24h change=0.0173, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=1.106265973317059451290937170%, MEXC 24h change=0.0552, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- DYDX_USDT: ratio=1.083278085082936592509555622%, MEXC 24h change=0.0097, market-cap source=coingecko match=exact_coingecko_top_2000
- INJ_USDT: ratio=1.067768613868699678351485517%, MEXC 24h change=0.0048, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=6.661754620974057610529619487%, MEXC 24h change=-0.0134, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=3.213737311672423232644122557%, MEXC 24h change=-0.0025, market-cap source=coingecko match=exact_coingecko_top_2000
- ALPINE_USDT: ratio=3.145693469911685867776106599%, MEXC 24h change=-0.0109, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.9536414666919134201457054120%, MEXC 24h change=-0.0162, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=0.8701422863736281660705744107%, MEXC 24h change=-0.008, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LDO_USDT: ratio=0.7489811790340441973138697206%, MEXC 24h change=-0.0036, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=0.6651505988667548491123203499%, MEXC 24h change=-0.0043, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- USTC_USDT: ratio=0.6492231950445589070139981213%, MEXC 24h change=-0.0032, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- PEOPLE_USDT: ratio=0.5898627915966290392513605152%, MEXC 24h change=-0.0029, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=0.5184640299933381950257219456%, MEXC 24h change=-0.0021, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **46.03702234 USDT** |
| Total return | -53.963% |
| Cash | 44.19505234 USDT |
| Unrealized P&L | +1.84197000 USDT |
| Fees paid | 0.49572283 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 44.72813116 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.919× NAV |
| Net exposure | 0.042× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -63.925% |
| Worst risk-session maximum drawdown | -51.522% |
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
| 2026-12-16 00:00:00 UTC | 77.98962831 | 37.81831494 | -51.522% | 3 |
| 2026-12-17 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 5 |
| 2026-12-18 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 4 |
| 2026-12-19 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 5 |
| 2026-12-20 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 6 |
| 2026-12-21 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 4 |
| 2026-12-22 00:00:00 UTC | 37.81831494 | 37.81831494 | +0.000% | 1 |
| 2026-12-22 04:22:53 UTC | 37.69866558 | 39.03008558 | -5.514% | 4 |
| 2026-12-23 00:00:00 UTC | 39.48717558 | 39.48717558 | +0.000% | 1 |
| 2026-12-23 03:31:26 UTC | 39.60716573 | 39.74723773 | -1.764% | 4 |
| 2026-12-24 00:00:00 UTC | 39.04182373 | 39.04182373 | +0.000% | 1 |
| 2026-12-24 02:41:18 UTC | 38.85622028 | 47.01718028 | -5.985% | 3 |
| 2026-12-25 00:00:00 UTC | 43.84971028 | 43.84971028 | +0.000% | 1 |
| 2026-12-25 01:46:52 UTC | 43.72871778 | 41.56077778 | -4.958% | 4 |
| 2026-12-26 00:00:00 UTC | 41.63649778 | 41.63649778 | +0.000% | 1 |
| 2026-12-26 00:51:41 UTC | 41.76177763 | 42.33826763 | -5.648% | 5 |
| 2026-12-27 00:00:00 UTC | 41.63593763 | 41.63593763 | +0.000% | 1 |
| 2026-12-27 01:45:27 UTC | 41.46319016 | 43.95948016 | -6.270% | 5 |
| 2026-12-28 00:00:00 UTC | 49.02342016 | 49.02342016 | +0.000% | 1 |
| 2026-12-28 02:47:58 UTC | 48.84943910 | 43.58278910 | -12.899% | 3 |
| 2026-12-29 00:00:00 UTC | 43.56613910 | 43.56613910 | +0.000% | 1 |
| 2026-12-29 03:38:56 UTC | 43.53854160 | 42.06420160 | -6.057% | 3 |
| 2026-12-30 00:00:00 UTC | 44.28706160 | 44.28706160 | +0.000% | 1 |
| 2026-12-30 00:32:33 UTC | 44.14006234 | 46.03702234 | +0.000% | 2 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| AXIS_USDT | long | 585 | 0.0756 | 0.07715 | 45.132750 |
| EDEN_USDT | short | 858 | 0.05146 | 0.05037 | 43.217460 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **77.2% / 22.8%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+41.66%**.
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
