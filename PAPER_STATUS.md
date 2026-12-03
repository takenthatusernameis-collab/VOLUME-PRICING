# EXECUTION BLOCKED — PAPER ONLY — VOLUME PRICING $100 USDT

**EXECUTION BLOCKED · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-03 20:00:17 UTC
- Latest workflow run: [47190515377](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/47190515377) · run #48, attempt 1 · failure · schedule
- Latest processed daily candle: 2026-12-01 00:00:00 UTC
- Latest account event: 2026-12-03 19:58:04 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **EXECUTION_BLOCKED**
- Active USDT-settled cross-margin perpetuals: 1096
- Strategy-eligible crypto/unclassified contracts: 609
- Excluded tokenized-stock suffix contracts (overlaps category counts): 454
- Excluded non-crypto categories: {'commodity': 14, 'equity': 155, 'fx': 6}
- MEXC tickers received: 1096
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1796169600000
- Portfolio decision: `DAILY_REFRESH_BLOCKED:MEXCExecutionUnavailable:No candidate pair passed independent NAV sizing and public-depth checks; 1 fill attempt(s) failed; last failure: KIMCHI_USDT: ExecutionImpactExceeded: Modeled shortfall 73.32205301`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- APE_USDT: ratio=16.50693337037174076889347324%, MEXC 24h change=0.0073, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- USDC_USDT: ratio=0.002658815353185985999669657796%, MEXC 24h change=0.0001, market-cap source=coingecko match=exact_coingecko_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- KIMCHI_USDT: ratio=2683.160102866029771161964008%, MEXC 24h change=-0.099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=21.51555886896849064060647433%, MEXC 24h change=-0.0374, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=14.57447278476026351101288072%, MEXC 24h change=-0.0205, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=6.329583534272900335657778476%, MEXC 24h change=-0.0895, market-cap source=coingecko match=exact_coingecko_top_2000
- CORE_USDT: ratio=4.600021697374047634190032204%, MEXC 24h change=-0.0685, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=3.767108810013686338134126114%, MEXC 24h change=-0.0459, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.135564573553786251307402688%, MEXC 24h change=-0.0444, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=2.737536549217007356030662617%, MEXC 24h change=-0.0427, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=2.604219314155451052619660474%, MEXC 24h change=-0.0427, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- EDEN_USDT: ratio=2.395689626099042419865919264%, MEXC 24h change=-0.0434, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking and selected pair remain frozen for this UTC candle. Five-minute snapshots retry the same pair against fresh public order-book depth; no lower-ranked substitute is opened.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **87.00380857 USDT** |
| Total return | -12.996% |
| Cash | 99.98005857 USDT |
| Unrealized P&L | -12.97625000 USDT |
| Fees paid | 0.01994143 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 0.00000000 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.692× NAV |
| Net exposure | 0.164× NAV |
| Current drawdown from risk-window peak | -14.082% |
| Lifetime / cross-session maximum drawdown | -14.082% |
| Worst risk-session maximum drawdown | -14.082% |
| Sharpe ratio | Unavailable — sample gate not met |
| Sortino ratio | Unavailable — sample gate not met |
| Annualized daily volatility | Unavailable — sample gate not met |

### Maximum drawdown by risk session

| Session start (UTC) | Starting NAV | Latest NAV | Max drawdown | Marks |
|---|---:|---:|---:|---:|
| 2026-12-02 00:00:00 UTC | 100.00000000 | 100.00000000 | +0.000% | 2 |
| 2026-12-02 19:39:37 UTC | 100.23226857 | 101.26434857 | +0.000% | 2 |
| 2026-12-03 00:00:00 UTC | 101.26434857 | 87.00380857 | -14.082% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| EVAA_USDT | long | 5.6 | 17.5782 | 11.87 | 66.472000 |
| BLESS_USDT | short | 6510 | 0.015316 | 0.012399 | 80.717490 |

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
