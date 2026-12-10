# Futures scanner and Standard lifecycle audit

December 10, 2026, Malaysia time.

## Active release evidence

The active application marker was 7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb. Public health passed and the Futures discovery and Pro job gates were present. The aggregate fast-jobs service most recently returned exit-code with failed HTTP calls. The app journal had twelve native Demo settlement failures in a two-hour window, and none in the bounded sample after the already-installed decimal migration.

A 24-hour database snapshot contained 283 successful and two failed Binance scans. All four enabled profiles were Binance Demo. The latest scanned 514 contracts, evaluated 67 instruments and returned zero candidates. The primary rejects were score (46), turnover (19), and spread (2). Over that window 121 runs had a candidate and 97 evaluations passed the AUTO quality gate and had delivery records. Exact origin on 117 Demo engine decisions gave 57 WAIT and 60 NO_TRADE, with zero linked pending signals. The active scanner list was empty at read time. Forty-eight NO_TRADE decisions were repeated weekly ENA evaluations with ATR about 49.13% of price. The 1.25 ATR stop distance put the 2R short target below zero. That geometry was correctly rejected. Nine WAIT decisions carried the technical-pattern blocker.

The previous 14 days yielded seven native Standard Demo entries, of which two closed trades had exact scanner attribution. The historical lifecycle reports count observations and can attach the same trade to overlapping runs. Treating those rows as independent trades can overstate the sample.

## Lifecycle traced

1. Discovery fetches market-cap identity/rank and the venue-native contract universe. It checks liquidity and gathers closed-candle, trend/regime, spread, funding, open interest and volume evidence. V3 ranks each side. AUTO further requires established trend, hourly confirmation and sufficient participation before profile and capacity checks.
2. The watcher rotates eligible setups by age with bounded work and Real priority. The analysis endpoint verifies selected native closed inputs and calls the deterministic engine, technical confirmation, risk gates and AI Supervisor. A confirmed decision can create a pending signal.
3. The reconciler checks the native trigger, claims the pending row and revalidates the exact decision, candidate, direction, settings and freshness. Demo books the entry and reserves margin atomically. Real goes through connected account, capital/order checks, durable execution intent, native dispatch and protection.
4. Native Demo closes using observed price and atomic settlement. Real reconciles native protection, fills and final accounting. History and performance measurement are downstream.

## Corrections

- An atomic Demo settlement error is contained to its position. Uncertain exits receive neither a cursor advance nor a direct credit. Independent Demo, Real, pending and Spot stages can continue, and both sync surfaces report partial failure with HTTP 503 and an error count. The exact-decimal migration already installed in production is carried in a separate commit.
- A valid Binance contract-price stop can settle during a mark-data outage. Mark evidence still controls TP. With no contract stop and missing mark evidence, the cursor stays put for re-observation.
- Lifecycle measurement covers AUTO-qualified lower-ranked substitutes. Failed decision or trade reads leave the evaluation pending rather than marking incomplete evidence as a completed evaluation.

## Strategy evidence and limits

The previous historical comparison of discovery against Top 24h, momentum, random and manual lists reported no statistically clear outperformance. The current-policy sample of two exact-attribution closed Demo trades is too small to justify changing scores, fees, risk/reward, sizing, stop or target. Entry already rechecks gross R:R (default minimum 1.9 in the traced path) in addition to existing economics and safety checks.

The bounded native observation window can leave sufficiently old positions unresolved, and an aggregate window cannot establish the first barrier when both were touched in different minutes. A separate ordered replay should verify contiguous venue-native evidence, preserve conservative same-bar handling, and explicitly handle cursors older than available coverage. This candidate preserves accepted trading policy. Production had no open native Standard Demo rows beyond that horizon at read time.

No live job invocation, production write, order, setting change or deployment was performed.

[Binance native Futures market data](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data) · [Binance trigger semantics](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/trade) · [MEXC trigger basis](https://www.mexc.io/api-docs/futures/account-and-trading-endpoints/place-plan-order)

## Validation and delivery

Candidate branch: codex/futures-lifecycle-audit-20261210. Final reviewed local commit: 52904a4515e1765eac23bc91b631e25f7fb104d6. Node 22 passed 226 focused tests, including eight isolated regressions. Seven regressions failed as expected against the active source and one unchanged safety case passed. Strict copytrade API type-check and the analyze and copytrade Node bundles passed.

A broader candidate sweep was not green. Four failures involving older MEXC, Binance/Gate and Simulator assertions were also independently reproduced on the unchanged active source. Separate historical Simulator suites hit the closed source inventory on the candidate. The full release gate is unverified. Only this report is published. No application branch push or deployment was performed.
