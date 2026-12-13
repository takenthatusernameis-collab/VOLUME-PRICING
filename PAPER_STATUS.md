# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-13 23:15:57 UTC
- Latest workflow run: [49177499393](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/49177499393) · run #70, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-11 00:00:00 UTC
- Latest account event: 2026-12-13 23:15:11 UTC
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
- Latest completed daily candle (UTC ms): 1797033600000
- Portfolio decision: `RETRY_EXECUTION_BLOCKED`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 47/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- Pending pair retry: \`RETRY_EXECUTION_BLOCKED\` (attempt 1)
- Execution check: MEXCExecutionUnavailable: No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: KIMCHI_USDT: ExecutionImpactExceeded: Modeled shortfall 257.5706161287690164378108990 b
- EDEN_USDT: ratio=40.96536351307371413843582659%, MEXC 24h change=0.0876, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=14.28827633292457171301635497%, MEXC 24h change=0.0321, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.684682111112686239208403623%, MEXC 24h change=0.0038, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=2.733701953010119054102628340%, MEXC 24h change=0.0029, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.843136034887120754975209491%, MEXC 24h change=0.0099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.218101668409067193458090513%, MEXC 24h change=0.0174, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=1.203735687983119838258909070%, MEXC 24h change=0.0161, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=1.081383854925160904440177712%, MEXC 24h change=0.0065, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=1.023103522699815262077211369%, MEXC 24h change=0.0201, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- UMA_USDT: ratio=0.9988790735938805758002029250%, MEXC 24h change=0.0334, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- KIMCHI_USDT: ratio=1533.092631641366223908918406%, MEXC 24h change=-0.043, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=28.11614368632695325922417556%, MEXC 24h change=-0.0649, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=2.365304100164196092619137282%, MEXC 24h change=-0.0245, market-cap source=coingecko match=exact_coingecko_top_2000
- AXIS_USDT: ratio=2.088462517529161973540762981%, MEXC 24h change=-0.0134, market-cap source=coingecko match=exact_coingecko_top_2000
- APE_USDT: ratio=1.518664392062529652886106141%, MEXC 24h change=-0.0332, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=0.9456517192166006134792199715%, MEXC 24h change=-0.0043, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.8784188923946592342154462170%, MEXC 24h change=-0.0233, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ETHW_USDT: ratio=0.8301606896331851432012610921%, MEXC 24h change=-0.015, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=0.7433650125157996240494742957%, MEXC 24h change=-0.0207, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- RLC_USDT: ratio=0.6295982128044502401865512214%, MEXC 24h change=-0.0143, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **67.57352334 USDT** |
| Total return | -32.426% |
| Cash | 67.57352334 USDT |
| Unrealized P&L | +0.00000000 USDT |
| Fees paid | 0.16164466 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 0.000× NAV |
| Net exposure | 0.000× NAV |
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

- Latest long / short allocation: **80.1% / 19.9%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+42.49%**.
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
