# BTC paper bot

**Fake money test.** Real Bitcoin prices from Binance, no real money used.

| | |
|---|---|
| Started with | $50.00 |
| Worth now | **$29.11** |
| Saved (profit set aside, never traded) | **$1.36** |
| Total profit (if sold now) | **-$20.89** (-41.78%) |
| Profit today (from sells, UTC) | **-$4.31** |
| Average per day | -$0.31 |
| Wins / safety exits | 75 / 15 |
| Right now | holding BTC (bought for $27.42) |
| BTC price | $53,739.16 |
| Updated | 2026-12-03 15:20 UTC (every hour + every trade) |

## Profit per day (from sells, UTC)

| Day | Profit |
|---|---|
| 2026-12-03 | -$4.31 |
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
2026-12-03 15:20 UTC  BUY  0.00049950 BTC @ 53,739.16 for $26.87
2026-12-03 14:18 UTC  SAFETY EXIT @ 52,969.95  loss $-4.31  now trading $27.32
2026-12-01 11:14 UTC  BUY  0.00050949 BTC @ 61,307.45 for $31.27
2026-12-01 10:58 UTC  SELL @ 61,351.10  profit $+0.12  saved $1.36
2026-12-01 09:09 UTC  BUY  0.00051948 BTC @ 61,001.09 for $31.72
2026-12-01 08:56 UTC  SELL @ 61,005.61  profit $+0.10  saved $1.36
2026-12-01 08:27 UTC  BUY  0.00051948 BTC @ 60,684.97 for $31.56
2026-12-01 08:27 UTC  SELL @ 60,643.21  profit $+0.53  saved $1.36
2026-11-30 23:09 UTC  BUY  0.00051948 BTC @ 59,499.33 for $30.94
2026-11-30 23:06 UTC  SELL @ 59,592.87  profit $+0.10  saved $1.36
```

## How it works

- Trades $50 each time; profit above that is set aside, never traded
- Buys when BTC drops 0.3% below its 1-hour high
- Sells when up $0.10 after fees (0.1% per trade)
- Safety exit if down $2.00, then waits 60 min before buying again
