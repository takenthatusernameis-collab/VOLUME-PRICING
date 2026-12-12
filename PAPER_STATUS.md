# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-12 03:36:37 UTC
- Latest workflow run: [48925673844](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/48925673844) · run #67, attempt 1 · success · schedule
- Latest processed daily candle: 2026-12-11 00:00:00 UTC
- Latest account event: 2026-12-12 03:34:11 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **READY**
- Active USDT-settled cross-margin perpetuals: 1099
- Strategy-eligible crypto/unclassified contracts: 606
- Excluded tokenized-stock suffix contracts (overlaps category counts): 456
- Excluded non-crypto categories: {'commodity': 15, 'equity': 160, 'fx': 6}
- MEXC tickers received: 1099
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1796947200000
- Portfolio decision: `PAIR_REBUILT`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- PREDICT_USDT: ratio=3.304541349029812138668984390%, MEXC 24h change=0.0855, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.070923223662043016791149548%, MEXC 24h change=0.0083, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=2.606927259870017147273212923%, MEXC 24h change=0.1867, market-cap source=coingecko match=exact_coingecko_top_2000
- BEL_USDT: ratio=1.925794480350754327409750635%, MEXC 24h change=0.0068, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=1.482241087396385708187891030%, MEXC 24h change=0.0042, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=1.191613686886181347805833883%, MEXC 24h change=0.0062, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=0.9253617626144300892372369645%, MEXC 24h change=0.0262, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.8777765729527149467938961933%, MEXC 24h change=0.0127, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ETHW_USDT: ratio=0.8127574175103042145522777185%, MEXC 24h change=0.0575, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- PEOPLE_USDT: ratio=0.7362608680021946328122332614%, MEXC 24h change=0.0129, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=38.81938689909943261018837358%, MEXC 24h change=-0.1508, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=23.96293807580876382191657226%, MEXC 24h change=-0.0137, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=14.81951484302695295290607755%, MEXC 24h change=-0.035, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- WOO_USDT: ratio=8.458731677114639653746567031%, MEXC 24h change=-0.015, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=5.163013145019910072482093794%, MEXC 24h change=-0.0057, market-cap source=coingecko match=exact_coingecko_top_2000
- UMA_USDT: ratio=3.750488439480943585838524325%, MEXC 24h change=-0.0345, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=2.468535667294391382285349731%, MEXC 24h change=-0.0099, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=2.364632116806340140317512398%, MEXC 24h change=-0.025, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=2.077525758559393252042351024%, MEXC 24h change=-0.0114, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- TRB_USDT: ratio=1.628211020019507340809767255%, MEXC 24h change=-0.0014, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **90.93706837 USDT** |
| Total return | -9.063% |
| Cash | 89.48459837 USDT |
| Unrealized P&L | +1.45247000 USDT |
| Fees paid | 0.12338963 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.960× NAV |
| Net exposure | 0.009× NAV |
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
| 2026-12-11 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 1 |
| 2026-12-11 10:25:51 UTC | 69.95279537 | 69.95279537 | +0.000% | 1 |
| 2026-12-12 00:00:00 UTC | 90.54582537 | 90.54582537 | +0.000% | 1 |
| 2026-12-12 03:35:57 UTC | 90.93706837 | 90.93706837 | +0.000% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| PREDICT_USDT | long | 101 | 0.8809712871287128712871287129 | 0.8786 | 88.738600 |
| EDEN_USDT | short | 1151 | 0.07924 | 0.07777 | 89.513270 |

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
