# Full Native Analysis preview before owner review

The owner requested a complete preview before deployment. The loopback
page uses the actual Native Analysis workspace, chart, compact controls,
engine result and scenario components from local source
`0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`. A preview-only volume overlay
adds the requested transparent profile, gradient colors, hit areas and
right-axis price range label. It uses closed public Binance Spot candles.

The server runs the local daily engine harness and native review against
public data. It presents sample unlimited usage. There is no private
account, production database, billing, order, Telegram post or AI review
in the preview. The public catalog returned 200 market rows. The local
filter of distinct symbols and compatible pair syntax showed 196
selectable rows.

## Verified in browser

- BTC/USDT daily and weekly charts showed the real engine result, seven
  projected candles, and the current market trend. The observed live
  quote and open candle close matched in both intervals.
- Searching in Persian for Ethereum found ETH. Selecting it loaded
  the ETH/USDT chart, live price, outlook and volume overlay.
- The selected BTC daily volume band displayed the range 67,000–68,000.
  On the 390-pixel chart, the weekly full-screen view showed the
  64,000–65,000 range. The volume toggle and close action worked.
  The sticky green Analyze action and usage remained visible in full
  screen. No horizontal page overflow was measured at 390 pixels.
- Returning to the daily chart restored BTC and the full workspace.
  The build and Node syntax checks for the local preview passed.

This is a local review, with no new application source commit, push or
deployment in this task. The separate [official CI](https://github.com/signal0verse/signalverse-main/actions/runs/47262002344)
for the live candle and Telegram settings release was still in progress
at its reviewed checkpoint. The preview does not substitute for official
CI or guarded activation.
