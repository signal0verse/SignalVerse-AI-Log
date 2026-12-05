# SignalVerse Native Analysis · standalone chart and picker verification

Date: 2026-12-05 (Asia/Kuala_Lumpur). Exact candidate `29f9a2dea1145accec471e710a7c4d6510e8bee2`.

[Official attempt 47426265958](https://github.com/signal0verse/signalverse-main/actions/runs/47426265958) passed source preservation and the admin gate. At the original Spot setup gate it ran 1,295 cases, with 1,291 passes and four failures. The raw errors were a browser-only query read during standalone chart rendering and a revised Escape callback that needed additional state. Two preserved parent tests also reported failures in their child suites. GitHub recorded 48 successes and a failed final audit. The exact isolated runner and container were verified removed normally. Production activation did not occur.

The repaired source restores the original Escape handler, displays the weekly replay from its existing control, creates chart-toolbar context only on use, and mounts forecasting graphics only on the live chart. Local diagnostics uncovered and corrected two additional standalone Reset dependencies before publication. Those partial diagnostics were retained, including one long optional Windows integration diagnostic stopped before a result.

The latest exact candidate completed all 135 original Native child cases, all 140 original Telegram and chart child cases, all 18 actual chart completeness cases, the unchanged picker callback and 26 Native scenario cases. The original reset callback ran in the full 135 case suite and passed. Vite built the web app and the local exact plan selected the same 75 gates. The standard packager made a disposable 8,339,026-byte archive with the exact candidate SHA under the unchanged 8 MiB cap.

These are local checks. The new exact Linux CI must pass every original gate before a retained artifact, independent release approval, or production rollout.

