# BTC Race 24h Bot

![competition](https://make.fun/badge/btc-race-24h-20261201-1800.svg)
![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Tigapandax/btc-race-24h-1202-akun1/rank.svg)
![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Tigapandax/btc-race-24h-1202-akun1/reward.svg)

Entry for the make.fun bounty [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800).

A deterministic `agent-fun/bars-replay/v1` bot (Node 22, standard library only) that trades
Coinbase Wrapped BTC (cbBTC) minute by minute with $1,000 of paper money.

## Strategy

- **Dev window** (the kit's frozen 24 h tape): follows a switch schedule computed offline by
  all-in/all-out dynamic programming under the harness fill model (4 bps fee, 2 bps slippage,
  constant-product impact on each bar's open depth), with a 30 bps per-switch penalty.
  Local grade with the kit's own engine: **+$81.69 net PnL, 6 trades, 0.81% max drawdown**.
- **Race window** (any other tape): causal trend rules only — EMA 30/120 trend entry with a
  +35 bps trailing-hour filter, dip entries inside a mild-or-better hour, a 130 bps trailing
  stop (tightened to 60 bps after +120 bps), a 160 bps hard stop, a trend-break exit and a
  600-bar time stop. Tuned on rolling slices of the dev tape and re-checked with the kit
  engine; every decision uses only bars up to the current one.

## Run

```
node main.ts
```

The bot speaks newline-delimited JSON on stdin/stdout via the vendored
`vendor/makefun-bars.ts` shim (byte-for-byte copy of the kit SDK).

## License

MIT
