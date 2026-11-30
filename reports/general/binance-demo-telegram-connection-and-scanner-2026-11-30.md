# Binance Demo Telegram connection and scanner — 2026-11-30

## Implemented locally

- Added authenticated Telegram forms for Copy Trade Spot and Futures and Spot Swing
  Trader. Spot forms share an owner-scoped Spot Demo connection. The Futures
  connection has a separate market scope.
- Added signed account verification and encrypted credential persistence. The
  receipt exposes status and date. Verification only uses the selected fixed
  Demo account origin. No credentials are logged or copied from live accounts.
- The Futures scanner has a separate, public Binance Demo observation. It runs
  via its existing refresh and scheduled opportunities. The stored view remains
  separate from internal Demo auto-list and trade history.
- Scanner status includes macro invalidations, AI veto or unavailable approval,
  missing pending confirmation, and typed analysis data failure. The earlier
  version's listing refresh and queue fairness are retained.

## Verification and actual venue behavior

Both public demo REST origins answered. The exact Futures verifier passed a
read-only signed account request. The first bounded exchange scan returned no
deep results because Binance Demo's OI-history endpoint replied with HTTP 200
and plain "ok". After correction, all four deep-checked contracts supplied
valid native candles and verified current OI, with historical OI explicitly
unavailable. Existing live-market scoring and admission did not change.

281 targeted tests passed. The affected server bundles, focused TypeScript
checks, and Web/admin builds completed. The separate historical Spot release
inventory check rejected the new tree. PostgreSQL rehearsal and full official
release checks are outstanding.

## Release and remaining scope

No source push, migration, credential save to production, order, account
conversion, or deployment happened. The three order pipelines still need
separate Demo order identities with confirmed fill, protection, and
reconciliation. The local observation candidate is not the full execution
cutover. Preserve old internal history and the exact historical release gate.
