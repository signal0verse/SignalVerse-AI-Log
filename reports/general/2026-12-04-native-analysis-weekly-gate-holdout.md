# SignalVerse 13-week model with conditional forecasts

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview based on repository source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

## Decision rule and public replay

The existing 13-step ridge forecast and training coefficients were reused without refitting. The rule was fixed before reading the new holdout results. It shows an upward forecast with at least three native accumulation votes and bullish Supertrend, or a downward forecast with bearish Supertrend, RSI 14 at most 40 and zero accumulation votes. The fitted week-13 endpoint must agree with the evidence. Every point otherwise stays at the last closed weekly price. The current open weekly candle is excluded from the forecast inputs. These are preview rules for display.

The new holdout used public Binance Spot weekly closes for ADA, XLM, TRX, AVAX, DOT and UNI. All six markets were separate from the earlier ridge training and holdout cohorts, and the first origin shifted from 2024-01-08 to 2024-02-12 UTC. Every group uses the same nine non-overlapping 13-week outcome windows. The 54 asset-window observations share nine calendar blocks and are not 54 independent periods. The last realized candle opens on 2026-09-07 UTC. The unchanged always-on model and the flat baseline are scored on the exact same closes and base prices as the gated model.

The frozen local rule SHA-256 is `858e4b100442092515dafb562f8ebc642528ed695a051610448c221857d2ed02`.

## Results

| Pooled mean absolute percentage error | Gated model | Flat price | Always-on model |
| --- | ---: | ---: | ---: |
| All 13 weeks | 22.57% | 22.39% | 25.07% |
| Week 13 only | 42.34% | 41.89% | 47.75% |

| Asset | Active / tested | Gated all weeks | Flat all weeks | Gated week 13 | Flat week 13 |
| --- | ---: | ---: | ---: | ---: | ---: |
| ADA | 1 / 9 | 23.04% | 22.88% | 42.54% | 42.19% |
| XLM | 0 / 9 | 19.11% | 19.11% | 40.58% | 40.58% |
| TRX | 0 / 9 | 9.70% | 9.70% | 16.24% | 16.24% |
| AVAX | 0 / 9 | 24.71% | 24.71% | 41.94% | 41.94% |
| DOT | 0 / 9 | 26.96% | 26.96% | 45.06% | 45.06% |
| UNI | 1 / 9 | 31.92% | 30.96% | 67.66% | 65.35% |

The directional gate opened in 2 of 54 observations, both upward. On those two observations, gated and flat MAPE were 31.56% and 26.52% across the 13 weeks, and 72.53% and 60.55% at week 13. The sample provides no holdout coverage for an active downward forecast. The gated model improved on always-on forecasting in this sample. Flat still had the lowest error on both pooled measures.

## Local verification

- The 27 focused tests passed. New cases cover the exact evidence thresholds, contrary model direction, fixed fallback across all 13 dates, and paired scoring including the last week.
- Actual BTC weekly anchor, RSI, all four votes and Supertrend matched the engine review. The current BTC and UNI responses each had 13 points. BTC's flat display is anchored at 60,013.02 USDT.
- Browser verification showed both pooled error rows, six symbol rows, 13 per-week rows, daily and weekly switching, the full endpoint inside the main chart, and the historical UNI example with actual closes. The example is the latest directional case and was selected by date, not by its error. Browser console inspection found no errors during the checks.
- Work is isolated to the local preview. The production source, official CI and application deployment were outside this work.

[Binance public kline data](https://github.com/binance/binance-public-data/blob/master/README.md#klines) · [Time-series cross-validation](https://otexts.robjhyndman.com/fpp3/tscv.html)
