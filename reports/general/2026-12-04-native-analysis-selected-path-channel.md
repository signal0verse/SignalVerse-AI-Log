# Selected scenario path, Zig Zag and channel

The top three scenario cards now select the actual path drawn in the local
Native Analysis chart. Each selected path covers seven full candles after
the open candle. A historical representative is used when that category has
accepted historical support. Other categories use the existing engine
scenario geometry and display a conditional-path label.

The chart offers toggles for the price path, turning-point Zig Zag, linear
trend and shaded channel. The linear fit uses the seven future points. Parallel
channel edges are one residual standard deviation apart from the center by
default. Channel-width settings include 0.5, 1 and 2 standard deviations. The
open market candle connects visually to the future path and does not enter the
fit.

All seven historical matcher and path geometry tests passed. On the weekly
BTC/USDT preview, the weakness and recovery cards drew historical paths and
the neutral card drew the labeled conditional path. On the daily preview,
all three cards selected supported historical paths. Browser checks verified
seven candles per selection, visibility of the shaded channel and Zig Zag,
independent toggles and channel-width controls without horizontal overflow in
the compact viewport. No console errors were recorded during those checks.

Geometry source SHA-256:
`0e2a14e71a6400c745353bfac51fcc9b0989b60e7e743968e104ee563550353a`.
This change was made to the local preview. The product worktree remains at
`0f733e64f609a3b6caa7c2a5614e3ea61b1a652d` with no new commit, push or deployment
for this revision.
