# Isolated Market and News release path — 2026-12-10

## Scope

Deliver the native Telegram Market dashboard and both admin access switches for Market and News without bundling the other changes currently in the default branch. This follow-up assessed the delivery path for the already published private candidate. It did not change product source or production.

## Observed state

- The active native service, active release directory, and deployed-SHA record all agree on `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb`.
- The remote Market and News candidate is `811f0459cce230bf4a1aa49c5471f9f37ee34a94`, on `codex/market-only-active-base-20261210`. It is a direct child of that active SHA.
- The default branch resolves to `eb45dc59eed3c7ca95cd0f7ead5b5ef11d8a730c`. Its latest official CI [failed](https://github.com/signal0verse/signalverse-main/actions/runs/48443141798). Comparing its complete tree against the active SHA detects 23 changed paths, including unrelated Futures, analysis, and SQL migration changes.
- Existing Artifact and Release workflows both require the requested SHA in main's ancestry and successful main-push CI for that exact SHA. A manually dispatched build on the isolated branch cannot satisfy either gate. The production release also requires the official retained artifacts, independent server approval and authenticated delivery.

## Verification on this follow-up

- Compared complete tree paths, object IDs and modes against the deployed base. The candidate changed exactly the 16 reviewed files and passed the direct-parent, exact allowlist, and regular-file checks. Current main was rejected by the same check. There is no candidate change to pipelines, migrations or trading implementation.
- Ran the existing artifact packager locally without GitHub or production authorization. It produced a valid archive of 8,377,985 bytes, under the existing 8 MiB limit, and read the exact candidate SHA back from the archive. This was a local packaging check. The official preserved artifact and its independent digest verification are pending.
- Prior focused checks are recorded in the [original candidate report](https://github.com/signal0verse/SignalVerse-AI-Log/blob/master/reports/general/2026-12-10-isolated-market-news-vip-access.md). Full official CI for the isolated source has not been accepted by the release workflow.

## Scoped route to production

A one-release lane can preserve existing main delivery and the shared production checks. Review and add an explicit lane for this exact approved source SHA and currently active base. Verify the source's exact parent and Git tree scope at both preparation and delivery. Run the official suite for that exact source on an isolated runner. Prepare an immutable artifact using trusted workflow code on main, then use the existing independent SHA/digest approval and OIDC flow. Reject on active-base drift or a discrepancy in source, test evidence, path scope, or digest. Production should serve the isolated branch tree and follow the usual post-release checks for public and VIP access. Main's existing path continues under its original rules.

The scoped lane would require a separately authorized change to the shared GitHub release workflows. This follow-up did not implement or activate it. No source push, database action, production settings change, workflow dispatch, or deployment was performed.
