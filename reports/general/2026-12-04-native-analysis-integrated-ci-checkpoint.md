# SignalVerse Native Analysis · official CI checkpoint

Date: 2026-12-04. Native source: `dad8f51009c6f38c5bcbda1ac46157b085659230`. This is an in-progress checkpoint. The active Native release was last verified as `d2a3ad10898eb8c4a47c44a5fe5bfc35a811f15b`.

## Integrated changes

The actual Native React app now uses the approved connected layout, sticky analysis and asset search controls, chart-toolbar settings, scenario paths, a price-volume overlay and weekly analysis across 13 weeks. The on-chart price and current candle use the same selected market quote. The closed candles remain available for engine evidence. The 13-week directional preview is experimental. Its holdout error was 22.57% across the horizon and 42.34% at week 13, compared with 22.39% and 41.89% for a constant baseline.

## Observed verifications

- Exact local tests passed: 23 Native scenarios, 34 live-chart cases and 43 Telegram publication/boundary cases. The exact unchanged callback that caused the prior official failure passed when independently re-executed against this source. Web and admin builds succeeded.
- In the local browser with public market data, daily and weekly BTC active candle closes matched the live quote. DASH search switched the chart. On a 390px viewport, true fullscreen exposed Analyze and its allowance, allowed scenario selection, and switched to a 13-week weekly horizon with the chart visible. No console errors were observed in these checks.
- Local planning selected all 75 original gates. The unchanged package producer generated an exact-source 8,335,271-byte diagnostic archive within the 8 MiB cap. Those temporary bytes were discarded.

## Publication and pending gates

One atomic Git push published the branch and main. The initial post-push API ref check was stale, and fresh Git and API reads verified both refs without a second push. [Official main/push attempt 1](https://github.com/signal0verse/signalverse-main/actions/runs/47304970759) is running on the owned isolated Linux runner. The prior official attempt stopped at source preservation and is not an acceptance source. This checkpoint records no production activation, official artifact acceptance, database backup, deployment approval, or post-release browser verification. All original official tests and acceptance gates remain required.

