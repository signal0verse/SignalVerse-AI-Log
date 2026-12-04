# Native SignalVerse analysis release

Released on 4 December 2026 at 10:53 MYT. Active source is `d2a3ad10898eb8c4a47c44a5fe5bfc35a811f15b`. The unchanged pre-release source for rollback is `18a71fb2c4702e7d2629efc5eeeb92194546bd6d`. The shared app entry serves the new versioned assets and revalidates when reopened. Existing access and quota rules apply. [Live app](https://signal.easybitpay.com/) · [Official release](https://github.com/signal0verse/signalverse-main/actions/runs/47254559745)

## User-visible changes

The compact analysis layout displays the saved engine result, places the Analyze action and usage together in the sticky header, and keeps them available in fullscreen. Daily and weekly projections display seven candles for the selected timeframe when a matching report has sufficient evidence. The scenario controls start open and use green for recovery, red for weakness and yellow for neutral. The search includes the ranked top 200 and recognizes common symbol and Persian-name forms. The compact analysis workspace hides the purchase input and the old purchase and history shortcuts while preserving saved records and access policies.

## CI and release evidence

Exact main/push CI attempt 1 passed all 94 ordered steps, all 75 groups and 87 fragments, 84 existing CI self-tests, the 11 scoped scenario tests, the final audit, and four original compiler comparisons with zero introduced diagnostics. All required tests, individual test deadlines and release gates were retained. Earlier official attempts exposed a TypeScript compatibility issue, a historical JSX source contract failure and a six-hour whole-job timeout. The first two were fixed. The final exact main/push run had a scoped nine-hour whole-job limit and finished in 5 hours 54 minutes. [Official CI](https://github.com/signal0verse/signalverse-main/actions/runs/47168909227)

The official artifact was 8,294,026 bytes. Independent verification matched its provenance, digest, and 2,863 exported Git paths and modes. Artifact job metadata omitted the step list, so the ten ordered completions were verified from the authoritative job log and exact official job result. [Official artifact](https://github.com/signal0verse/signalverse-main/actions/runs/47246330272)

The fresh backup and isolated cold restore passed for 149 relations, full counts and catalog, and all 14 full-row digest comparisons. The controller timed out while the restore was still active. The retained on-host proof and successful unit exit established completion and temporary-cluster removal. One authorization admitted the exact retained artifact. All 11 official release steps passed. Owned runner registrations and containers for the accepted CI, artifact and release jobs were independently confirmed removed. The installed tree and public assets matched. Two checks 71 seconds apart showed stable service processes and healthy app, admin and API. The release preserved the runtime controls, schema and worker state.

## Checks on the live app

| Check | Observed outcome |
| --- | --- |
| Daily chart | The shared app rendered the BTC/USDT daily price chart. At 375 px, the fullscreen chart rendered without horizontal page overflow and showed the sticky Analyze action and usage area. |
| Live price | In two observations, the chart and asset header matched the exact timestamped Binance Spot trade. The exchange timestamp was 999 ms and 763 ms old at capture. |
| Asset search | `dash`, `DASH/USDT` and `دش` returned DASH in the app. The live catalog returned 200 unique symbols with consecutive ranks. |
| Weekly chart and saved scenarios | Local component checks and official CI covered the weekly rendering. Binance returned actual weekly candles. The guest app kept the daily selection under its access policy. The signed-in Telegram check is pending the user's launch of the mini app from its terms screen. No new analysis was run during the production check. |

