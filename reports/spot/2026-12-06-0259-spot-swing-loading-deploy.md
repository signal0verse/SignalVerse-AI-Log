# Spot Swing Trader loading release

- Status time: 2026-12-06T02:59+08:00
- Ending commit: 51fc6ba7a31e1cc3f31c2108b40742b27af82322
- Predecessor: 29f9a2dea1145accec471e710a7c4d6510e8bee2
- Official isolated Production CI: https://github.com/signal0verse/signalverse-main/actions/runs/47514531593
- All 94 stages of official CI passed.

## Changes

- Use one owner- and mode-scoped PostgreSQL RPC for the newest native Spot decision for each requested setup, using the existing index.
- Load validated market ranks independently of the 24-hour ticker. Serve a bounded stale catalog during refresh and use the same market pair and interval for the public chart fallback.
- Request the saved setup chart independently of its cycle history, with identity validation.
- Integrate with the verified default branch and preserve the current historical source checks and all exact-source CI gates.

## Isolated validation

- The integrated historical source contract passed.
- The isolated PostgreSQL test passed for demo and real ownership, cross-mode isolation, invalid inputs, and RPC grants.
- The isolated Node check passed all 129 focused tests. The Web/Admin build and server API build passed. The canonical archive was 8,346,148 bytes.
- All 451 direct legacy regressions passed with the official absolute preload path. The first standalone attempt used a relative path and passed 450 cases.
- A fresh backup and private restore validated 149 relations, unchanged row fingerprints for 15 relations, and 213 unchanged function definitions.

## Release and performance

- Baseline public market data waited a median of 1281.0 ms for the prior catalog-and-ticker combination across four attempts. The direct public five-minute BTC/USDT feed took a median of 767.0 ms. Both measure request completion.
- Active production commit: 51fc6ba7a31e1cc3f31c2108b40742b27af82322
- Rollback commit verified: 29f9a2dea1145accec471e710a7c4d6510e8bee2
- Exact release artifact workflow: https://github.com/signal0verse/signalverse-main/actions/runs/47555961130
- Exact production deployment workflow: https://github.com/signal0verse/signalverse-main/actions/runs/47556279727
- Production health, one-use guard receipt, runtime assets, and additive migration grants were verified.
- Live public market catalog: 4/4 validated responses. Median 876.1 ms.
- Live public API chart fallback: 4/4 validated responses. Median 1175.9 ms.
- Live direct public BTC/USDT candle feed: 4/4 validated responses. Median 693.5 ms.
- Live demo PostgreSQL lookup: 7.71 ms median, 20 setups, 18 matched decision rows, and 5 runs.
- Live real PostgreSQL lookup: 5.68 ms median, 1 setup, 0 matched decision rows, and 5 runs.
- The live equivalence check found 45 matching recorded demo decisions and no count discrepancy for eligible Telegram-mode owners. The single eligible live real setup had no recorded decision available. The isolated SQL fixtures cover populated real and demo responses.
- The measured timings cover PostgreSQL lookup and public HTTP data. Telegram Web did not mount the Mini App from either authorized launch control, so client-side load timing was unavailable.

No credentials, account identifiers, order identifiers, or database rows are included.
