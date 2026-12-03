# Native analysis local preview — 2026-12-03

## Scope

The owner requested local visual review before release. The preview runs on loopback and reads public Binance Spot market data and the public top-200 catalog. The product checkout remained clean at 18a71fb2c4702e7d2629efc5eeeb92194546bd6d. There was no product source push or deployment.

## Preview

- Added a compact right-to-left engine result card with the actual daily verdict, demand availability, four-vote confirmation, medium-term structure, RSI 14 and timeframe confluence.
- Kept Analyze and a local usage count visible while scrolling in the inline and fullscreen views. A manual preview run increments the local counter independently of account quotas.
- Opened the neutral scenario by default in both views. Weakness is red, conditional recovery is green, and neutral is yellow. Daily and weekly each render seven future candles anchored to the latest closed candle of the selected timeframe. Scenario percentages are historical frequencies and remain blank when the sample is insufficient.
- Searched the full public list by name, symbol or pair. The preview omits purchase history, analysis history and the prior-purchase form. Server records and account settings were untouched.

## Verification

- Local browser checks covered the narrow mobile layout, both scroll containers, open and hide controls, scenario colors, and all seven projected candle positions in the chart viewport. The native chart separated the closed-candle axis label from the public live trade label. The live quote matched the market header at the measured observation.
- Searched for and selected DASH from the 200-asset catalog. BTC and DASH both rendered actual native weekly candles. BTC daily showed 23 matching historical windows during verification. For the observed BTC weekly sample the preview showed insufficient history instead of a percentage. DASH weekly showed historical percentages.
- The preview does not establish all-asset market coverage, production behavior, or official CI acceptance. Product integration, official CI, deployment and any irreversible data action remain outside this local review.
