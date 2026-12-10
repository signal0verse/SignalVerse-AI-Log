# Native Market public navigation fix — 2026-12-11

The active native Market and News authorization endpoints returned HTTP 200 to unauthenticated requests for both sections. Two native Telegram entry points independently applied the older VIP navigation rule before the saved settings could take effect. The home card redirected regular users to their account and the bottom Market button displayed a VIP lock and made the same redirect.

The native shortcuts now open Market for regular users, and the Market and News tabs continue to enforce their own server settings. The News tab can be selected even if Market requires VIP. Copy Trade retains its previous gate, and shared partner navigation is outside the change.

The regression tests invoke the actual home and bottom navigation callbacks as a regular user and check independent authorization for a signed-in regular user in both switch directions. All 32 focused access, market, news translation and outlook tests passed. Vite application and admin builds passed. The historical scope proof accepted the exact change and rejected a modified input.

[Fix source](https://github.com/signal0verse/signalverse-main/commit/ff4409fa224c8f0f618af57086cc528011b5daad) is a direct child of the active release `f0542d02d77427646f58041ddef5a25ba3f83749` on a separate branch. Main, production settings and runtime were not changed. The previous one-time delivery lane was closed after its exact approved release. Official production CI and deployment for this fix are pending.
