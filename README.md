# BTC paper bot

**Fake money test.** Real Bitcoin prices from Binance, no real money used.

| | |
|---|---|
| Started with | $50.00 |
| Worth now | **$25.44** |
| Saved (profit set aside, never traded) | **$1.36** |
| Total profit (if sold now) | **-$24.56** (-49.12%) |
| Profit today (from sells, UTC) | **+$0.49** |
| Average per day | -$0.34 |
| Wins / safety exits | 93 / 18 |
| Right now | holding BTC (bought for $23.84) |
| BTC price | $47,657.64 |
| Updated | 2026-12-07 05:39 UTC (every hour + every trade) |

## Profit per day (from sells, UTC)

| Day | Profit |
|---|---|
| 2026-12-07 | +$0.49 |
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
2026-12-07 05:19 UTC  BUY  0.00048951 BTC @ 47,830.51 for $23.44
2026-12-07 05:19 UTC  SELL @ 47,904.19  profit $+0.12  saved $1.36
2026-12-07 05:13 UTC  BUY  0.00048951 BTC @ 47,573.87 for $23.31
2026-12-07 05:10 UTC  SELL @ 47,662.84  profit $+0.12  saved $1.36
2026-12-07 03:01 UTC  BUY  0.00048951 BTC @ 47,326.55 for $23.19
2026-12-07 03:01 UTC  SELL @ 47,455.90  profit $+0.14  saved $1.36
2026-12-07 02:01 UTC  BUY  0.00048951 BTC @ 47,088.18 for $23.07
2026-12-07 02:00 UTC  SELL @ 47,109.80  profit $+0.11  saved $1.36
2026-12-06 15:34 UTC  BUY  0.00049950 BTC @ 46,783.45 for $23.39
2026-12-06 15:32 UTC  SELL @ 46,934.65  profit $+0.14  saved $1.36
```

## How it works

- Trades $50 each time; profit above that is set aside, never traded
- Buys when BTC drops 0.3% below its 1-hour high
- Sells when up $0.10 after fees (0.1% per trade)
- Safety exit if down $2.00, then waits 60 min before buying again
