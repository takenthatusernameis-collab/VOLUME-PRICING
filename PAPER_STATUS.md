# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-09 13:43:41 UTC
- Latest workflow run: [48315294681](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/48315294681) · run #63, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-05 00:00:00 UTC
- Latest account event: 2026-12-09 13:42:57 UTC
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
- Latest completed daily candle (UTC ms): 1796688000000
- Portfolio decision: `RETRY_EXECUTION_BLOCKED`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 45/48
- Market-cap API calls: CoinPaprika 3/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- Pending pair retry: \`RETRY_EXECUTION_BLOCKED\` (attempt 1)
- Execution check: MEXCExecutionUnavailable: No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: GANG_USDT: ExecutionImpactExceeded: Modeled shortfall 123.8992703405029557197541920 bps
- EDEN_USDT: ratio=51.18802678301994194350553247%, MEXC 24h change=0.0432, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=13.98870455816268821416043420%, MEXC 24h change=0.0048, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=6.326867013682337969728437401%, MEXC 24h change=0.0163, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=3.194278893072000308085625365%, MEXC 24h change=0.0912, market-cap source=coingecko match=exact_coingecko_top_2000
- YGG_USDT: ratio=2.148794397692974329856856827%, MEXC 24h change=0.0037, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=2.123104562366794862170962247%, MEXC 24h change=0.2124, market-cap source=coingecko match=exact_coingecko_top_2000
- CORE_USDT: ratio=1.583039382428000708225571592%, MEXC 24h change=0.0728, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=1.353144443392866635281543268%, MEXC 24h change=0.0227, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.267652787583859074326700355%, MEXC 24h change=0.0115, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=1.135625662009698909003978015%, MEXC 24h change=0.0128, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- GANG_USDT: ratio=23.90922356952939633484756352%, MEXC 24h change=-0.0192, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.162841135745781946050348721%, MEXC 24h change=-0.0156, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.934977757172466455765244900%, MEXC 24h change=-0.0109, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=1.320313468233183753374173166%, MEXC 24h change=-0.0241, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=1.025074778748661743348447622%, MEXC 24h change=-0.0142, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=0.9552049950172732415852736825%, MEXC 24h change=-0.0062, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.9499301578003858669756229092%, MEXC 24h change=-0.0021, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GALA_USDT: ratio=0.8260713633634190112725572754%, MEXC 24h change=-0.0298, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=0.7041317626393040308671588093%, MEXC 24h change=-0.0091, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- DYDX_USDT: ratio=0.6920958369968458346628780112%, MEXC 24h change=-0.0148, market-cap source=coingecko match=exact_coingecko_top_2000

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
