# Native Analysis scenario chart — release checkpoint, 2026-12-02

This checkpoint records source, market and browser evidence. Public deployment
is awaiting exact full CI, artifact verification and guarded delivery.

## Release attempts

[Main/push CI 46896311016](https://github.com/signal0verse/signalverse-main/actions/runs/46896311016)
for 7cd60482 completed with failure after 81 of 84 CI selftests passed. The
three failures exercised the original ticker receipt constructor, unique
live-mode chart binding and two-witness source verification. The final audit
denied advancement. The isolated task runner and registration were removed.
That run ended before artifact preparation, backup, Guard approval or deployment.

The corrected source, 89fb89d61ad6c54a901431859bd9148ec99216f6, keeps the original
test programs and expectations. The historical constructor assertion reads its
verified predecessor, while the actual ticker effect and current quote hook are
exercised with stale and cross-asset updates. The existing main chart quote
effect remains intact. The source verifier performs the existing two complete
witnesses with an equivalent regular-file and canonical-path condition.
Fresh local focused checks passed 3 original failures, 27 related chart checks
and 5 current checks. The local exact-source producer measured 8,285,729 bytes
under the unchanged 8,388,608-byte cap.

[Corrected official CI 46907903970](https://github.com/signal0verse/signalverse-main/actions/runs/46907903970)
uses the exact main/push corrected SHA and every original gate. The previously
deployed runtime is 385a9569. Official corrected CI and public activation remain pending.

The following dated market, browser and initial gate checks were collected on
7cd60482. The correction keeps the scenario and quote calculations the same.

## Public chart and scope

The native Telegram Analysis page uses the shared public application entry,
with the existing access and analysis permissions. The current daily engine
report can show seven illustrative future candle steps in one of three
selectable paths. The report's own levels and matching closed daily history
provide the reference. The interface displays Latin digits, historical
frequencies, and the highest and lowest counts. A percentage requires at
least 20 distinct nonoverlapping historical windows with the corresponding
RSI range and close relative to EMA 50. Candles are a visual scenario and
the percentage describes the historical sample.

The live annotation and the selected-asset price display share one selected
Binance Spot trade quote. The exchange trade time is visible. A recent-trades
request can recover a missing stream, preserving identity and timestamp checks.
Prices over 45 seconds old, cross-symbol quotes, malformed frames, and future
timestamps are rejected. Historical reports preserve their closed candles
and existing evidence.

## Market coverage

- The public catalog had 203 rows. 198 assets mapped to 197 active Binance
  Spot USDT pairs. All 198 yielded a current contiguous daily series for the
  initial check.
- The actual local native analysis engine and frozen scenario implementation
  were exercised with public data. All three paths rendered from valid
  reports for 191 assets. 170 had enough matching windows for percentages.
  21 showed an insufficient-sample result.
- Seven assets had 69–194 closed daily bars against the existing 200-bar
  native geometry requirement. The five catalog entries without an active
  matching pair were SILVER, OIL, LIT, HNT and DATA.
- The BTC sample contained 40 historical windows. Continued weakness was
  40%, conditional recovery 12.5%, and neutral range 47.5%.

## Live price and chart checks

A 30-second public feed sample observed 4,849 trades across 117 distinct
pairs. Trade-time age at the local probe was 688 ms median and 713 ms at
the 95th percentile. A later read of recent trades for the 80 other
distinct pairs returned a valid trade for each. 29 were within 45 seconds
and 51 were older. These are observations where the test was run and include
local clock and path effects.

In the browser preview with the actual native components and current public
market data, the selected-asset numeric price matched the plotted quote for
BTC and SHIB. The standard and fullscreen views displayed all seven selected
scenario bars. The phone-sized view did not overflow horizontally. Saved
history displayed its own chart without a live quote or forward candle layer.
The preview did not make production analysis or account requests.

## Pre-release validation

The frozen source passed 35 focused chart checks and 30 exact retained
runner/live-chart checks. The affected TypeScript inputs checked cleanly.
The web and admin bundles built successfully. The source was within the
existing 8 MiB producer cap at 8,285,074 bytes and 2,864 tracked paths.
The exact main-event plan selected all 75 original command groups. The
current production CI has five new regressions appended to the existing
live-chart test and keeps all prior test bodies and gate commands. The
exact release used the existing long server CI window after the immediately
preceding full run took about four hours.

