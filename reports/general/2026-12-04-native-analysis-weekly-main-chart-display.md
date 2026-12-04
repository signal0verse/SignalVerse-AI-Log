# SignalVerse weekly paths in the main chart

Date 2026-12-04, Asia/Kuala_Lumpur. Local preview at source `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`.

## Changes

The current BTC forecast is flat under the frozen evidence rule. Its 13-point forecast now has a heavier dashed stroke and visible dots in the future interval, separated in time from the historical closed-price line. A chart toolbar labels the active view and can restore a hidden forecast.

The validated UNI historical example now opens in the main chart viewport. Its correct pair and 2025-11-03 origin are labeled in the viewport. The turquoise model path, dashed flat reference, and amber actual closes are drawn on the same price and time scales. The toolbar returns to the current asset. The local replay link can open this example directly.

## Verification

- 27 focused tests passed. The underlying evidence threshold, coefficients, held-out samples and benchmark values remain identical to the earlier frozen run.
- Browser inspection confirmed 13 visible forecast steps on the current BTC view, a UNI historical plot inside the main chart with all three labeled lines, direct replay navigation, returning to the current chart, and restoring a hidden path. No console errors appeared in those checks.
- The local adapter preserves an exact source insertion check across Windows line endings. Source and working tree in the application repository remained clean. The display revision is local. No CI or deployment was started for it.
