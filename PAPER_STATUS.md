# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-24 16:39:33 UTC
- Latest workflow run: [51626666391](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/51626666391) · run #111, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-23 00:00:00 UTC
- Latest account event: 2026-12-24 09:21:36 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **READY**
- Active USDT-settled cross-margin perpetuals: not refreshed in snapshot mode
- Strategy-eligible crypto/unclassified contracts: —
- Excluded tokenized-stock suffix contracts (overlaps category counts): —
- Excluded non-crypto categories: {}
- MEXC tickers received: 0
- Missing tickers: 2
- History bootstrap remaining: not refreshed in snapshot mode
- API failures: 0
- Latest completed daily candle (UTC ms): 1797984000000
- Portfolio decision: `UNAVAILABLE_STALE_OR_MISSING_POSITION_MARK`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 43/44
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- GALA_USDT: ratio=3.132862538884134716617922428%, MEXC 24h change=0.0099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=2.284377008027848388035814118%, MEXC 24h change=0.0562, market-cap source=coingecko match=exact_coingecko_top_2000
- INJ_USDT: ratio=2.177104023014903469788494030%, MEXC 24h change=0.006, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- EDEN_USDT: ratio=1.885217458627726608914148068%, MEXC 24h change=0.0098, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.854778350382172430871538508%, MEXC 24h change=0.0012, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.9587910739054118744553142913%, MEXC 24h change=0.0114, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=0.9521835644098783234396333166%, MEXC 24h change=0.0274, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=0.8484757374164902844875050711%, MEXC 24h change=0.001, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=0.7625918238205252192393335363%, MEXC 24h change=0.0022, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LDO_USDT: ratio=0.6794854916906235451034386142%, MEXC 24h change=0.0544, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- BLUR_USDT: ratio=4.204310506430737543058611522%, MEXC 24h change=-0.0045, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.061605814382490339097253376%, MEXC 24h change=-0.0137, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=1.893701522660899465748585346%, MEXC 24h change=-0.1171, market-cap source=coingecko match=exact_coingecko_top_2000
- BEL_USDT: ratio=1.875491743789605874437021237%, MEXC 24h change=-0.0056, market-cap source=coingecko match=exact_coingecko_top_2000
- YGG_USDT: ratio=1.211273741409200409917598538%, MEXC 24h change=-0.0044, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=0.9125321761792220337444002831%, MEXC 24h change=-0.0052, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=0.8795696865639341484391721432%, MEXC 24h change=-0.0019, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ETHW_USDT: ratio=0.8065525638230023262837274750%, MEXC 24h change=-0.003, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GMX_USDT: ratio=0.1963770751660037357303722850%, MEXC 24h change=-0.0084, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- STX_USDT: ratio=0.06085486621334628268309142597%, MEXC 24h change=-0.0005, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **36.53078028 USDT** |
| Total return | -63.469% |
| Cash | 38.91758028 USDT |
| Unrealized P&L | -2.38680000 USDT |
| Fees paid | 0.27634489 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 44.72813116 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 2.275× NAV |
| Net exposure | 0.064× NAV |
| Current drawdown from risk-window peak | -5.985% |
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
| 2026-12-24 02:41:18 UTC | 38.85622028 | 36.53078028 | -5.985% | 2 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| GALA_USDT | long | 47810 | 0.000815 | 0.000845 | 40.399450 |
| BLUR_USDT | short | 13550 | 0.002871 | 0.003153 | 42.723150 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **64.8% / 35.2%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+12.71%**.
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
