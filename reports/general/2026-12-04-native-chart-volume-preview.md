# Native chart volume-at-price preview

## Scope

The owner marked the horizontal bars beside the candles and requested a
preview of just that volume layer. This is a local, interactive SignalVerse
preview with a BTC/USDT candle chart, horizontal volume bars inside the left
plot edge, daily/weekly views and a layer toggle. It includes no order-ladder
table or display of resting orders.

## Data and verification

Public Binance Spot candles were captured on 2026-12-04 at 12:06 MYT.
The chart uses 55 closed daily candles and 34 closed weekly candles. A volume
range estimate spreads each four-hour candle's public base volume across its
high–low price interval. Taker-buy base volume and remaining base volume supply
the two sides of each bar. This gives an estimate of executed volume at price.
Daily and weekly totals reconcile to the closed candles within rounding
precision. The source is the
[Binance public market-data documentation](https://github.com/binance/binance-public-data/blob/master/README.md#klines).

The standalone local checks covered inline source syntax, embedded volume
totals, price-bin selection, drawing geometry, layer toggle, reflow and frame
changes. The sandboxed browser preview displayed the aligned chart and bars
on desktop and at 390 pixels width. Browser controls switched between 33
populated weekly levels and 86 populated daily levels. Hiding the layer removed
the bars and their legend and details. Direct price-band selection was verified
in the local event harness.

Preview source SHA-256:
`f63c5059e0ab7465df644df449ed75ea5e6ff86494b5eb827bf052d4c0644930`.
The web application worktree stayed clean at local candidate
`0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`. This preview has no application
source commit, source push, or deployment.
