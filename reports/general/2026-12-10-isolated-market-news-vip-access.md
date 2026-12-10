# Isolated native Market and News access

## Metadata

- Date: 2026-12-10, Asia/Kuala_Lumpur.
- Verified source candidate: 811f0459cce230bf4a1aa49c5471f9f37ee34a94.
- Production base observed before preparation: 7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb.

## Work and verification

- Reapplied the Market dashboard directly to the deployed source. Verified that the Market-only application patch touched only nine source paths and that the shared analysis help, route and styles contained only the intended Market additions at that stage.
- Added separate general-public or VIP-only settings in the primary Telegram admin dashboard for Market and News. Both default to public. The existing settings table persists them. Market and all three native News feeds check the authenticated user's active membership before returning content, including cached responses.
- Retained existing scheduled News delivery and admin preview through their authorized in-process feed reads. The final commit is scoped to Market, News, their administrative access, help and tests. No trading module, production workflow or external deployment setting was changed.
- Nineteen local data, access and translation tests passed. The three real API handler bundles passed an offline integration against a synthetic database. Browser checks confirmed each switch independently, denied ordinary access and allowed VIP access. The local preview was restored to public defaults.

## Release status

The independent candidate was verified on its own branch. The production release and artifact workflows require successful CI for an exact commit pushed to main. At the observed deployment base, main also contained unpublished work from other sections, whose preceding full CI failed. No release, main update or production settings write was made for this task.
