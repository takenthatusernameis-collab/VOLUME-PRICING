# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-10 20:16:41 UTC
- Latest workflow run: [48637828526](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/48637828526) · run #65, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-05 00:00:00 UTC
- Latest account event: 2026-12-10 20:16:03 UTC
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
- Latest completed daily candle (UTC ms): 1796774400000
- Portfolio decision: `RETRY_EXECUTION_BLOCKED`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 45/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- Pending pair retry: \`RETRY_EXECUTION_BLOCKED\` (attempt 1)
- Execution check: MEXCExecutionUnavailable: No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: GANG_USDT: ExecutionImpactExceeded: Modeled shortfall 141.1174455759637709477943030 bps
- EDEN_USDT: ratio=67.50749672744195980379813172%, MEXC 24h change=0.1489, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=6.485486412020134914294385309%, MEXC 24h change=0.0021, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=6.085116616617690058703502223%, MEXC 24h change=0.0018, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=4.337784561179457587140053900%, MEXC 24h change=0.0077, market-cap source=coingecko match=exact_coingecko_top_2000
- INJ_USDT: ratio=2.166511969763592305565122518%, MEXC 24h change=0.0109, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=2.019281255457078102342728314%, MEXC 24h change=0.0037, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=0.8968101702715545463876560385%, MEXC 24h change=0.0087, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=0.8819573083309041578990263909%, MEXC 24h change=0.0125, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=0.7258818591752799739613342129%, MEXC 24h change=0.0034, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- RLC_USDT: ratio=0.6044554435782368201422329498%, MEXC 24h change=0.0282, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- GANG_USDT: ratio=23.79126022241888832449208652%, MEXC 24h change=-0.0561, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=14.02103129409557123947039796%, MEXC 24h change=-0.0452, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.162969788578411923981844968%, MEXC 24h change=-0.0004, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=2.659913460213628229592331043%, MEXC 24h change=-0.0387, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=2.558519068594538068902177122%, MEXC 24h change=-0.0202, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=2.431229814670730343650450014%, MEXC 24h change=-0.056, market-cap source=coingecko match=exact_coingecko_top_2000
- YGG_USDT: ratio=2.279123326329937663002340178%, MEXC 24h change=-0.0099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.878895181867879239872998403%, MEXC 24h change=-0.0076, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.233142953528367718523949643%, MEXC 24h change=-0.0099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=1.020159910752077196060940850%, MEXC 24h change=-0.0176, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **69.41524712 USDT** |
| Total return | -30.585% |
| Cash | 69.41524712 USDT |
| Unrealized P&L | +0.00000000 USDT |
| Fees paid | 0.03664088 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 0.000× NAV |
| Net exposure | 0.000× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -31.451% |
| Worst risk-session maximum drawdown | -20.216% |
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
