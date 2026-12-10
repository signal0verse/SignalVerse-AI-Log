# Standard Futures Demo chronological exit release

December 10, 2026, Malaysia time. The release candidate evaluates contiguous closed native minutes in order on Binance, MEXC and Gate. First hit wins across minutes; the stop wins when both levels are reached within one minute. A valid Binance contract stop remains usable if mark data is unavailable. Old cursors catch up in verified bounded pages. Missing evidence cannot advance the cursor. Atomic settlement and a guarded watermark protect against duplicate credits and concurrent cursor overwrites.

The candidate also contains the previously audited settlement-error isolation and discovery measurement corrections. The decimal settlement migration is already installed and was verified read-only. No new production schema change is required.

236 focused tests passed on the exact source, including 18 reconciliation and chronological-exit cases. Strict API type-check, Node API bundles, exact source inventory proofs for Telegram and Standard Futures, and canonical archive size/embedded commit verification passed. Public read-only one-minute endpoint probes covered all three venues and both Binance bases.

Application source eb45dc59eed3c7ca95cd0f7ead5b5ef11d8a730c was fast-forwarded to main. Official exact-source CI is running on the approved isolated runner. The production service was active on 7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb at readback. No new runtime has been activated. A private consistent database backup completed and the independent cold restore matched counts across 149 relations, with the exact decimal function and grants verified. An active continuation waits for successful CI before immutable artifact verification, the exact-digest Guard and official release. Release status must be verified separately.

[Exact-source Production CI](https://github.com/signal0verse/signalverse-main/actions/runs/48443141798)
