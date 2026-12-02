# Historical frequencies on the local BTC scenario chart

On 2026-12-02 the existing local SignalVerse chart gained a frequency, count
and highest/lowest label for its three illustrative seven-candle scenarios.
The earlier app observation supplied the report levels and context. The chart
continues to display the observed daily WAIT result alongside the scenarios.

The sample uses public Binance Spot BTC/USDT daily closes from 2021-12-02
through 2026-12-01. The calculation uses 150 earlier closes for indicator
warm-up. Candidate starting closes have Wilder RSI14 from 25 through 35 and
lie below EMA50. The earliest eligible starting close is selected, then the
next eligible close after its full seven-day window. The 40 windows are
nonoverlapping and every result was known by the example report's cutoff.

Each historical start uses the same relative distances as the chart's
observed price to its support and first supply level. The first daily close
at or below the lower boundary (about 4.27% down) counts as continued weakness.
The first daily close at or above the upper boundary (about 10.49% up) counts
as recovery. If neither boundary is reached in seven closes, the window is
neutral. Asymmetric, report-derived thresholds are part of these estimates.

| Scenario | Windows | Share |
| --- | ---: | ---: |
| Neutral | 21 / 40 | 52.5% |
| Continued weakness | 14 / 40 | 35% |
| Recovery | 5 / 40 | 12.5% |

These are sample frequencies for defined closing-price outcomes. The filter
uses two observable features as a proxy for similarity. The calculation does
not replay the full engine decision, evaluate a future engine confirmation,
calibrate live odds or assign a probability to an exact illustrated OHLC path.

The updated local page was checked in the browser at 999 CSS pixels. All
three controls switched their candle paths, the displayed ranks and counts
matched the captured sample, the method details opened, and the chart and
buttons fit the inspected width. The preview files and verified public candle
inputs were kept locally. Application source and the deployed product were
outside this update. No account, trading, Forex, or production action occurred.

The owner requested Latin digits. The updated page retained Persian RTL
and now shows 35%, 12.5%, and 52.5% with Latin digits. Browser readback
confirmed Latin digits in the percentages, sample counts, method details,
and chart while all seven illustrative candles still rendered.
