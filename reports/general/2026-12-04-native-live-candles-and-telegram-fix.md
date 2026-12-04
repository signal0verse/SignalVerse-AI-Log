# Native open candles and daily Telegram coin selection

Date 4 December 2026 MYT. Candidate `0f79aa05af65b5f95bd8501c789284a6d7d19808` is on the verified review branch. The remote main ref was `d2a3ad10898eb8c4a47c44a5fe5bfc35a811f15b` before and after publication. This fix has local test evidence and is awaiting official CI and a guarded release. [Candidate source](https://github.com/signal0verse/signalverse-main/commit/0f79aa05af65b5f95bd8501c789284a6d7d19808)

## Daily and weekly charts

The chart previously drew the live trade line next to the last closed report candle without an open market candle. The live workspace now loads actual current-period and intervening Binance Spot bars. Its open candle updates from the same pair and trade as the live line. Report bars, RSI, explanatory evidence and previously published Telegram snapshots retain their original data. The seven illustrated scenario candles start in the next full period and keep report-derived levels and historical frequencies. [Binance market data API](https://developers.binance.com/en/docs/catalog/core-trading-spot-trading/api/rest-api/market#klinecandlestick-data)

The browser loaded native BTC/USDT daily and weekly OHLC. In the final sample both open candles and the live price label showed 52,242.50 USDT. An independent public Binance query matched the exact trade at 03:17:28.939 UTC. Sample ages were 1,091 ms for daily and 1,481 ms for weekly. Both displayed seven projected candles.

## Telegram dashboard and scheduler

The native admin panel now has a searchable multi-select for up to ten coins, plus a manual-symbol entry and suggestions for the manual composer. The existing revision-checked save preserves chosen symbols, languages and daily switch. Sending a manual draft refreshes receipts and preserves unsaved scheduling edits.

The prior daily dispatcher returned after one coin and language. One authenticated daily invocation now checks the due list with up to two analyses in flight, serial and paced publication, per-item failure isolation and a bounded start window. The response reports any deferred items. Existing date, enablement, destination and per-channel durable claims still control admission and prevent duplicate delivery on an uncertain acknowledgement. [Telegram send rate guidance](https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this)

The browser saved BTC, ETH and SOL in local memory. All three selections survived reload. Manual ETH daily and weekly previews rendered a genuine public-data analysis and produced a mocked receipt. One local scheduler invocation prepared and rendered all three saved coins using actual public candles and sent three mocked messages. An immediate repeat processed zero and sent zero. A separate fixture supplied two languages and a failed asset, and checked that the other items still ran and an uncertain receipt was never replayed.

## Verification and release status

- All 140 original Telegram and related chart cases passed. The original test files and exact case count were preserved.
- All 25 current chart cases passed, including 14 scenario and new delivery cases and the two exact predecessor/window checks repaired during preparation.
- Focused strict TypeScript, web and admin builds, three Node 22-targeted API bundles, and the Git diff check passed.
- The real local package function returned 8,299,386 bytes within its 8 MiB cap. No official artifact was retained for this candidate.
- An additional historical-wrapper probe was stopped after about 12 minutes and returned nonzero without completed assertion results. The whole official workflow and production delivery remain pending. No test was removed and no CI duration, deployment rule or scheduler configuration was changed.
- The dashboard test used volatile settings and mock Telegram delivery. No live Telegram post, settings write, trading action or deployment was performed.

