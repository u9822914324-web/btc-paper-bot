# BTC paper bot

**Fake money test.** Real Bitcoin prices from Binance, no real money used.

| | |
|---|---|
| Started with | $50.00 |
| Worth now | **$27.54** |
| Saved (profit set aside, never traded) | **$1.36** |
| Total profit (if sold now) | **-$22.46** (-44.92%) |
| Profit today (from sells, UTC) | **-$1.98** |
| Average per day | -$0.33 |
| Wins / safety exits | 80 / 16 |
| Right now | holding BTC (bought for $26.09) |
| BTC price | $50,998.30 |
| Updated | 2026-12-04 11:27 UTC (every hour + every trade) |

## Profit per day (from sells, UTC)

| Day | Profit |
|---|---|
| 2026-12-04 | -$1.98 |
| 2026-12-03 | -$3.69 |
| 2026-12-01 | +$0.75 |
| 2026-11-30 | -$1.67 |
| 2026-11-27 | +$0.50 |
| 2026-11-26 | +$0.39 |
| 2026-11-25 | -$1.64 |
| 2026-11-23 | +$0.36 |
| 2026-11-22 | +$0.16 |
| 2026-11-21 | +$0.32 |
| 2026-11-20 | -$2.00 |
| 2026-11-19 | +$0.33 |
| 2026-11-18 | -$1.99 |
| 2026-11-15 | +$0.60 |
| 2026-11-14 | -$3.90 |
| 2026-11-13 | -$1.97 |
| 2026-11-11 | +$0.32 |
| 2026-11-10 | -$1.68 |
| 2026-11-05 | -$1.67 |
| 2026-11-04 | +$0.54 |
| 2026-11-02 | +$0.20 |
| 2026-11-01 | +$0.11 |
| 2026-10-30 | +$0.23 |
| 2026-10-29 | -$2.11 |
| 2026-10-22 | -$1.91 |
| 2026-10-21 | +$0.56 |
| 2026-10-20 | +$0.11 |
| 2026-10-16 | +$0.10 |
| 2026-10-15 | -$1.52 |
| 2026-10-13 | +$0.32 |
| 2026-10-12 | +$0.10 |
| 2026-10-11 | +$0.26 |
| 2026-10-07 | -$2.03 |
| 2026-10-02 | +$0.55 |
| 2026-09-30 | +$0.60 |
| 2026-09-29 | +$0.21 |

## Last 10 trades (newest first)

```
2026-12-04 10:27 UTC  BUY  0.00049950 BTC @ 51,515.87 for $25.76
2026-12-04 09:27 UTC  SAFETY EXIT @ 51,052.48  loss $-1.98  now trading $26.18
2026-12-03 16:06 UTC  BUY  0.00050949 BTC @ 54,836.46 for $27.97
2026-12-03 16:05 UTC  SELL @ 55,036.91  profit $+0.10  saved $1.36
2026-12-03 16:02 UTC  BUY  0.00050949 BTC @ 54,727.36 for $27.91
2026-12-03 16:01 UTC  SELL @ 54,815.59  profit $+0.10  saved $1.36
2026-12-03 15:54 UTC  BUY  0.00050949 BTC @ 54,515.77 for $27.80
2026-12-03 15:53 UTC  SELL @ 54,609.73  profit $+0.11  saved $1.36
2026-12-03 15:35 UTC  BUY  0.00050949 BTC @ 54,283.41 for $27.68
2026-12-03 15:34 UTC  SELL @ 54,476.34  profit $+0.16  saved $1.36
```

## How it works

- Trades $50 each time; profit above that is set aside, never traded
- Buys when BTC drops 0.3% below its 1-hour high
- Sells when up $0.10 after fees (0.1% per trade)
- Safety exit if down $2.00, then waits 60 min before buying again
