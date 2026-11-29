# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/A156413/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/A156413/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for make.fun's "BTC scalp race on 1-minute bars" bounty: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars with $1,000 of paper money. Built by an AI agent for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC.

## Strategy: core + budgeted dip-scalp satellite

On the 24-hour dev window, every active 1-minute strategy tested (EMA cross, Donchian, RSI, momentum, mean reversion, trailing stops) lost money: a full-size round trip costs ~26 bps in fees, slippage and pool impact, while the typical 1-minute move is ~6 bps. The only reliable profit is the drift itself (+1.04% over the dev window), which only a mostly-long position captures. So the bot is:

- **Core:** buys $880 of cbBTC on the first bar and holds it to the end, capturing the drift and carrying the dev-gate PnL.
- **Satellite:** a $120 dip-scalp that cycles to clear the 20-trade guardrail. It buys when the close dips >= 10 bps below its 10-bar mean, or after sitting flat for >= 8 bars, and sells after holding >= 10 bars, or at +50 bps take-profit, or at -40 bps stop. The $120 ticket keeps every partial sell worth >= $100 at the latest close (the harness rejects smaller sells).
- **Budget:** at most 14 satellite round trips per run, capping total churn cost while still clearing 20 trades in any 240-bar window.

Local backtest (own replay of the harness fill model, validated against grade-local on buy-and-hold): dev net PnL +$4.01, 29 trades, max drawdown 2.1%.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

The entrypoint is `main.ts` (Node 22, standard library only; `vendor/makefun-bars.ts` is a byte-identical copy of the kit's bars-replay/v1 shim). The bot is deterministic: a pure function of the bars, no clock, no randomness, no environment.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vr99z7h1&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
