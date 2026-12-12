# BTC paper bot

**Fake money test.** Real Bitcoin prices from Binance, no real money used.

| | |
|---|---|
| Started with | $50.00 |
| Worth now | **$25.14** |
| Saved (profit set aside, never traded) | **$1.36** |
| Total profit (if sold now) | **-$24.86** (-49.73%) |
| Profit today (from sells, UTC) | **+$0.32** |
| Average per day | -$0.33 |
| Wins / safety exits | 104 / 19 |
| Right now | holding BTC (bought for $23.50) |
| BTC price | $47,705.59 |
| Updated | 2026-12-12 09:14 UTC (every hour + every trade) |

## Profit per day (from sells, UTC)

| Day | Profit |
|---|---|
| 2026-12-12 | +$0.32 |
| 2026-12-11 | -$1.87 |
| 2026-12-09 | +$0.82 |
| 2026-12-07 | +$0.83 |
| 2026-12-06 | +$0.76 |
| 2026-12-05 | +$0.28 |
| 2026-12-04 | -$5.81 |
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
2026-12-12 09:14 UTC  BUY  0.00048951 BTC @ 47,705.59 for $23.38
2026-12-12 09:02 UTC  SELL @ 47,571.95  profit $+0.32  saved $1.36
2026-12-11 15:53 UTC  BUY  0.00048951 BTC @ 46,825.03 for $22.94
2026-12-11 15:53 UTC  SELL @ 46,769.77  profit $+0.14  saved $1.36
2026-12-11 15:37 UTC  BUY  0.00048951 BTC @ 46,370.85 for $22.72
2026-12-11 14:36 UTC  SAFETY EXIT @ 46,199.50  loss $-2.01  now trading $23.18
2026-12-09 14:46 UTC  BUY  0.00049950 BTC @ 50,133.92 for $25.07
2026-12-09 14:45 UTC  SELL @ 50,294.74  profit $+0.11  saved $1.36
2026-12-09 14:40 UTC  BUY  0.00049950 BTC @ 49,985.30 for $24.99
2026-12-09 14:39 UTC  SELL @ 50,076.37  profit $+0.13  saved $1.36
```

## How it works

- Trades $50 each time; profit above that is set aside, never traded
- Buys when BTC drops 0.3% below its 1-hour high
- Sells when up $0.10 after fees (0.1% per trade)
- Safety exit if down $2.00, then waits 60 min before buying again
