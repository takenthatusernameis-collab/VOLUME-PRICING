# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-14 10:54:45 UTC
- Latest workflow run: [49269199098](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/49269199098) · run #71, attempt 1 · success · schedule
- Latest processed daily candle: 2026-12-13 00:00:00 UTC
- Latest account event: 2026-12-14 10:52:25 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **READY**
- Active USDT-settled cross-margin perpetuals: 1102
- Strategy-eligible crypto/unclassified contracts: 607
- Excluded tokenized-stock suffix contracts (overlaps category counts): 457
- Excluded non-crypto categories: {'commodity': 15, 'equity': 164, 'fx': 6}
- MEXC tickers received: 1102
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1797120000000
- Portfolio decision: `PAIR_REBUILT`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- EDEN_USDT: ratio=46.64155848660333164217770989%, MEXC 24h change=0.167, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=21.95776151762535032014521509%, MEXC 24h change=0.0193, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.157435925447443329507316635%, MEXC 24h change=0.0093, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=1.755905007106529351492540451%, MEXC 24h change=0.0062, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=1.484953833005712627867087021%, MEXC 24h change=0.0172, market-cap source=coingecko match=exact_coingecko_top_2000
- YGG_USDT: ratio=1.403141259636037861353039956%, MEXC 24h change=0.0027, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- UMA_USDT: ratio=1.336926263234141030204246746%, MEXC 24h change=0.0004, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=1.231887308351514687557148994%, MEXC 24h change=0.056, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=1.213551428352151984475146421%, MEXC 24h change=0.0103, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=1.059374953025007979244646565%, MEXC 24h change=0.0531, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- CORE_USDT: ratio=3.268494222649269068340625818%, MEXC 24h change=-0.0285, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=2.279624180250089618961263522%, MEXC 24h change=-0.0255, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.930739319190398287413408312%, MEXC 24h change=-0.0151, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=1.692004083907291016141955221%, MEXC 24h change=-0.0942, market-cap source=coingecko match=exact_coingecko_top_2000
- GTC_USDT: ratio=1.283534787178476590897462784%, MEXC 24h change=-0.0091, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=1.115119323435346308493700255%, MEXC 24h change=-0.0143, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=0.8765389816752858708793233621%, MEXC 24h change=-0.0041, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ETHW_USDT: ratio=0.8060971939376088443962055867%, MEXC 24h change=-0.0225, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GALA_USDT: ratio=0.7424926714742632149365113841%, MEXC 24h change=-0.0115, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- USTC_USDT: ratio=0.6332943990124719251346715203%, MEXC 24h change=-0.0273, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **67.53547631 USDT** |
| Total return | -32.465% |
| Cash | 67.54654231 USDT |
| Unrealized P&L | -0.01106600 USDT |
| Fees paid | 0.18862569 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 2.000× NAV |
| Net exposure | 0.001× NAV |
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

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| EDEN_USDT | long | 481 | 0.14016 | 0.14031 | 67.489110 |
| CORE_USDT | short | 11888 | 0.005677 | 0.005684 | 67.571392 |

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
