# Android Telegram price and publishing verification — 2026-12-06

## Live observation

The official Telegram mini app was checked on the linked physical Android device using Windows Phone Link. BTC daily and weekly charts rendered. The observed open candle aligned with the live line, while the saved weekly close was labeled separately. The daily and weekly header values matched Binance Spot trades at their displayed UTC times. One later weekly observation at 05:58:40 UTC still showed 44,004.16 from 05:58:24 UTC. The same public Binance pair recorded 196 newer aggregate trades in the intervening 15 seconds, ending at 43,994.80. This confirms a mobile quote delay in the observed session. The price paths involved public HTTP and WebSocket reads. Cookie removal was not needed for this verification.

The live Telegram admin had five saved symbols enabled for the daily Persian post. Its recent history showed 25 successful BTC receipts, all from before the multi-symbol rollout. The most recent successful receipt was December 5 at 08:00 UTC, before [the December 5 guarded release](https://github.com/signal0verse/signalverse-main/actions/runs/47510685614). Both existing admin preview intervals rendered the closed report view. The market picker also reported its ranked catalog unavailable. The first scheduled production result with the new multi-symbol code remained unobserved during this check.

## Candidate

Local commit `a48156e6d08aba8e0539ae2f5887bbd389e71e25` was prepared on `codex/telegram-analysis-mobile-20261206` from verified main `51fc6ba7a31e1cc3f31c2108b40742b27af82322`. The existing quote stream stays in use. A bounded same-origin Binance Spot read backs up blocked WebView requests and takes priority when the last polled quote grows old. The app rechecks price and candles when the WebView becomes visible or resumes. The original exchange trade timestamp, pair checks, and closed report are preserved.

At Telegram launch the native app revalidates its exact build entry and automatically replaces an older entry once per observed build. It keeps the original launch context and existing session storage. The admin composer offers current market prices in both timeframes and its exact saved snapshot for review. Published posts retain the saved snapshot. The symbol picker falls back to public Spot symbols if ranked discovery fails. The narrow preview layout fits mobile width.

## Verification and remaining checks

- 144 local checks passed across the preserved Telegram and standalone chart suites and four new mobile tests. Four additional focused original checks passed for the quote guard, active candles, multi-selector and scheduler. Web and admin builds passed, and both touched server handlers bundled. The original local packaging check retained the exact source identity at 8,351,353 bytes under the 8 MiB cap.
- A 390-pixel local browser check rendered both admin chart intervals with fresh quote timestamps, switched to the exact fixed view, and showed no horizontal overflow. The planned ranked-catalog failure exercised the public Spot symbol fallback.
- With real Binance candle inputs across seven timeframes for BTC, ETH, SOL, BNB and ZEC, the original daily scheduler processed all five in one run. The repeated run produced zero duplicate deliveries. The storage and Telegram send sink were local synthetic ports. No real post was sent during verification.
- The candidate remains local. Full official CI and guarded deployment of this candidate are pending, as are post-release physical Android verification and an observed multi-symbol production schedule run. Existing workflow, release gates, scheduler, user settings, and unrelated services were not changed.
