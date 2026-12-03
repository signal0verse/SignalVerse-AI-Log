# Native Analysis inline chart height correction

## Product change

The preceding Native release delivered three current daily scenarios,
seven illustrative candle steps, Latin-digit historical percentages and an
independent public Binance Spot quote in the shared Analysis app. The first
production inspection verified both exact BTC prices and timestamps, and found
a 2 px inline price-only plot for a user without a current analysis report.
The fullscreen plot rendered at 426 px. [Prior release and findings](https://github.com/signal0verse/SignalVerse-AI-Log/blob/8ceb40b388c3209d7ceac97770731f33965ea13b/reports/general/2026-12-03-native-analysis-scenarios-release.md)

The follow-up is exact source `18a71fb2c4702e7d2629efc5eeeb92194546bd6d`.
Its only product change gives the direct fallback canvas a definite 520 px
container. The price-only fallback had inherited a percentage height in an
automatically sized parent. The live quote, existing scenario calculations,
all product endpoints and the saved-report chart code were preserved.

## Verification before release

The actual local web build rendered a 494 px candle pane at 1280 x 720 and
495 px at 375 x 667, with no horizontal overflow and a fresh quote in both.
Fullscreen still rendered a 426 px pane. The full local chart suite passed
19 tests and included the original scenario and quote coverage and two added
regressions. Local checks were performed without an authenticated account.

All 94 official steps passed on the exact main push over five hours. The
original 75 groups, 87 fragments, 84 CI selftests, all original application and
database gates, eight scenario/CI regressions, four compiler comparisons and
final full audit were verified from authoritative logs. The CI connection from
the local machine reset while the server job was running. The server completed
the entire job. Diagnostics were saved and only its owned container and runner
registration were removed after the verified conclusion. The actual local
transport status was preserved. [Official CI](https://github.com/signal0verse/signalverse-main/actions/runs/46996413988)

The official prepare-only workflow retained 8,287,612 bytes. Independent
readback verified all 2,863 exported files and 69 directories, Git modes,
exact SHA, provenance and the archive digest. The single existing documented
source-only handoff archive remains in Git under its original export rule.
[Retained release artifact](https://github.com/signal0verse/signalverse-main/actions/runs/47037277300/artifacts/15685884434)

The previous rollback snapshot was under six hours old and was reverified
against the actual unmodified 149-relation schema, immutable proof digest,
22 control fingerprints and readiness checks. The earlier successful
isolated restore is preserved as originally recorded. No second snapshot
or restore was needed for this CSS-only correction.

## Activation and server checks

The corrected release activated on 03 December 2026 at 12:50:36 Malaysia
time. All 11 official release steps succeeded. The exact retained archive
consumed its independent Guard once and the read-only replay check returned
`AUTHORIZATION_CONSUMED`. The owned CI, artifact and release containers and
GitHub registrations were confirmed absent. The deployed tree matched the
2,863 exported Git files and modes and the sanitized admin copy matched its
allowed source and compiled assets. [Official deployment](https://github.com/signal0verse/signalverse-main/actions/runs/47037824310)

The app, admin and public API were healthy in two stable observations
68.6 seconds apart. The schema, the 22 control fingerprints and the 17 job
gates matched the pre-release state. The Profit Protection worker stayed
disabled and inactive. Forex and CrossVerse were outside the release.
The shared entry returns `no-cache` and points to versioned immutable
assets. The corrected version is served to existing Native users on reopen
with their usual access permissions.

## Production chart and live market price

The real deployed BTC price-only chart rendered a 494 px
candle pane at 1217 x 1135 desktop and a
495 px pane at 375 x 667 mobile.
The mobile document stayed within the viewport. Mobile fullscreen
rendered a 399 px candle pane. The inline collapse is corrected.

The displayed header and chart values matched in both samples. Independent
Binance Spot aggregate trades matched both exact prices and exchange trade
timestamps. Observed age at display was 658 ms and 1715 ms.
The visible prices used Latin digits. The prior native market sweep
remains the coverage evidence per asset. Access to weekly candles followed
the existing entitlement gate in the guest session.

## Authenticated readback

The public guest had no saved report. The authenticated Telegram web app
presented its Mini App terms on launch. The final account-specific display
of projected candles and saved history still awaits an opened authenticated
session. The corresponding scenarios and history behavior passed the
official and local tests. No analysis request, credit or trading action
was used for the post-release browser checks.

