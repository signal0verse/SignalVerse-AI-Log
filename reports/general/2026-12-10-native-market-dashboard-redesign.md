# Native Market dashboard redesign

## Metadata

- Date: 2026-12-10, Asia/Kuala_Lumpur.
- Exact native application candidate: 9bc274bd65ea3e52410e7648d17c26f85e1b0584.
- Scope: redesign the complete native Telegram Market tab.

## Changes and verification

- Overview adds real total value, 24h volume, value excluding Bitcoin, dominance, a Fear & Greed dial and largest 24h movers. Coins supports search, directional filters, sorting and progressive display. Watchlist preserves existing saved assets and uses the existing Analysis navigation. Market regime and experimental observations are accessible via disclosure controls. Motion respects reduced-motion preferences.
- Verified the authenticated CoinMarketCap index, global metrics and 50 price rows. The owner supplied a CoinGecko Demo key. It produced votes for ten ranked assets in the loopback preview. The production handler only calls the CoinGecko Pro origin when a commercial key is configured. The preview-only Demo key is absent from the release source and frontend.
- The browser checked Persian at desktop and 360 px widths, quote sorting, pagination, missing data, view navigation, watchlist search and selection. Six offline data-provider tests, the exact new and predecessor source scopes and both Vite builds passed. The raw TypeScript baseline comparison recorded 64 predecessor diagnostics and 62 candidate diagnostics, with zero introduced.
- The feature branch was published and verified. Production was left on its existing release. The current main predecessor failed the official offline Futures confirmation gate. Its unapproved runtime changes were not promoted with this Market candidate. No production secret or release setting was changed.

[Predecessor official CI](https://github.com/signal0verse/signalverse-main/actions/runs/48443141798/job/148799812642)
