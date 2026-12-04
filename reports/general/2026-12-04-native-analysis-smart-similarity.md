# SignalVerse smart similarity method

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview at source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

The similarity selector defaults to Smart. In engine-following mode it uses the existing combined study's valid, unique leading scenario. The six original similarity methods use the same closed market data and engine boundaries. Smart mode chooses the method with the largest share of independent historical matches supporting that scenario, with at least three independent matches total and at least two supporting the target. A tie in share favors greater sample support and then the existing method order. The UI displays the engine's historical scenario frequency separately from the method's matched-sample share.

When the engine has no unique supported leader, automatic scenario following leaves the analog path empty. Selecting a scenario explicitly allows Smart to find a method for that choice. The six manual method values remain available. This selection heuristic does not change the weekly conditioned forecast or establish a lower forecast error.

## Verification

- 30 focused tests passed, including distinct engine leaders, missing and tied odds, rejection of unsupported matches, method ranking, and complete seven- and 13-period paths.
- In the local browser, Bitcoin held no automatic analog path while engine odds were unavailable. In ATOM weekly, the engine led with Conditional Recovery at 55%. Smart picked Pearson, with 3 of 6 independent matches supporting that outcome, and showed 13 steps. Switching to Spearman manually, restoring Smart, choosing another scenario and returning to the engine leader were verified. The daily view also defaults to Smart. Browser console inspection found no errors.
- The application repository remained clean. The change is in the local preview and no application source push, CI invocation or deployment was performed for it.
