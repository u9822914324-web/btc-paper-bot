# BTC paper bot

**Fake money test.** Real Bitcoin prices from Binance, no real money used.

| | |
|---|---|
| Started with | $50.00 |
| Worth now | **$26.07** |
| Saved (profit set aside, never traded) | **$1.36** |
| Total profit (if sold now) | **-$23.93** (-47.86%) |
| Profit today (from sells, UTC) | **-$3.72** |
| Average per day | -$0.35 |
| Wins / safety exits | 83 / 17 |
| Right now | holding BTC (bought for $24.41) |
| BTC price | $48,397.04 |
| Updated | 2026-12-04 21:11 UTC (every hour + every trade) |

## Profit per day (from sells, UTC)

| Day | Profit |
|---|---|
| 2026-12-04 | -$3.72 |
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
2026-12-04 21:11 UTC  BUY  0.00049950 BTC @ 48,397.04 for $24.20
2026-12-04 20:11 UTC  SAFETY EXIT @ 48,396.59  loss $-2.13  now trading $24.57
2026-12-04 13:42 UTC  BUY  0.00049950 BTC @ 52,565.12 for $26.28
2026-12-04 13:41 UTC  SELL @ 52,612.81  profit $+0.11  saved $1.36
2026-12-04 12:30 UTC  BUY  0.00049950 BTC @ 52,291.74 for $26.15
2026-12-04 12:29 UTC  SELL @ 52,365.09  profit $+0.12  saved $1.36
2026-12-04 12:23 UTC  BUY  0.00049950 BTC @ 52,016.81 for $26.01
2026-12-04 12:21 UTC  SELL @ 51,984.09  profit $+0.16  saved $1.36
2026-12-04 10:27 UTC  BUY  0.00049950 BTC @ 51,515.87 for $25.76
2026-12-04 09:27 UTC  SAFETY EXIT @ 51,052.48  loss $-1.98  now trading $26.18
```

## How it works

- Trades $50 each time; profit above that is set aside, never traded
- Buys when BTC drops 0.3% below its 1-hour high
- Sells when up $0.10 after fees (0.1% per trade)
- Safety exit if down $2.00, then waits 60 min before buying again
