# ACTIVE PAPER STATUS — VOLUME PRICING $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/workflows/volume-pricing-paper-cycle.yml)

- Account: `mexc-usdt-forward-volume-pricing-coinpaprika-100usdt-v3`
- Strategy generation: `volume-to-market-cap-first-positive-negative-coinpaprika-v3`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-12-11 10:26:39 UTC
- Latest workflow run: [48763036317](https://github.com/takenthatusernameis-collab/VOLUME-PRICING/actions/runs/48763036317) · run #66, attempt 1 · success · schedule
- Latest processed daily candle: 2026-12-10 00:00:00 UTC
- Latest account event: 2026-12-11 10:24:14 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC universe and data coverage

- Coverage state: **READY**
- Active USDT-settled cross-margin perpetuals: 1099
- Strategy-eligible crypto/unclassified contracts: 607
- Excluded tokenized-stock suffix contracts (overlaps category counts): 455
- Excluded non-crypto categories: {'commodity': 15, 'equity': 159, 'fx': 6}
- MEXC tickers received: 1099
- Missing tickers: 0
- History bootstrap remaining: 0
- API failures: 0
- Latest completed daily candle (UTC ms): 1796860800000
- Portfolio decision: `PAIR_REBUILT`
- Market-cap provider: coinpaprika+coingecko — Powered by CoinPaprika; Powered by CoinGecko
- Fresh market-cap matches: 46/48
- Market-cap API calls: CoinPaprika 2/642; CoinGecko 8/8

### Volume-to-market-cap ranking

Numerator: MEXC rolling 24-hour USDT quote turnover. Denominator: circulating market capitalization in USD.

**Highest-ranked positive 24-hour change candidates (long side):**
- WOO_USDT: ratio=10.04536394130762845715929419%, MEXC 24h change=0.135, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BLUR_USDT: ratio=8.101678582185949129067543400%, MEXC 24h change=0.0509, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- AXIS_USDT: ratio=5.558742020912727525942075791%, MEXC 24h change=0.1131, market-cap source=coingecko match=exact_coingecko_top_2000
- ALPINE_USDT: ratio=3.088291286741477667556196787%, MEXC 24h change=0.0029, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- YGG_USDT: ratio=2.311220431092367651189939965%, MEXC 24h change=0.0057, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- BEL_USDT: ratio=1.980621065953272036482795046%, MEXC 24h change=0.0324, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- PREDICT_USDT: ratio=1.267119360318101568295826460%, MEXC 24h change=0.0278, market-cap source=coingecko match=exact_coingecko_top_2000
- SSV_USDT: ratio=0.9008791527764609233794112717%, MEXC 24h change=0.0038, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- RLC_USDT: ratio=0.8864504928047506209285015457%, MEXC 24h change=0.0473, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- MAGIC_USDT: ratio=0.7874041578175196348625972031%, MEXC 24h change=0.0255, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

**Highest-ranked negative 24-hour change candidates (short side):**
- EDEN_USDT: ratio=70.16585008955699790128105894%, MEXC 24h change=-0.0625, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- GANG_USDT: ratio=25.45181300244395024085876168%, MEXC 24h change=-0.0077, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- UMA_USDT: ratio=21.72793843183449565692685593%, MEXC 24h change=-0.098, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- APE_USDT: ratio=7.407925563319955967412047653%, MEXC 24h change=-0.0878, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- IOTX_USDT: ratio=5.205072283705359075912753168%, MEXC 24h change=-0.095, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- INJ_USDT: ratio=3.717342579377981591679313311%, MEXC 24h change=-0.0446, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CORE_USDT: ratio=2.299989334506667698169404984%, MEXC 24h change=-0.0244, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- CLAUDIA_USDT: ratio=1.677982895339973382777298377%, MEXC 24h change=-0.1239, market-cap source=coingecko match=exact_coingecko_top_2000
- API3_USDT: ratio=1.642643263579327502977016466%, MEXC 24h change=-0.0243, market-cap source=coinpaprika match=exact_coinpaprika_top_2000
- LQTY_USDT: ratio=1.374431818055374027139646551%, MEXC 24h change=-0.0336, market-cap source=coinpaprika match=exact_coinpaprika_top_2000

The daily ranking is frozen for this UTC candle. Five-minute runs update paper NAV, funding, risk and any pending-entry retry. No live orders are submitted.

## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **69.95279537 USDT** |
| Total return | -30.047% |
| Cash | 69.38733537 USDT |
| Unrealized P&L | +0.56546000 USDT |
| Fees paid | 0.06455263 USDT |
| Confirmed funding | +0.00000000 USDT |
| Cumulative modeled liquidation shortfall | 33.39478800 USDT |
| Margin model | `isolated_simulation_95pct_initial_margin_loss_cap` |
| Gross exposure | 1.984× NAV |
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
| 2026-12-11 00:00:00 UTC | 69.41524712 | 69.41524712 | +0.000% | 1 |
| 2026-12-11 10:25:51 UTC | 69.95279537 | 69.95279537 | +0.000% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| WOO_USDT | long | 5401 | 0.01287 | 0.01285 | 69.402850 |
| EDEN_USDT | short | 596 | 0.11753 | 0.1164 | 69.374400 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The path retains the same total gross exposure and 2x per-leg leverage cap as the primary book; no volatility-matching leverage overlay is applied. Estimates use only data available at that rebalance.

- Latest long / short allocation: **70.9% / 29.1%** of alternative gross notional.
- Gross-exposure multiplier (fixed): **1.000×**.
- Estimated base volatility reduction before leverage: **+25.69%**.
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
