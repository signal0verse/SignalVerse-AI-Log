# Standard Futures shared Demo and Real policy — 2026-11-30

The Standard engine and closed-candle scoring were already shared. Real had
the newer entry pipeline: native freshness and scanner admission on October 5
(a4ba3246) and safe refresh of unfilled signals on October 12 (18dabf37).
The Demo deviations came after the engine, in confirmation and execution.

## Changes in the local worktree

- Both Standard modes now use the same strategy, technical confirmation,
  Supervisor confirmation and scoped native freshness gate. Disclosure of
  macro invalidations and recorded pending failures remains separate from
  strategy state. The scanner keeps its saved polling, per-symbol reasons,
  queue ordering and source-specific 503.
- Analysis produces a pending signal. Demo now observes the same public
  production Futures venue basis and performs the common risk/reward check.
  New Demo positions take the full exit at TP1. Binance
  Spot, or Binance Demo API price is not substituted for the selected
  Futures venue. Binance Demo market observation stays a comparison.
- A new additive PostgreSQL migration commits virtual funds, trade receipt
  and cycle together. New Standard paper settlement is atomic. Existing
  recorded positions use their accepted observation and exit policy.

## Verification and release state

273 focused Node checks passed. The exact migration passed in a disposable
PostgreSQL 17 cluster with synthetic data, including owner isolation,
Supervisor veto, current-price risk, duplicate open, duplicate settlement,
and virtual balance/cycle checks. API bundle and Vite web build passed.
The historical Spot release inventory still rejects this larger source tree,
and the full official release procedure has not passed.

No application source push, production migration, deployment, test orders or
account changes were performed. Real account allocation, exchange brackets,
actual matching, funding, slippage, and exchange-native protection require
live evidence. Standard paper uses virtual balance, modelled fees and an
isolated liquidation estimate.
