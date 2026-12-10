# Native Market sentiment preview

## Metadata

- Date: 2026-12-10, Asia/Kuala_Lumpur.
- SignalVerse source: b4a1441ed130b8e43d1c070c44399dffd4a0c594
- Scope: local preview for the native Telegram Market tab.

## Changes

- The authenticated CoinMarketCap Fear & Greed index is rendered with its provider timestamp. The supplied local key was verified in the server process. Its value is absent from the browser response and client bundle.
- CoinMarketCap's documented cryptocurrency listings response did not expose the numeric sentiment score shown on its website. The coin list instead labels the positive community-vote percentage from CoinGecko as a separate source. It supports positive, neutral, negative and unknown filters, symbol or name search, rank or vote sorting, and a path to Analysis.
- The implementation limits lookup to the ten highest market-cap ranks, joins by provider coin ID, coalesces concurrent reads and preserves missing data. The Market action is read only. The change has no trading-engine input.

## Verification

- The local preview used the actual coins handler and both providers. The index loaded and four of ten ranked coins had votes during the observed snapshot.
- Desktop and 390 px browser checks verified the Persian layout, coin icons, filters, vote ordering, search and selection. The preview displays selection feedback and the native component uses the existing Analysis navigation callback.
- Four offline tests passed. They covered caching, independent provider failure, temporary fallback, exact identity, zero, missing data and HTTP 429. The focused TypeScript check, Vite web and admin builds, and a local HTTP read-only check passed.
- The source branch was published and verified. No merge or production deployment was performed.
