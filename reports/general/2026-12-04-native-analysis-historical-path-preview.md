# Native Analysis historical path preview

## Reference settings

TradingView's active indicator Inputs were inspected without saving changes.
The reviewed settings were 20 bars for correlation, 50 bars for forecast,
Pearson similarity on prices, a 5,000-bar search limit, and an enabled price
path, projected Zig Zag, and regression channel with sigma 1. The
[author's explanation](https://www.tradingview.com/script/pLzwXOug-The-Next-Pivot-Kioseff-Trading/)
describes projecting the continuation of the closest historical sequence.

## SignalVerse preview

The local preview reuses the full Native chart and its public closed-candle
history. Independent code ranks same-trend historical lookbacks by Pearson
or cosine similarity, using relative price shape or candle returns. The
default is 20 candles and a 2,000-candle search limit, capped by available
history. Candidates and their outcomes do not overlap each other or the
current pattern. The existing current-regime calculation and scenario
frequencies remain separate from the new path sample counts.

For each supported outcome, the preview renders a representative observed
path over seven full candles after the active candle. The first projected
close at a SignalVerse lower or upper boundary sets the category. A band that
reaches neither boundary is grouped as neutral. Candidates are normalized at
the last report close and shown with a live visual connector. The UI shows
actual support and match scores, and does not generate a path for missing
support. Settings and the chart layer are local. No copied indicator code,
app-source commit, push, or deployment was made.

## Verification

Four local cases passed, covering daily and weekly alignment, no future
leakage, first boundary classification, validation, and configurable
matching. In the full browser preview, BTC/USDT daily produced three paths
from 18 non-overlapping examples (5 weakness, 1 recovery, 12 neutral) across
1,976 candles. Weekly produced two paths from four examples (1 weakness,
3 recovery) across 485 candles. Choosing 180 weekly candles showed an
insufficient-support state. The chart handled focus selection, hiding,
and changing the lookback, search limit and similarity method. The layout
fit the narrow viewport and recorded no browser errors in the final daily
and weekly check. The live quote and open candle continued to match the
observed price when reading both timeframes.

Algorithm source SHA-256:
`789f9912c2051b933a2f8a1b7736b8cd5c04e7a81004db7cc43b4f4c981f4ad4`.
