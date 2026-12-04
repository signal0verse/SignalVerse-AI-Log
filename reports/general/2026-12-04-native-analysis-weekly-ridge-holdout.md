# SignalVerse 13-week regression model and cross-asset holdout

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview review at repository source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

## Protocol

The model uses robust ridge regression to estimate cumulative log returns for each of the 13 weekly closes after the open week. Its inputs are recent momentum, volatility, and the existing SignalVerse RSI 14, four accumulation votes, and chart Supertrend. Relative returns are scaled by trailing volatility. Coefficients were frozen before evaluating the holdout. The price-only ablation uses the same fit protocol with momentum and volatility. The flat baseline keeps the last closed weekly price across the horizon.

Training used 269 examples across BTC, ETH, BNB, XRP, LTC and SOL. The final training outcome closed before 2024-01-01 UTC. All training and replay OHLCV came from native public Binance Spot weekly candles. The six held-out assets were excluded from fitting. Their 10 synchronized, non-overlapping test windows give 60 asset-window pairs, with the first forecast origin on 2024-01-08 UTC and the last realized candle opening on 2026-11-16 UTC. Shared market periods are correlated, so 60 asset-window pairs represent 10 distinct time blocks.

The source SHA-256 recorded before evaluating was `644ebd6d217d7bfe7e8b817e3cdfe0d98c87687e4ec78f11262bf679e9f65886`. The preview uses the exact frozen coefficients and paired metrics.

## Results

| Held-out asset | 13-week path MAPE, engine | Flat MAPE | Price-only MAPE |
| --- | ---: | ---: | ---: |
| LINK | 26.39% | 24.56% | 26.02% |
| DOGE | 33.17% | 31.25% | 33.19% |
| BCH | 28.51% | 26.48% | 29.03% |
| ETC | 23.08% | 21.72% | 22.71% |
| ATOM | 24.91% | 25.68% | 25.44% |
| DASH | 32.26% | 28.90% | 31.71% |
| Pooled | 28.05% | 26.43% | 28.02% |

The engine model had lower average error on one of six assets and four of ten pooled time blocks. At the last horizon alone, pooled errors were 37.63% for the engine and 32.51% for flat. The aggregate engine evidence did not improve on the price-only ablation in this test. ATOM's lower average path error did not hold at the last horizon, where the engine was 36.73% and flat was 32.96%. These results do not establish an advantage for using the experimental model in production.

## Preview verification

- All 23 focused local tests passed, including prefix evidence, training cutoff, disjoint test windows, 13 timestamps, equal benchmark coverage, price-only ablation, and the original preview regressions.
- The BTC preview's closed-candle anchor, RSI, four votes and trend matched the actual SignalVerse weekly review. BTC and ATOM each returned all 13 forecast points.
- Browser checks confirmed the six-asset error table, 13 weekly rows, price-only toggle, daily/weekly navigation, and separate ATOM vs pooled results. The chart viewport was adjusted to include the actual week-13 endpoint when the asynchronous result arrives and after a reset. BTC and ATOM endpoints were verified in view. No browser console errors were observed during these checks.
- The preview keeps the live quote separate from the closed data used for the forecast. The model line remains experimental. Source publication, official CI and production deployment were outside this local review.

[Binance public kline data](https://github.com/binance/binance-public-data/blob/master/README.md#klines) · [Time-series cross-validation](https://otexts.robjhyndman.com/fpp3/tscv.html)
