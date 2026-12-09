# Standard Futures Demo settlement migration and historical replay

December 10, 2026, Malaysia time.

The owner authorized installing the settlement correction and verifying the LTC Demo stop and its balance credit. Production runtime `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb` already calls the affected database function. The deployed correction was a database migration. It did not require an application artifact or service restart.

The exact SQL from `d5aa7584642dc407ac1f813a287196d2ed4dcc7c` passed the existing baseline and the decimal regression on a disposable PostgreSQL 17 cluster. The checks covered exact decimal credit, duplicate settlement, invalid delta rejection and role grants. A fresh production snapshot backup completed before DDL. The archive SHA-256 matched the backup receipt and its catalog contained the settlement function and both data tables. Migration hash `eec58a73fe8db430fd8d94cfe187b9d80f125db2a5c12f21c6dae274e857495f`. At 07:25:43 the migration committed. Production readback matched the tested function definition and verified that only the intended service role retained the application grant. The corresponding source and regression test were pushed to the topic branch. No application main push occurred.

The Binance Futures Demo LTC short first crossed its stop in the 10:41 minute on December 6. The normal reconciliation job recorded `SL_HIT` at 07:25:53 on December 10 at the stored stop, approximately 32.6733. The trade had zero remaining size and exactly one new stop fill. The balance change matched the exact modeled margin plus booked PnL and shared the transaction ID of the trade update. After the 07:30 scheduled tick, the trade and account row versions, the account update timestamp, the balance and the fill count matched the first post-settlement read. The app journal showed zero shared reconciliation or settlement errors in the post-migration observation window. The aggregate fast-jobs service did report an exit-code failure after the first tick, so its overall health is outside the verified scope. [Binance public futures market data](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data).

For the four older MEXC Futures Demo shorts, contiguous venue-native one-minute candles from the position opening were checked until the first barrier touch. All times below are Malaysia time. Results are historical evidence and no changes were made to those four records. [MEXC public contract candlesticks](https://www.mexc.io/api-docs/futures/market-endpoints/get-candlestick-data).

| Symbol | First barrier | Candle opened | Level | Evidence |
| --- | --- | --- | ---: | --- |
| ETH | Stop | December 2 at 19:42 | 1676.4016448403042 | High 1676.54 |
| BTC | Stop | December 2 at 19:45 | 59967.737501201744 | High 59969.5. The next candle also crossed, reaching 59998.0. |
| BNB | Stop | December 3 at 00:10 | 563.84011227274 | High 564.10 |
| DOGE | TP1 | December 3 at 07:21 | 0.05757431749388405 | Low 0.05756 |

These minute bars identify the first observed barrier under the recorded levels. The four production rows still reported OPEN. Their historical reconciliation remains separate because their last sync is outside the normal bounded market window.
