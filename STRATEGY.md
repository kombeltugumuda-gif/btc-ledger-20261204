# STRATEGY.md — Dip-buyer with a slow-trend filter

## Idea

On the practice window (1–4 Dec 2026, ETH/SOL/RAY vs BTC, 15-minute candles)
two facts dominate:

1. **15-minute returns are mildly mean-reverting.** Lag-1 autocorrelation of
   log returns is about −0.13 (ETH, SOL); a candle that closes well below its
   recent mean tends to bounce back within a few candles.
2. **The multi-hour drift is positive but slow.** All three assets gained
   7–10% vs BTC over the 3-day practice window, with buy-and-hold drawdowns
   of only 2–5%. The money is in riding the slow drift, not in chasing
   15-minute momentum — the house momentum baseline churned 440 trades, paid
   23% of the bankroll in fees, and finished at 0.62 BTC.

So the bot buys dips inside an uptrend and exits on the reversion, and
otherwise stays in BTC. Score is final BTC × (1 − worst drawdown), so
avoiding drawdowns matters as much as gaining: the bot trades rarely, in
small size, with wide stops.

## Rules

Per asset, on each closed candle (prices in pBTC per whole unit):

- **Entry — buy 20% of total holdings** when all of these hold:
  - close is at least 0.9% below the 12-candle simple moving average (the dip),
  - close is above the 24-candle SMA and the 24-candle return is positive
    (the slow trend is up),
  - the asset is not in re-entry cooldown, and fewer than 2 positions are held.
- **Exit — sell 100%** when any of these holds (at least 3 candles after the
  fill, so a fill is never dumped on its first candles):
  - close reverts to the 12-candle SMA (take the bounce),
  - take-profit: close ≥ entry × 1.02,
  - stop-loss: close ≤ entry × 0.98,
  - trailing stop: close ≤ peak close since entry × 0.975,
  - regime exit: 24-candle return below −0.5% (the slow trend turned down).
  - After an exit, 8 candles of cooldown (24 after a stop-loss).
- **Eligibility insurance** (an entry with no filled trade ranks below every
  entry that traded and takes no prize): if no trade has filled by step 180,
  the dip threshold relaxes to 0.4%; after step 250 with still no trade, buy
  20% on any 0.2% dip with the trend gate dropped. This guarantees at least
  one filled trade in any window.
- **No trading on the last two steps** — an order decided there never fills.
- Fills happen at the next candle's open, so the bot marks a position held
  only when the asset's next line arrives exactly one step later; a buy is
  sized 20% with at most two positions, so the spend never exceeds the BTC
  balance and no order is rejected for insufficient funds.

## Backtests

Simulated with an exact integer-math replay of the harness rules
(verified: it reproduces the house momentum baseline's grade-local result
to the pBTC: score 620,892,344,722, final 787,967,223,127, drawdown
212,032 ppm, 440 trades).

| Window | Score (BTC) |
|---|---|
| Practice (1–4 Dec, real data) | 1.006 |
| Time-reversed practice (downtrend mirror) | 0.998 |
| 6 synthetic up windows (AR(1) factor model calibrated to practice) | 0.995–1.000 |
| 4 synthetic down windows | 0.995–1.001 |
| 2 block-bootstrapped practice windows | 1.003–1.004 |
| Strong up / strong down / flat / high-vol synthetic | 0.991–0.998 |
| Persistent −10% / −20% crash mid-window | 0.997 / 0.999 |

Mean 0.998, worst 0.991 across 20 windows, at least two filled trades in
every window. The rejected alternative — a trend-riding mode that buys
breakouts above the short SMA in strong uptrends — scored up to 1.05 in a
strong rally but fell to 0.87 worst-case and churned 20–44 trades, so it
was dropped: the dip-only version wins on robustness. The previous
40%-size / 2-candle-hold version scored 1.0037 on practice with worst
0.978; halving the size to 20% and holding at least 3 candles cut the
worst drawdown from 2.5% to 1.5% and lifted the worst window to 0.991.

## Risks

- The final window (11–14 Dec) is recorded after entries close; if it is a
  smooth straight-line rally with no 0.8% dips, the bot trades little and
  scores near 1.00 while buy-and-hold entries score higher. The eligibility
  fallback bounds that case.
- If the final window crashes hard, the slow filter and stops cap the loss
  at roughly 2% per position; worst backtested crash score is 0.98.
