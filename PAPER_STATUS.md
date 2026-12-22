# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-22 11:51:59 UTC
- Latest workflow run: [51050063006](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/51050063006) · run #102, attempt 1 · success · schedule
- Latest processed daily candle: 2026-12-21 00:00:00 UTC
- Latest account event: 2026-12-22 11:50:35 UTC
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
- Latest completed daily candle (UTC ms): 1797811200000
- Portfolio decision: `MONITORING_ONLY_NO_STRATEGY_DECISIONS`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 43/44
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- BLUR_USDT: ratio=8.127492422774806914172298717%, MEXC 24h change=0.0105, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- ALPINE_USDT: ratio=3.127276242671124820457274718%, MEXC 24h change=0.0257, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GTC_USDT: ratio=2.784638551463788256773554013%, MEXC 24h change=0.0948, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.756915502791707092261022819%, MEXC 24h change=0.0018, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- OP_USDT: ratio=1.692314008027783361139615707%, MEXC 24h change=0.006, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=1.556143576492733744598278829%, MEXC 24h change=0.0424, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=1.438051682611899002493358676%, MEXC 24h change=0.0069, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- DYDX_USDT: ratio=1.242256683214919418535022722%, MEXC 24h change=0.008, market-cap source=coingecko match=exact_coingecko_top_2000
- TRB_USDT: ratio=1.185670725915224501927923104%, MEXC 24h change=0.0117, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- SSV_USDT: ratio=0.9837190257069531471348578290%, MEXC 24h change=0.0207, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=6.024697365028321074847255254%, MEXC 24h change=-0.02, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GALA_USDT: ratio=5.596824321761332838403353413%, MEXC 24h change=-0.0261, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=1.678655884976746036717855825%, MEXC 24h change=-0.0382, market-cap source=coingecko match=exact_coingecko_top_2000
- CLAUDIA_USDT: ratio=1.196059471292865315348299411%, MEXC 24h change=-0.0141, market-cap source=coingecko match=exact_coingecko_top_2000
- WOO_USDT: ratio=1.050654724295483767972941653%, MEXC 24h change=-0.0101, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=0.5654682262255184856226364086%, MEXC 24h change=-0.0107, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- API3_USDT: ratio=0.5524334325608005131793207567%, MEXC 24h change=-0.0253, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- T_USDT: ratio=0.3135196250846046746579234664%, MEXC 24h change=-0.0033, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LDO_USDT: ratio=0.2997982556798282574369382776%, MEXC 24h change=-0.0107, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IMX_USDT: ratio=0.2985809244385103080121192742%, MEXC 24h change=-0.0028, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **39.31014558 USDT** |
| Total return | -60.690% |
| Cash | 37.80321558 USDT |
| Unrealized P&L | +1.50693000 USDT |
| Fees paid | 0.22157959 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 44.72813116 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.918× NAV |
| Net exposure | 0.041× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -62.772% |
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
| 2026-12-22 04:22:53 UTC | 37.69866558 | 39.31014558 | +0.000% | 2 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| BLUR_USDT | long | 13630 | 0.002774 | 0.002825 | 38.504750 |
| EDEN_USDT | short | 615 | 0.06128 | 0.05996 | 36.875400 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **73.8% / 26.2%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+30.81%**.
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
