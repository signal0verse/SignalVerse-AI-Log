# Independent Spot and Futures market modules

Recorded at 2026-11-30 23:57 +0800.

## Implementation

- Split copy-trade workspaces, market analysis, exchange adapters, funding ledgers, evidence and reconciliation into independent Spot and Futures modules. The native workspace loads only the selected panel and still remembers the selected Futures account and method.
- Keep Standard Futures Demo and Real on the current native Futures policy, including candle validation, Supervisor approval, final admission and pending trigger rules. Demo fills remain simulated with the established funding and execution boundaries.
- Preserve Spot technical calculations and context. Its decision, ranking, indicators, candle validation and execution files now have independent ownership.
- Keep authentication, the public entry points, access and financial history contracts, and the compatibility scheduler order. The module split has no data deletion or schema change.

## Verification

- 165 checks passed against the exact source, including 11 isolation and routing tests. Transitive server bundles share only the listed account, logging, provider and input-validation infrastructure.
- Exact market and Standard Futures source witnesses passed for the 111-file successor. The web and admin production builds, Node 22 API bundles, offline startup/authorization and the Paper source package passed.
- A pre-release production snapshot completed and covers 149 relations. The Futures parity migrations are additive.
- Private restore verification was in progress at this checkpoint.

## Publication and runtime

- Source: b8aee732bfd720a3a62a77bfd03e7f8a10f66173 on main. [Exact production CI](https://github.com/signal0verse/signalverse-main/actions/runs/46455944875)
- Two superseded workflows were cancelled after identifying the later market split and outdated fixtures. [Futures parity](https://github.com/signal0verse/signalverse-main/actions/runs/46438563781) [Earlier split](https://github.com/signal0verse/signalverse-main/actions/runs/46451418772)
- Exact official CI status: queued.
- Last verified executable runtime: cf498906f59b158485c876dc29ab200ee76adc6b. The candidate remains pending release. No live account or order was used as a test.
