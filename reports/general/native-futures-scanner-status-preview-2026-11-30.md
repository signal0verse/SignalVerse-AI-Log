# Local preview of Futures scanner status and refresh

## Metadata

- Date: 2026-11-30, Asia/Kuala_Lumpur.
- Scope: native Futures Standard Auto Scanner, Demo and Real.
- Local candidate branch: codex/futures-scanner-status-20261130.
- Source baseline: cf498906f59b158485c876dc29ab200ee76adc6b.

## What changed

The open scanner rereads the saved scan and analysis status about every 30 seconds and on visibility return. It leaves unsaved profile inputs intact and keeps the previous result with a stale-read warning when the refresh fails. These background requests are GETs.

The per-symbol card separates the scan score from the engine decision and displays a recorded position hold, pending signal, stopped or finished loop, queued state, or an identified analysis failure. Scores are taken from the displayed scan, and the setup list badge only indicates source. A new display-only attempt field records scope and outcome. A verdict is linked by its exact decision ID under the same owner, mode, symbol, and current setup.

The worker now preserves oldest-first row order within each mode instead of grouping entire account lists ahead of other accounts. The original total and Real attempt limits remain. Native inputs are fetched and verified once by the existing analysis endpoint. A typed market-input 503 is distinguished from a generic analysis outage or timeout and is not retried in the same tick. The original historical 503 cannot be attributed from the previously retained log.

## Checks and remaining work

- The actual panel ran locally with synthetic transport. Confirmed automatic refresh without clicking Scan, an unsaved margin surviving the refresh, separate Demo and Real rows, and preservation and recovery of the last result on a simulated GET failure.
- 118 targeted offline tests passed. They include live-source scheduler fault injection, typed 503 and cross-account ordering in both modes, owner/mode/venue-scoped GET state, market discovery, and the existing market input verification.
- The native web bundle built locally. The broader frontend type check reported existing project diagnostics outside the changed scanner sections.
- The inherited Spot Swing exact-inventory check rejected this working tree's new paths. It was left intact. An exact reviewed successor and the normal release validation remain required before production delivery.
- The new nullable readback field is prepared locally. It has not been applied to an operational database. No application code was pushed to the production branch, no release was made, and no scan, profile command or order was issued against a live system.
