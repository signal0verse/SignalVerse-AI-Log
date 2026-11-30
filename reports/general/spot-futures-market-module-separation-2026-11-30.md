# Independent Spot and Futures market modules

Recorded at 2026-12-01 00:21 +0800.

## Implementation

- Split copy-trade workspaces, market analysis, exchange adapters, funding ledgers, evidence and reconciliation into independent Spot and Futures modules. The native workspace loads only the selected panel and still remembers the selected Futures account and method.
- Keep Standard Futures Demo and Real on the current native Futures policy, including candle validation, Supervisor approval, final admission and pending trigger rules. Demo fills remain simulated with the established funding and execution boundaries.
- Preserve Spot technical calculations and context. Its decision, ranking, indicators, candle validation and execution files now have independent ownership.
- Keep authentication, the public entry points, access and financial history contracts, and the compatibility scheduler order. The module split has no data deletion or schema change.

## Verification

- 165 focused checks passed on the split implementation, including 11 isolation and routing tests. Transitive server bundles share only the listed account, logging, provider and input-validation infrastructure.
- The final test fixture updates passed 193 runtime regression cases, 41 renewed market-isolation and funding cases, and 47 native scanner behavior checks. The official workflow separately runs the exact source, original assertions and compiler gates.
- Exact market and Standard Futures source witnesses passed for the 117-file successor. The web and admin production builds, Node 22 API bundles, offline startup/authorization and the Paper source package passed.
- A pre-release production snapshot completed and covers 149 relations. The Futures parity migrations are additive.
- Private rehearsal restored 149 relations, verified unchanged row digests across 15 relevant relations and preserved 211 original function definitions. Both migration files match the exact published Git source. Production was not used for the rehearsal.

## Publication and runtime

- Source: 768ccc6561b3bbeee800cf6d72f80695ffc6c455 on main. [Exact production CI](https://github.com/signal0verse/signalverse-main/actions/runs/46460780444)
- Earlier source revisions were superseded while the market split and inherited fixtures were finalized. [Futures parity](https://github.com/signal0verse/signalverse-main/actions/runs/46438563781) [Initial split](https://github.com/signal0verse/signalverse-main/actions/runs/46451418772)
- Last verified executable runtime: cf498906f59b158485c876dc29ab200ee76adc6b. The candidate remains pending release. No live account or order was used as a test.
