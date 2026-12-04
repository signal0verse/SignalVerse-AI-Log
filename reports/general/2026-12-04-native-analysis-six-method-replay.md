# Six similarity methods and time-ordered historical replay

The local Native Analysis preview now offers Pearson, Spearman with tied
ranks, absolute difference, cosine similarity, mean squared error, and
Kendall tau-b. The distance scores normalize distance by the combined move
magnitude. These implementations take their method choices from the
[indicator reference](https://www.tradingview.com/script/pLzwXOug-The-Next-Pivot-Kioseff-Trading/)
and use standard
[Spearman](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.spearmanr.html)
and [Kendall tau-b](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kendalltau.html)
definitions.

Displayed paths now use a real closed-candle continuation. The comparison
uses the selected shape or return sequence from the same broad market trend.
Historical windows finish before the current comparison window and selected
windows do not overlap. The actual SignalVerse levels classify each replay
by its first qualifying close. A category with no qualifying historical
path displays its evidence status. Day and week horizons remain seven days
and thirteen weeks. The chosen historical date and match score are shown
alongside the existing zigzag, linear trend and channel.

## Observed BTC/USDT replay

The replay for the matching component selects its highest-scoring historical
continuation using data available at each origin. Its future result is then
scored against the closed market path. The comparison is mean absolute
percentage price error against a flat forecast at the last close, on exactly
the matched origins for each method. This measures matching, without applying
today's engine boundaries to historical origins. Weekly coverage varies by
method and the matched-origin baselines differ accordingly.

| Method | Daily tests | Daily error | Daily flat | Weekly tests | Weekly error | Weekly flat |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pearson | 24 / 24 | 7.34% | 3.96% | 17 / 24 | 39.27% | 21.28% |
| Spearman | 24 / 24 | 6.58% | 3.96% | 15 / 24 | 38.12% | 19.54% |
| Absolute difference | 24 / 24 | 6.12% | 3.96% | 15 / 24 | 32.23% | 19.20% |
| Cosine | 24 / 24 | 6.05% | 3.96% | 20 / 24 | 41.92% | 20.44% |
| Mean squared error | 24 / 24 | 7.04% | 3.96% | 16 / 24 | 37.20% | 21.00% |
| Kendall | 24 / 24 | 6.33% | 3.96% | 9 / 24 | 30.21% | 17.58% |

The flat forecast had lower error on each paired check. Fourteen local tests
passed, including metric identities and ties, exact historical continuation
values, horizon preservation, and held-out price isolation. The browser
verified all six options, the 13-week chart, an unsupported category with zero
rendered steps, the seven-day chart, and the replay results in both intervals.
No browser console errors were recorded.

Algorithm SHA-256:
`173e52d8fe57c19d38a3b1f829d0b4dce89623e37bf50bbc4d1a4573b7f8e7a6`.
Local preview work only. The application checkout remained clean and there
was no new application commit, push or deployment.
