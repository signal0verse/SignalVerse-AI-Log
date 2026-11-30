# Binance Futures Demo local parity preview — 2026-11-30

## Summary

Opened the Binance USD-M Demo interface and verified authenticated access to
its REST account, position and order inventories. Connected the local preview
to actual native closed Demo candles and the production Standard Futures
decision, indicators, risk and technical-pattern modules. Loaded the public
SignalVerse market-regime snapshot and DefiLlama stablecoin history for market
context. Source remained local.

## Observations and checks

- Five USDT perpetual pairs ran on the default four Standard intervals. Three
  stayed below the confluence threshold, one lacked technical confirmation, and
  one directional result needed a Standard Supervisor verdict.
- The preview reports both engine blockers and invalidations. An HTTP 503 from
  the exchange is distinguishable from an engine wait. The requested scanner
  status, refresh, queue and service-error work stays in the separate local
  candidate.
- The signed account read succeeded. No order, position mode, leverage, bot,
  database or production setting was mutated by the preview.
- 184 focused synthetic tests passed across the preview transport, common
  engine, technical confirmation, and Standard entry freshness.
- Application release and application source push: none.

## Remaining validation

The preview exercises the analysis stages against the Demo venue. Its account
scope and fixed pair list do not establish parity for the app scanner, funds
allocation, pending trigger, Supervisor provider, persisted freshness,
exchange protection, fills, or recovery. The preview placed no orders and
there is no position or fill evidence from this run.
