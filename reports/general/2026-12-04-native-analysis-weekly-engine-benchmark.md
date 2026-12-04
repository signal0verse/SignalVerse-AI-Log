# SignalVerse 13-week preview and held-out benchmark

Date 2026-12-04, Asia/Kuala_Lumpur. Scope is the local analysis chart preview.

## Method

- Source checked out at `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`. The preview reads public Binance Spot weekly candles. The replay used 485 closed candles each for BTCUSDT and ETHUSDT and 329 for SOLUSDT.
- At each replay origin the preview computed four existing SignalVerse accumulation votes from the history up to that origin, and used the engine's existing causal RSI 14. It ranked the previous 20-candle price shape with Pearson similarity, exact vote agreement and RSI distance. Three to five non-overlapping earlier patterns with fully known continuations supplied a median path.
- A fixed grid of candidate path weights was evaluated on the first five chronological calibration windows. Both the held-out estimates and the current preview used that calibrated weight. The test windows had non-overlapping outcomes and remained chronological. Model and flat benchmark shared the same last closed candle price, and MAPE used the same 13 realized weekly closes per test window. The outcome horizon starts after the open week. An unavailable analog counted as flat in the per-window error.
- The chart shows the adjusted estimate and the flat line. A separate selectable overlay shows the unadjusted historical median. The expanded table shows the 13 projected weeks and the historical mean error by horizon. Live price continues to use the live quote path.

## Results

| Pair | Test windows | Valid matches | Adjusted MAPE | Flat MAPE | Unadjusted MAPE | Path weight |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| BTCUSDT | 7 | 7 | 16.01% | 16.01% | 20.68% | 0% |
| ETHUSDT | 7 | 6 | 27.43% | 27.43% | 32.26% | 0% |
| SOLUSDT | 0 | — | — | — | — | — |

The adjusted estimate and flat baseline tied for both evaluated pairs. SOLUSDT did not have enough independent chronological windows for this protocol. The test origins begin on 2024-10-28 UTC and the last evaluated candle opens on 2026-10-26 UTC. The BTCUSDT current model base is the 2026-11-23 UTC weekly candle, closed at 60,013.02 USDT. The adjusted current BTC path is flat; the unadjusted median ends at 71,093.65 USDT in the week that opens on 2027-03-01 UTC. The actual future error has yet to be observed. The sample size limits conclusions about out-of-sample performance.

## Verification and publication state

- 18 of 18 focused local tests passed. They cover chronology, disjoint match windows, flat fallback and the existing daily, weekly and chart helpers.
- The local HTTP comparison matched the preview's last closed BTC candle, all four weekly votes and RSI 14 exactly to the actual SignalVerse weekly review. The replay's public BTC input SHA-256 is `e2535c7ef0b6ef1ba704262623f63da4961b80f6644efcec5f599a7d380c52e1`.
- Browser verification showed 13 weekly points, the per-week table, toggle behavior for the model and the unadjusted path, and working daily/weekly switching. Selecting a scenario still brings up its individual historical path. Browser console inspection found no errors during these checks.
- Local preview edits sit outside the production repository. This work did not publish a source commit, trigger official CI or deploy an application release.

[Binance public kline data](https://github.com/binance/binance-public-data/blob/master/README.md#klines) · [Time-series cross-validation](https://otexts.robjhyndman.com/fpp3/tscv.html)
