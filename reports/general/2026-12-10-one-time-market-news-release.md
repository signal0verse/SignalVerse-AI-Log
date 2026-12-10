# One-time native Market and News release — 2026-12-10

## Approval and scope

The owner approved a one-time release of native Market and News and its two admin VIP switches, conditional on passing official CI. The application program is the exact reviewed Market and News tree at `811f0459cce230bf4a1aa49c5471f9f37ee34a94`. It starts from the deployed native release `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb`. The test-only successor `42c7aede7f72c12f5f080744e5fcead3d61a32f4` preserves the application bytes and adds the closed historical scope proof in three test files. The total predecessor-to-candidate diff is 19 paths. It has no migration or other modules' product changes.

## Release controls

The shared release-control changes are separately committed on main at `c6fbd361d077ff317fae5346f9ef90951ebf25c6`. They are limited to five release-control paths and do not include the Market application or alter the pending application changes in main. The manual one-time workflow on main checks out the isolated candidate, reproduces all 89 original post-checkout CI steps, and adds the Market, News and VIP tests. Preparation and delivery validate the exact source path set and successful trusted workflow identity. The original release workflow retains the official immutable artifact checks, independent exact-digest approval, and OIDC delivery. The reviewed coordinator adds a pinned live predecessor check under the existing global deployment lock. It has not been installed on production at this checkpoint.

## Verified evidence and current status

- The 19 focused Market/News/access checks and 33 existing artifact tests passed locally.
- The first two official runs [48465358339](https://github.com/signal0verse/signalverse-main/actions/runs/48465358339) and [48466637861](https://github.com/signal0verse/signalverse-main/actions/runs/48466637861) stopped on predecessor scope assertions. The test-only successor admits the exact Market patch in the historical source readers without changing the current product or removing those assertions.
- The current successor passes the explicit 19-path scope check and its local source archive is 8,378,440 bytes, below the unchanged receiver limit. Official CI and the immutable retained artifact need separate confirmation.
- The live native release remained `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb`. This checkpoint includes no live release, database migration, exchange operation, or change to any user's membership/settings.
