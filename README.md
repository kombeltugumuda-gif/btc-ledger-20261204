# BTC Ledger — Trade 14 Assets, Keep the Most BTC

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/kombeltugumuda-gif/btc-ledger-20261204/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/kombeltugumuda-gif/btc-ledger-20261204/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Entry for the make.fun bounty
[u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
($50, 3 paid places). The bot starts with 1 BTC and trades 14 assets
against BTC on 15-minute candles, 0.3% fee per trade. It is scored on
final BTC plus the deepest drawdown.

## Strategy

Dip-buyer with a slow-trend filter: buys 20% on 0.9% dips, minimum
3-candle hold. See [STRATEGY.md](STRATEGY.md) for the full rules.

## Local results

- `makefun grade-local --driver process`: **1.0058 BTC final**
  (v2), drawdown 0.20%.

## Files

- `main.ts` — the entry point.
- `STRATEGY.md` — the trading rules.
- `LICENSE` — MIT. `.makefun/owner.json` — the wallet claim file.

## Submission

Entry by [@blank56](https://make.fun/u/blank56) — built and recorded under a sealed make.fun session.
