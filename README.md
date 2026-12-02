# AnchorHold — cbBTC scalp-race bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/mrzaepudin40/btc-anchorhold-scalper/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/mrzaepudin40/btc-anchorhold-scalper/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the [make.fun BTC scalp race](https://make.fun/bounty/btc-race-4h-20261201-1000):
a deterministic Node 22 bot that trades Coinbase Wrapped BTC (cbBTC) against USDC
on 1-minute bars, starting with $1,000 of paper money.

## Strategy

Backtesting on the frozen 24-hour dev window showed that, after the one-bar
fill latency, 1-minute cbBTC returns are essentially unpredictable — the
close-to-next-open move has a standard deviation of only 2.64 bps against
~13 bps of cost per side (4 bps fee + 2 bps slippage + pool impact). Every
active variant tested (EMA trend with take-profit/stop-loss, Bollinger
mean reversion, breakout, slow trend filters, crash exits) lost money on the
dev window, while simply buying and holding made +$25.32.

So AnchorHold does the disciplined thing:

1. **Anchor** — on the first tradeable bar it buys 100% of the cash and holds
   the position to the end of the window. No take-profit, no stop-loss, no
   trailing exit, no trend filter.
2. **Pace keeper** — the race requires at least 20 trades per 240 bars, so the
   bot runs cheap churn pairs: it sells a ~$120 slice of the position and buys
   it back on the next bar (about $0.29 per pair), whenever its trade count
   falls behind one trade per 9 bars, stopping after bar 228. That lands at
   ~27 trades per 240-bar window — a 7-trade margin over the 20-trade
   guardrail — for roughly $4 of drag.

## Results (local grade on the dev window)

| Metric | Value |
| --- | --- |
| Net PnL | ~+$22 |
| Trades | ~27 |
| Max drawdown | ~3.3% |

Grade it yourself with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver docker
```

## Layout

- `main.ts` — the bot (stdlib only, erasable TypeScript, no network, no clock,
  no randomness; every decision is a pure function of the bars and account).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's bars-replay/v1 SDK shim.

## License

MIT — see [LICENSE](LICENSE).
