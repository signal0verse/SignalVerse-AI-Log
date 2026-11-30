# Independent Spot and Futures market modules

Recorded at 2026-12-01 02:02 +0800.

## Implementation

- Split copy-trade workspaces, market analysis, exchange adapters, funding ledgers, evidence and reconciliation into independent Spot and Futures modules. The native workspace loads only the selected panel and still remembers the selected Futures account and method.
- Keep Standard Futures Demo and Real on the current native Futures policy, including candle validation, Supervisor approval, final admission and pending trigger rules. Demo fills remain simulated with the established funding and execution boundaries.
- The compiler follow-up restored the previous optional free review default for manual Spot Demo. An already-open Binance Futures position can be recorded once when venue price precision is temporarily unavailable, remains visible for reconciliation and reports missing protection evidence.
- Preserve Spot technical calculations and context. Its decision, ranking, indicators, candle validation and execution files now have independent ownership.
- Keep authentication, the public entry points, access and financial history contracts, and the compatibility scheduler order. The module split has no data deletion or schema change.

## Verification

- 165 focused checks passed on the split implementation, including 11 isolation and routing tests. Transitive server bundles share only the listed account, logging, provider and input-validation infrastructure.
- The final test fixture updates passed 193 runtime regression cases, 41 renewed market-isolation and funding cases, and 48 native scanner behavior and preservation checks. The official workflow separately runs the exact source, original assertions and compiler gates.
- The compiler follow-up passed a fresh 183-case runtime and market separation suite. The moved market modules reported zero TypeScript diagnostics in the API compiler configuration. The previously verified frontend bytes are unchanged by this follow-up.
- Both hosts retained the pending-order chart and levels through their actual chart callbacks. The exact updated fixture passed all 11 checks, including the historical chart regression.
- Exact market and Standard Futures source witnesses passed for the 117-file successor. The web and admin production builds, Node 22 API bundles, offline startup/authorization and the Paper source package passed.
- A pre-release production snapshot completed and covers 149 relations. The Futures parity migrations are additive.
- Private rehearsal restored 149 relations, verified unchanged row digests across 15 relevant relations and preserved 211 original function definitions. Both migration files match the exact published Git source. Production was not used for the rehearsal.

## Publication and runtime

- Source: 458ae61f68d8d1645bd33e9a740097956c98e6b7 on main. [Exact production CI](https://github.com/signal0verse/signalverse-main/actions/runs/46470637028)
- Earlier source revisions were superseded while the market split and inherited fixtures were finalized. [Futures parity](https://github.com/signal0verse/signalverse-main/actions/runs/46438563781) [Initial split](https://github.com/signal0verse/signalverse-main/actions/runs/46451418772)
- Exact official CI status: in_progress.
- Guarded delivery state at this checkpoint: WAITING_FOR_EXACT_CI.
- Last verified executable runtime: cf498906f59b158485c876dc29ab200ee76adc6b. The candidate remains pending release. No live account or order was used as a test.

## 2026-12-01 release decision

- GitHub completed the sole Production CI attempt for 458ae61f68d8d1645bd33e9a740097956c98e6b7 with a failure. That source remains on main. The mandatory source-preservation and CI checks ran 84 cases, with 79 passes and five failures. [Official job](https://github.com/signal0verse/signalverse-main/actions/runs/46470637028/job/142031796173)
- One failing check is a chart legend TypeScript diagnostic for payload and verticalAlign. Other failures concern quote cleanup, chart and Telegram callback fixtures, and the expected count of source-preservation witnesses. The mandatory release prerequisite failed.
- The guarded release stopped at CI. The release workflow was never invoked for this SHA, and production SQL, account and order state were untouched by this request.
- At 2026-12-01 02:31 UTC+0800, the original native and admin health endpoints answered HTTP 200 on executable cf498906f59b158485c876dc29ab200ee76adc6b. The candidate evidence for market module isolation and Standard Futures policy parity remains pre-release evidence. Expected behavior on the deployed candidate could not be verified.

## 2026-12-01 official CI repair

- Repaired the Recharts legend typing, updated the original quote fixture to read the actual imported symbol catalog, and verified the native chart callback byte for byte against its historical baseline. The complete current chart suite still verifies both independent market panels.
- Removed duplicate metadata reads from two release-scope verifiers. The original before-and-after whole-source witnesses remain in place. The native test still measures six to two full witnesses, and the direct Telegram test still measures four to two.
- All five failed checks from the previous official run passed on the repaired source. The focused product and isolation suite passed 183 checks, including 17 independent market and Standard Futures Demo checks. The app and admin interface built, and offline Node 22 API builds included both independent market modules and the shared Futures decision source.
- Source on main was verified at 80f37d0854af60be71fadb06de46474bf70debbc. [Production CI](https://github.com/signal0verse/signalverse-main/actions/runs/46487720766)

- The initial source-preservation suite passed all five repaired checks in the official rerun. The subsequent mandatory Spot scanner and chart-navigation suite failed three checks. Two negative fixtures still edited their former source files, where the target expressions had moved. The third compared older terminal fixtures without applying the reviewed separation scope.
- The next candidate mutates the actual Futures panel deletion callback and the Spot server failed-read condition. The test confirms each mutation changes its current source and that the reviewed manifest refuses it. The historical terminal assertions still compare the complete original declarations after verifying the exact current market split.
- The follow-up changes tests, the reviewed source inventory and documentation. Product, SQL and release control files are identical to the previous candidate. The offline product suite passed 183 tests and both web builds succeeded on the additional follow-up.
- An additional 336 offline Futures admission, owned compatibility and native funding checks passed. Both original frontend and API TypeScript comparisons completed with zero introduced diagnostics. The tracked deployment candidate was verified on main at 5830077b31d9815a8daecfee85b95c3ea60f7ae8. [Official exact-source CI](https://github.com/signal0verse/signalverse-main/actions/runs/46503758462)
- A local exact-tree packager check reported INVALID_ARCHIVE_SIZE. The current Git archive measured 8,521,352 bytes with the default compression and 8,494,337 bytes with the compact compression. The installed limit is 8,388,608 bytes. The tracked historical handoff archive and current packaging limits were preserved pending owner direction.

- The exact official run was canceled after reaching the configured three-hour job limit. GitHub recorded 48 successful steps and canceled the Spot setup display and complete detail preservation step. Its final mandatory audit failed on the incomplete run. Both original failing suites, the native and owned Futures admission, native funding, and disposable Spot final admission had passed within this run. [Exact official job](https://github.com/signal0verse/signalverse-main/actions/runs/46503758462/job/142148411509)
- The candidate has zero official preparation or release runs. Production readback at 2026-12-01 07:15 UTC+0800 confirmed executable cf498906f59b158485c876dc29ab200ee76adc6b with HTTP 200 and matching native and admin runtime links. CI runners were isolated server jobs. Local architecture tests exercised both modes with synthetic inputs. Runtime acceptance of the candidate and any authenticated trading exercise remain outstanding.
- The bounded change to the artifact's historical documentation contents and a six-hour CI exception for the release are pending the owner's decision.
