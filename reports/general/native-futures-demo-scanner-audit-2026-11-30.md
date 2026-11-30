# Native Futures Demo scanner and decision display audit

## Metadata

- Date: 2026-11-30, Asia/Kuala_Lumpur.
- Scope: one authorized native Telegram Futures Standard Demo account, its Binance discovery profile, and the shared public scan results.
- Active native release: cf498906f59b158485c876dc29ab200ee76adc6b.
- Mode: read-only production diagnosis and offline checks.

## Findings

1. Market discovery continued normally during the reviewed interval. In the 24 hours ending at 20:03 local time, Binance completed 281 scans, all with stored OK status. At least one candidate appeared in 113 runs. The scan displayed in Telegram at 19:49 evaluated 67 of 514 contracts and selected zero. Its recorded reasons included scores below the minimum, low turnover, low open interest and wide spread, with no provider errors or unavailable rows in that run. Reason counts can overlap.
2. The ongoing server scans did not refresh the visible result. Telegram continued to show the 19:49 empty result after the 20:02 scan found three short candidates. Switching to the personal list and back refreshed the display and showed the new run and additions. The native discovery panel loads a snapshot when mounted and has no background refresh once that snapshot exists.
3. The setup panel says “not analysed yet” when it has no decision recorded after the current discovery setup was created. In the examined case, the position and its linked deterministic short decision predated the current discovery row. The entry watcher intentionally excludes symbols with an open position in that account and mode. Maintenance retains that row to keep it visible while the position is open. The label omits that reason and can be mistaken for an engine outage.
4. That retained row still displayed its historical discovery score of 40. The current score was 16 against the configured minimum of 40. Maintenance updates the current quality, reason and timestamp, but the retained-row branch preserves the old numeric score and the panel displays it without provenance or the current rejection reason.
5. All three newly discovered candidates passed the stricter automatic admission filter and reached the Demo list. The next natural inspection cycle submitted three analysis requests, producing HTTP 503, 200 and 200. The inspected setups had no decision or attempt timestamp change when that cycle moved on, and still had no pending signal or trade at 20:08. The worker limits analysis to three attempts per tick across accounts, gives Real first priority, and orders setups by last update. The bounded snapshot found 17 older Demo rows in the global pre-eligibility queue. This is evidence of a handoff delay. The 503 carries no account or symbol in the watcher log, so it cannot be attributed to any of the three candidates. Their eventual verdicts were outside the observed window.

## Verification

- Observed the exact native Telegram screen before and after read-only navigation, through the normal signed-in interface.
- Confirmed the unique owner server-side and queried the requested account's Demo records, relevant market runs and anonymous queue totals in bounded PostgreSQL read-only transactions. No session token, identifier, balance, position size or private row dump is included here.
- Verified that the deployed source matches the tested discovery code and the six tested scheduler declarations. The existing pure discovery, venue adapter and evaluation suites passed 66 tests. The existing scheduler fault-injection suite passed 21 tests.
- Traced the display and readback in `src/app/App.tsx`, and the open-position skip, retained-row score handling and decision inference in `api/copytrade.ts`.
- The timer targets five-minute slots and runs its jobs sequentially. The slot scheduled for 20:05 began at 20:06:08 while the preceding chain was still finishing around the boundary. The account's three candidates were inserted after that preceding chain had run its Futures analysis step. The scan clock alone cannot establish that the account already received an analysis turn.
- Account-level persisted Demo decisions also showed recent WAIT, NO_TRADE and SHORT results during the preceding seven days. This supports engine activity in the scoped account but does not establish that every result came from the automatic list.

## Source and production state

No application commit, production deployment, settings save, manual scan, provider review, test trade, or forced job was performed. Routine market activity continued. This audit distinguishes completed scans and persisted Demo decisions from strategy quality. It did not run a profitability backtest, test real execution, or evaluate other accounts or venues.

## Remaining issues

The display defects remain open. A future change can refresh the saved result with a read-only request while the panel is visible, retain unsaved settings, and distinguish discovery, pending analysis, an open-position hold and a recorded engine verdict. The display should label older discovery scores as historical. Diagnostics could record why a candidate was deferred and how long it waited before changing any scheduling or entry policy.
