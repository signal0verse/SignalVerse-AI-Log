# Spot Swing Trader loading diagnosis

- Ending commit: cf498906f59b158485c876dc29ab200ee76adc6b
- Verified active runtime: 385a9569d8cb8acf1530a4b7399dba0326c7cea8
- Fetched main at diagnosis: 89fb89d61ad6c54a901431859bd9148ec99216f6

The deployed source was inspected by exact runtime commit. The Telegram Mini App
rendered its shell but reported an outdated setup list and unavailable market and
chart data in Demo. Independent cold requests returned the HTML, app module and
stylesheet successfully in under 0.3 seconds per response. These timings cover
transfer only. They do not measure Telegram navigation or rendering.

The sampled access logs recorded 21 successful and seven HTTP 500 Demo setup list
requests. The profile route also returned two HTTP 503 responses. The application
and database gateway repeatedly logged PGRST003 connection acquisition timeouts.
The configured pool has 10 connections with a 10-second acquisition threshold.
The list route reads the setup and cycle rows, then issues parallel independent
latest-decision reads per active or open setup. A successful list response was
about 1.32 MB as observed in the access log.

A bounded read-only execution plan reproduced a slow production query. It spent
1.24 seconds getting a single setup's latest decision, walked the global
created-date index, and filtered out 65,766 rows. A test with a single batched
lateral query matching the existing composite setup index read 20 setup lookups
in 11.5 ms. These numbers are database execution for the sampled queries. They
are not a benchmark for the total page or every account.

Separately, the market preview requires both a public ranking catalog and
public exchange ticker data before populating its list. One observed catalog
request returned HTTP 502 and the backend reported an unavailable upstream
provider. A later catalog request succeeded. Separate public ticker and
candlestick probes were healthy at the time of sampling. With an empty
catalog and setup list, the preview has no symbols to select or chart.
The overview also refreshes setup data and chart data on independent timers.

Only diagnostic browser reads, public requests, logs and bounded SQL reads
were used. No source change, production setting change, order or deployment
was part of this diagnosis.
