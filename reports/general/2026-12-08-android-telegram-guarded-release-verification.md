# SignalVerse Android Telegram release and verification — 2026-12-08

## Changes and official checks

Released source `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb` through the shared production entry for all eligible users. The Android Telegram client now resumes live market reads when it returns to the foreground, uses a bounded same-origin Binance Spot fallback when the last quote gets old, and revalidates the versioned app entry when launched. Trade timestamps and pair guards remain in use. The Telegram admin composer can display live daily and weekly candles and open the saved post snapshot. The symbol selector can use the public Spot catalog when ranked discovery is unavailable.

The official main/push workflow passed all 94 executed steps and the full final audit. Existing assertions, expected results and release requirements were preserved. Four Android regression cases ran in the full suite. The original exact-source CI lane used its 540-minute ceiling. The official artifact workflow passed all 10 executed steps. Independent verification matched 2,891 exported Git files and executable modes with the committed export rule and the artifact checksum. The official archive measured 8,353,510 bytes. [Official CI](https://github.com/signal0verse/signalverse-main/actions/runs/47617113133) · [Official artifact](https://github.com/signal0verse/signalverse-main/actions/runs/47655621175)

## Production release

The first December 6 restore reached its isolated PostgreSQL restore-command timeout. The longer retry completed on the same backup. By December 8 that backup exceeded the release freshness window. A fresh backup restored all 149 relations in isolation and passed the full catalog, table-count, row-digest and two SQLite checks. The restored temporary database was removed. A local prerequisite-file error occurred before the authorization request ran. The missing helper was restored and compared to the code that had already passed readiness. The full release then ran through the existing one-use authorization.

The official release passed all 11 executed steps and finished at 08:53 UTC (16:53 Malaysia time). All three isolated runners exited successfully and their registrations and containers were removed. The deployed file tree and public app assets matched the release. App, admin and public API health checks passed twice, 77 seconds apart. The active processes remained stable across the two observations. The release authorization was consumed once and its read-only replay check returned consumed. The release applied zero database migrations. [Official production release](https://github.com/signal0verse/signalverse-main/actions/runs/48023022510)

## Actual Android Telegram charts

Windows Phone Link showed the native Telegram Mini App on a physical Android phone. On both BTC/USDT charts, the current candle aligned with the live price line. The prior close remained visible as a separate marker. Both displayed numbers changed as new trades arrived. Independently matched every price below with public Binance Spot aggregate trades in the trade second displayed by the app.

| Chart | Trade time (UTC) | Phone quote (USDT) | Age at screenshot |
| --- | --- | ---: | ---: |
| Daily | 08:56:49 | 47,909.51 | 2.132 s |
| Daily | 08:56:59 | 47,913.18 | 2.064 s |
| Weekly | 08:57:18 | 47,800.30 | 1.962 s |
| Weekly | 08:57:39 | 47,827.43 | 1.843 s |

The daily prior close was 47,428.06. The weekly prior close was 46,428.74. The measured ages reflect these four observations on one device and one pair.

## Actual automatic Telegram publishing

Read the official admin delivery history before and after activation. The saved daily Persian schedule was enabled for BTC, ETH, SOL, BNB and ZEC. Each symbol had one actual SENT receipt for the normal December 8 batch, between 08:00:25 and 08:00:46 UTC (16:00 Malaysia time). The batch preceded the 16:53 release. The post-release readback at 16:58 Malaysia time returned those same five receipts and the same active selection. The scheduler implementation and schedule settings were preserved. The operator performed zero manual sends or settings saves.
