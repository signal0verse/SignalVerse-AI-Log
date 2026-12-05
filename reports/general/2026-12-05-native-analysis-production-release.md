# Native Analysis production release — 2026-12-05

## Release

SignalVerse published and activated source `29f9a2dea1145accec471e710a7c4d6510e8bee2` on December 5 at 10:47:08 UTC (18:47 MYT). The shared production entry points serve the same versioned build to all eligible users. The review branch and main moved by one normal atomic fast-forward with an intact rollback reference.

The release includes the compact shared search and analysis controls, the unified quote and engine card, distinct live and closed prices, the seven-candle daily and 13-week weekly scenario views, chart path controls and the hover/touch price-volume display. The weekly research comparison continues to show its measured error. Its holdout error was 22.57% across the full horizon and 42.34% at week 13, versus 22.39% and 41.89% for the flat baseline. The model uses the flat fallback when its evidence condition is unmet.

## Acceptance

- [Official exact main/push CI](https://github.com/signal0verse/signalverse-main/actions/runs/47469188619) passed on attempt 1. All 94 ordered steps passed, including 84 CI scope self-tests, the original 1,295-test group, 557 retained checks, all four original compiler comparisons with zero introduced diagnostics, SQL, builds, artifact production and the final audit. Original assertions and admission gates were preserved.
- [Official artifact workflow](https://github.com/signal0verse/signalverse-main/actions/runs/47503611909) passed all 10 actual steps. The original 8,339,026-byte archive was independently checked against the 8 MiB cap, retained SHA-256 and all 2,881 exported Git files and modes. The single explicit historical archive exclusion is unchanged.
- A fresh consistent read-only backup and isolated cold restore verified 149 relations and seven paired row-digest checks. The local backup transport timed out while the original host operation continued to completion. An independent read confirmed its completed proof and cleanup from that same operation.
- [Official guarded release](https://github.com/signal0verse/signalverse-main/actions/runs/47510685614) passed all 11 actual steps. The exact source and artifact Guard was consumed once and the replay check refused reuse. Independent verification matched the deployed source tree, admin build and public assets. Two read-only observations 109.7 seconds apart found stable process identity and successful app, admin and public API health. CI, artifact and release runner registrations and containers were confirmed absent. The CI controller's local SSH exit 255 remains in the original record. Independent host evidence verified normal server-side completion and cleanup.
- Historical failed workflow attempts and local diagnostics were preserved. Production schema and records were checked read-only. CrossVerse and Forex systems, worker state and trading controls were outside this release.

## Live verification

The public production app rendered the daily chart for BTC and DASH. Visible quotes matched their independently sampled Binance Spot trades at the displayed UTC times. DASH and ETH were selected through the real search. The chart opened in fullscreen at a 390-pixel viewport without horizontal overflow. The app's public HTML and versioned assets were verified on the deployed source.

The authenticated weekly chart and the actual Telegram admin multi-symbol form still require an interactive signed-in check. The existing Weekly access rule applied to the public browser session. Official tests covered the admin multi-selection and scheduling code. This verification sent zero Telegram posts and saved zero scheduling changes.
