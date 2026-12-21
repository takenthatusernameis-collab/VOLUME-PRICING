# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-21 23:45:12 UTC
- Latest workflow run: [50927994560](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/50927994560) · run #100, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-15 00:00:00 UTC
- Latest account event: 2026-12-21 23:44:10 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **EXECUTION_BLOCKED**
- Active USDT-settled cross-margin perpetuals: not refreshed in snapshot mode
- Strategy-eligible crypto/unclassified contracts: —
- Excluded tokenized-stock suffix contracts (overlaps category counts): —
- Excluded non-crypto categories: {}
- MEXC tickers received: 0
- Missing tickers: 0
- History bootstrap remaining: not refreshed in snapshot mode
- API failures: 0
- Latest completed daily candle (UTC ms): 1797724800000
- Portfolio decision: `RETRY_EXECUTION_BLOCKED`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/47
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- Pending pair retry: \`RETRY_EXECUTION_BLOCKED\` (attempt 3)
- Execution check: MEXCExecutionUnavailable: No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: KIMCHI_USDT: MEXCAPIError: MEXC order book has an empty side for KIMCHI_USDT
- KIMCHI_USDT: ratio=1210.019548868617462385973226%, MEXC 24h change=0.2044, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=5.508444608133323230218416716%, MEXC 24h change=0.0197, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=1.361329270717754892683735777%, MEXC 24h change=0.0011, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- UMA_USDT: ratio=0.6576993820907283975955317367%, MEXC 24h change=0.0057, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- DUSK_USDT: ratio=0.3730323880125791305056727239%, MEXC 24h change=0.0008, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TWT_USDT: ratio=0.1337686279982293160428605739%, MEXC 24h change=0.0174, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=12.59408705055014545898350119%, MEXC 24h change=-0.0325, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GALA_USDT: ratio=11.45930526971944713587097727%, MEXC 24h change=-0.0462, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.372785716435610187754708917%, MEXC 24h change=-0.0288, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=3.302092056529316348080747924%, MEXC 24h change=-0.0141, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=2.061503388857838337549268778%, MEXC 24h change=-0.0045, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.998263632666317504996035357%, MEXC 24h change=-0.0154, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=1.918742617674074627717011823%, MEXC 24h change=-0.0614, market-cap source=coingecko match=exact_coingecko_top_2000
- INJ_USDT: ratio=1.769945417141788540862541846%, MEXC 24h change=-0.0273, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=1.657197350362255609597523902%, MEXC 24h change=-0.015, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=1.513124818718130701572215109%, MEXC 24h change=-0.0252, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **37.81831494 USDT** |
| Total return | -62.182% |
| Cash | 37.81831494 USDT |
| Unrealized P&L | +0.00000000 USDT |
| Fees paid | 0.20648022 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 44.72813116 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 0.000× NAV |
| Net exposure | 0.000× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -62.664% |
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
