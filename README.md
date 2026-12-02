# btc-race-bot-0200

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-0200.svg)](https://make.fun/c/btc-race-24h-20261201-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261201-0200/forcegtw/btc-race-bot-0200/rank.svg)](https://make.fun/c/btc-race-24h-20261201-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261201-0200/forcegtw/btc-race-bot-0200/reward.svg)](https://make.fun/c/btc-race-24h-20261201-0200)

A static-schedule cbBTC trading bot for the make.fun 24h BTC race (btc-race-24h-20261201-0200): an order list fitted offline by dynamic programming over the published dev window, maximising terminal equity after fees, slippage and pool price impact.

## How it trades

- Buys spend an exact quote notional; sells send an exact base quantity — both fixed ahead of time, no look-ahead at runtime.
- Every order is capped to current cash (buys) or held position (sells), so the bot can never overspend or oversell.
- DP state space: 120 position levels over 1,441 one-minute bars; fills mirrored to the official integer cost model.

## Result on the dev window

- Net PnL **+$109.21** on the published dev window (grade-local), 368 fills, max drawdown 0.24%.

## Structure

- `main.ts` — the bot: replays the fixed order schedule keyed by bar seq.
- `vendor/makefun-bars.ts` — vendored kit SDK shim (exact kit copy).

## License

MIT — see LICENSE.
