# Thirteen-week Native Analysis preview

The owner requested a roughly three-month horizon on the weekly chart.
Weekly now projects thirteen native weekly candles after the active market
candle, covering 91 days. Daily uses the original seven native daily candles.
The weekly historical paths and both historical frequency studies use the
full thirteen-week outcome window. The illustrative engine fallback also
spans thirteen weeks and retains its endpoint and price bounds from the
original scenario. The zigzag, trend line and channel fit the selected
extended path.

Eleven local tests passed. They cover unchanged daily results, a weekly
boundary first reached after the old horizon, sample-minimum handling, thirteen
week-spaced points for historical and conditional paths, and line geometry.
The browser verified all three BTC scenario cards at thirteen weeks and the
daily chart at seven days, with no recorded console errors. The observed
weekly range starts at 2026-12-07 00:00 UTC and runs through the close on
2027-03-07 UTC. Weakness and conditional recovery used historical paths.
Neutral used the labeled engine fallback. The extended frequency sample
had 19 qualifying windows against the existing minimum of 20, so the weekly
cards displayed dashes. Daily still used 85 windows in the same check.

Preview horizon adapter SHA-256:
`da825260dcc8b121ea3bdfbfbc93cc6ead7da8503a29af9582dfe7f046643986`.
The application checkout remains clean. The changes are served in the local
preview only, with no application source commit, push or deployment.
