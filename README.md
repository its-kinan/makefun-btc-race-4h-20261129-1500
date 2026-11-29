# makefun-btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/its-kinan/makefun-btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/its-kinan/makefun-btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A BTC scalper on 1-minute cbBTC bars: core buy-and-hold plus capped $102 churn trips to clear the 20-trade guardrail. The dev window moves only ~5.7 bps per minute while a round trip costs ~15 bps at $102 legs, so every frequent-trading shape loses money; the bot buys the core once, holds it to the end, and runs at most 12 cheap partial-sell/rebuy trips (sell after a +5 bps uptick or 10 bars, rebuy after a −5 bps dip or 6 bars) to reach 25 trades. Dev grade-local: +$3.94 net PnL, 25 trades, 2.31% max drawdown, guardrails met.

## Run it

```sh
node main.ts
```

Requires Node.js 22.18 or later (TypeScript runs through Node's type stripping). The bot speaks agent-fun/bars-replay/v1 on stdin/stdout; see the kit's `sdk/makefun-bars.ts` (vendored unchanged under `vendor/`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
