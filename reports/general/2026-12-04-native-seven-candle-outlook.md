# Native Analysis seven-candle outlook

## Local candidate

Source: `0f733e64f609a3b6caa7c2a5614e3ea61b1a652d`. Two local commits build on the
separate open-candle and Telegram delivery candidate. The UI shows **Current
market trend** and **Next 7 candles outlook** in Persian and English. The
calculation method's name is omitted from the interface and help copy as requested.

The current trend uses the return over 20 closed native candles, with a ±5%
threshold. The outlook uses historical windows starting with the same trend.
It counts the first closed-candle touch of the engine's two existing scenario
boundaries, during the seven periods after the open candle. Each outcome window
is counted once. With fewer than 20 usable examples the outlook has no percentages.
The independent RSI/EMA frequencies remain available in the scenario details.
The chart selects the unique most frequent path by default. The candle shapes
are illustrative and users can select or hide them.

## Verification

All 19 focused source tests passed on the final local commit, preserving the
16 prior cases. The focused strict TypeScript check passed. The web production
build and Node 22-targeted analysis API bundle passed before the final copy edit.
The full parent chart wrapper on the earlier local commit was interrupted for
the copy edit before producing assertions. Its result remains unverified here.
The standard packager measured 8,304,637 bytes for the final commit with its
exact embedded source identity, within the 8 MiB limit.

The loopback chart used actual public BTC/USDT history. On the observed daily
view, the trend read bearish and the neutral outlook was 76.5% across 85 samples.
The weekly view read bearish, with conditional recovery leading at 59.3% across
27 samples. The live quote matched the open candle close at the observed
instants. Both periods showed seven projected candles, and manual selection,
hiding and returning to the combined path worked. The final wording was
verified in both views and in the expanded scenario details.

## Delivery

The outlook candidate has no source push, official CI, or production activation.
The open-candle and Telegram coin-selection release continues under its own
[official run](https://github.com/signal0verse/signalverse-main/actions/runs/47262002344),
with exact source `bb716856c5c1845bb7faca871105da04280d59d5`. Its release remains
subject to the full official CI and independently guarded activation.
