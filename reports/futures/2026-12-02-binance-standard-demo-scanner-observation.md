# Binance Standard Futures Demo scanner observation

## Metadata

- Date: 2026-12-02, Asia/Kuala_Lumpur (UTC+08:00).
- Scope: read-only observation after the owner restarted the scanner and reset the simulated balance. The selected venue was Binance in Standard Futures Demo.
- Production deployment marker: 385a9569d8cb8acf1530a4b7399dba0326c7cea8.

## Observations

- The reset balance and enabled scanner were visible in the signed-in app. The market scan advanced from 15:32 to 15:41 and then to 15:45 without a page reload or manual scan. The three runs each covered 514 contracts, with 68, 71, and 68 deep checks.
- The candidate status changed from waiting for automatic analysis to an explicit engine verdict. The final venue-scoped view showed a four-hour analysis, the reason TECHNICAL_PATTERN_NOT_CONFIRMED, and a last-attempt timestamp. The displayed timestamps put that attempt about 12 minutes after the original queue timestamp.
- The engine did not approve an entry for the observed evaluation. No new pending signal, open Demo position, or HTTP 503 was visible in the bounded observation. Backend error attribution and exchange execution were outside the verified result.
- The current list status said automatic analysis was running while a prior stop acknowledgement remained visible. The technical reason also displayed its untranslated code. Both observations concern the presentation in the current app.
- The systemd timer and the discovery and analysis runner gates were enabled. The 15:40 timer invocation completed successfully at 15:42:30. The app polls the saved scanner view through a read-only request every 30 seconds while visible. The market scan cadence and the separately budgeted analysis queue can advance independently.

## Completion and limits

The session used observation only and did not call an exchange order endpoint, run scanner jobs manually, change customer settings, access private database rows, or modify deployment or source. The Standard Futures Demo uses Binance market data with execution and balances simulated inside SignalVerse.
