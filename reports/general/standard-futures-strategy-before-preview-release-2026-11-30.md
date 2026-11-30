# Standard Futures strategy pre-release review

## Metadata

- Date: 2026-11-30, Asia/Kuala_Lumpur.
- Scope: native Standard Futures Demo and Real, including the automatic scanner.
- Active executable verified from the runtime: cf498906f59b158485c876dc29ab200ee76adc6b.
- Review only. Local scanner-status candidate remains unshipped.

## Findings

- Discovery and entry are distinct. The scanner ranks candidates using four-hour regime, one-hour confirmation, volume and participation, open interest, funding and spread. The default minimum score and side edge are 40 and 20. The automatic list further requires an established four-hour trend in the proposed direction, one-hour confirmation and valid present market evidence within the saved rank cap.
- Engine version 5.0.1-canonical-futures-20260925 is the strategy authority. It scores native closed candles using price and EMA 9/21/50, MACD, RSI, Stochastic RSI and Bollinger %B. A selected timeframe needs a signed vote sum of at least +4 or at most -4. The stronger absolute score wins, with the longer timeframe winning ties. Default periods are 15m/1h/4h/1d, with 1w optional. SMC levels are recorded as context with zero base vote weight. Funding and OI help discovery and review rather than adding to those five votes.
- After raw scoring, an opposing market regime, EMA200 extension, a sufficiently negative 30-day stablecoin supply trend for Long, or account risk can block the setup. A directional setup also needs same-side price-pattern confirmation without opposing evidence on the winning frame. No confirmation or unavailable pattern evidence returns WAIT. The pattern layer never invents direction or changes accepted levels.
- The entry reference is the chosen candle close. The default stop is 1.25 ATR and target geometry is 2R/3.5R/5R. The minimum acceptable reward-to-risk for entry is 1.9. Current native Real takes the full position at TP1. Demo supports allocation across the targets; its simulated trigger pricing uses the Binance Spot mirror despite native Futures candles for analysis.
- Demo and Real share deterministic analysis. For Real, the reviewer must CONFIRM, then the signal must meet pending trigger and fresh native decision checks before submission. For the automatic list the candidate must still match direction and venue, have current PASS evidence, and be active and in scope. The actual candle and decision clock check expires a new-entry decision at ten minutes or at the next scored candle close. Balance, live reward-to-risk, durable deduplication and protection checks also apply. In Demo the reviewer is advisory and triggers/fills remain simulated.
- Seven shared discovery/strategy/admission modules are unchanged in the local preview. The analysis API diff only updates floating help. The candidate does adjust queue order, removes the redundant upstream market read, and adds readback fields.
- The local status API reads engine blockers but does not project the stored invalidations column. Macro rejection reasons are recorded only as invalidations in cases observed during this review, so a card can say NO_TRADE while omitting the reason. In Real the raw direction alone also cannot express a reviewer veto or failed pending creation. The card should present these states separately before release.

## Verification

- Active release and effective standard Demo/Real and Engine-First flags verified with read-only commands. Existing owner-scoped Demo evidence was inspected without retaining private details in this report.
- 178 offline checks passed across shared-engine parity, pattern confirmation, and fresh-entry boundaries. No live provider call, order, scan, or production state change was made.

## Publication state

No application source or production deployment was performed in this review. This report records strategy behavior and an unresolved local presentation gap. It does not establish performance or validate a live fill.
