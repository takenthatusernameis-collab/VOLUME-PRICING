# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2027-01-01 18:32:42 UTC
- Latest workflow run: [53180986498](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/53180986498) · run #143, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-30 00:00:00 UTC
- Latest account event: 2027-01-01 18:31:23 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **EXECUTION_BLOCKED**
- Active USDT-settled cross-margin perpetuals: not refreshed in snapshot mode
- Strategy-eligible crypto/unclassified contracts: —
- Excluded tokenized-stock suffix contracts (overlaps category counts): —
- Excluded non-crypto categories: {}
- MEXC tickers received: 0
- Missing tickers: 2
- History bootstrap remaining: not refreshed in snapshot mode
- API failures: 0
- Latest completed daily candle (UTC ms): 1798675200000
- Portfolio decision: `RETRY_EXECUTION_BLOCKED`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 43/44
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- Pending pair retry: \`RETRY_EXECUTION_BLOCKED\` (attempt 2)
- Execution check: MEXCExecutionUnavailable: No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: CLAUDIA_USDT: ExecutionImpactExceeded: Modeled shortfall 100.7646367486631398429297560 
- BLUR_USDT: ratio=4.479289218787934811117455073%, MEXC 24h change=0.0091, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.255766487612583554370364043%, MEXC 24h change=0.0264, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=2.537010364532069702065693006%, MEXC 24h change=0.0033, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=2.285259577688706573602634492%, MEXC 24h change=0.0511, market-cap source=coingecko match=exact_coingecko_top_2000
- BEL_USDT: ratio=1.818387041325511276558042520%, MEXC 24h change=0.0229, market-cap source=coingecko match=exact_coingecko_top_2000
- GALA_USDT: ratio=1.764001251091201303403498255%, MEXC 24h change=0.0012, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=1.550982622415144951630524697%, MEXC 24h change=0.0336, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=1.494605919175585928925886871%, MEXC 24h change=0.0142, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- EDEN_USDT: ratio=1.364346238436081163482037442%, MEXC 24h change=0.0084, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.276518187099173356686033579%, MEXC 24h change=0.0068, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- CLAUDIA_USDT: ratio=2.525214693720799023928214278%, MEXC 24h change=-0.0906, market-cap source=coingecko match=exact_coingecko_top_2000
- OP_USDT: ratio=1.074439288314875193208207220%, MEXC 24h change=-0.0041, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=1.071749119592994321460947450%, MEXC 24h change=-0.0053, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.9423624250767226877315328334%, MEXC 24h change=-0.0018, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LUNC_USDT: ratio=0.5405851688436685871300005127%, MEXC 24h change=-0.0178, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AR_USDT: ratio=0.4944228203600449654922490796%, MEXC 24h change=-0.0165, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LDO_USDT: ratio=0.4806996747202414445641863698%, MEXC 24h change=-0.0169, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=0.4542248364127584508049520843%, MEXC 24h change=-0.0122, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- DUSK_USDT: ratio=0.4417619210552003936083133358%, MEXC 24h change=-0.0075, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CVX_USDT: ratio=0.3691179579907589874410989204%, MEXC 24h change=-0.0211, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **46.31344886 USDT** |
| Total return | -53.687% |
| Cash | 45.41287886 USDT |
| Unrealized P&L | +0.90057000 USDT |
| Fees paid | 0.53096630 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 44.72813116 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.896× NAV |
| Net exposure | 0.006× NAV |
| Current drawdown from risk-window peak | -1.345% |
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
| 2026-12-30 00:32:33 UTC | 44.14006234 | 45.07645234 | -2.913% | 4 |
| 2026-12-31 00:00:00 UTC | 45.59203234 | 45.59203234 | +0.000% | 1 |
| 2026-12-31 01:47:44 UTC | 45.42560886 | 46.94504886 | -1.787% | 4 |
| 2027-01-01 00:00:00 UTC | 46.94504886 | 46.31344886 | -1.345% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| MAGIC_USDT | long | 530 | 0.08441 | 0.08312 | 44.053600 |
| AXIS_USDT | short | 607 | 0.07471 | 0.0721 | 43.764700 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **57.6% / 42.4%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+3.85%**.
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
