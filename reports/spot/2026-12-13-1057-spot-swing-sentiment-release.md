# Spot Swing Trader top-200 market sentiment

- Date: 2026-12-13T10:57+08:00
- Ending commit: 5b78d757bf11a6d818748cb189c06065191f9e64
- Integration predecessor: 670d60e5b030414a46d607ceb0e3cee79b43d59d

## Native scanner

- Spot Swing Trader reads CoinMarketCap Fear & Greed and CoinGecko 24-hour global USD market cap change once per cached provider window. Calls overlap native discovery.
- In the top-200 setting, fresh agreeing observations adjust only the priority of already-qualified new candidates. Risk-on adds two points to established bullish trends. Risk-off deducts three points from range, transition and bearish trends.
- Mixed, stale or missing market context preserves the technical order. The run records provider observations, market bias and applied adjustments. Native-only metal evidence keeps its raw priority.
- Existing entry, liquidity, credit, funds, order and settlement policies retain their authority. Prior Spot list and chart loading improvements remain in the release lineage.

## Checks

- All 23 direct scanner, provider and market-module-isolation tests passed in an isolated server unit. The full-source preservation check and canonical package size passed separately.
- The initial official run flagged the shared market data module in the Spot bundle. The retry preserves the isolation checks and adds an assertion that this module imports no market-engine, account or exchange code. The retry changes test and release configuration only.
- A separate isolated rerun of the complete affected CI gate passed all 287 tests at the ending commit.
- The isolated suite spot-sentiment-synthetic-v1 passed 38 independent check groups on a synthetic 200-asset universe in Colab, alongside official run 49004722740.
- Colab cell SHA-256: 27397a41b5c55fe7db6fb947446a1d5b7d56ecdfa0332df655e9bdc5cb42e1de. The notebook used synthetic inputs and an independent calculation.
- Synthetic test notebook: https://colab.research.google.com/drive/1LFQeocGg97RHQAS7AjiCXUNQUPrDXbYh
- Official isolated CI: https://github.com/signal0verse/signalverse-main/actions/runs/49017475955
- Official CI status: success. Successful steps 94.
- Both provider keys matched the existing production configuration. Both authenticated provider preflights returned HTTP 200 and fresh structured data.

## Production

- Active production commit: 5b78d757bf11a6d818748cb189c06065191f9e64
- Verified rollback commit: 670d60e5b030414a46d607ceb0e3cee79b43d59d
- Publication workflow: https://github.com/signal0verse/signalverse-main/actions/runs/49057577826
- Retained artifact preparation: https://github.com/signal0verse/signalverse-main/actions/runs/49057271329
- Independent artifact verification matched 2914 Git blobs and the complete canonical archive digest `9b100ed51dd1475d66a748b05f0e252b3529b630160886e47040f4b8ff45af9f`.
- Native, Observer and Admin services were verified. The prior indexed setup RPC remains active. The public market returned 500 ranked assets and the chart fallback returned 1000 valid BTC/USDT candles.
- The scanner records market context in the existing run payload.
- Scheduled production evidence included 3 latest Demo runs with market context across 3 enabled profiles. Both sources were recorded in 3 of those runs.
- The observed Demo runs recorded 0 neutral, 0 risk-on, 3 risk-off and 0 unavailable market readings, with 0 applied priority adjustments across 3 eligible candidates.
- CoinGecko temporarily returned HTTP 429 to the existing public rank-list request after activation. The next scheduled read recovered, and Demo scans recorded both authenticated sentiment sources.
- Real scanner verification used isolated program tests. Production had zero enabled top-200 Real profiles during observation.
