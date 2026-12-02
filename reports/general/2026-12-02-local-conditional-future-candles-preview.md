# Local conditional future-candle display preview

Date: 2026-12-02. Scope: an owner-requested local visual example, not a product
deployment or a new trading/forecasting policy.

The existing Native Analysis page was inspected read-only in the owner's
Telegram Mini App. No Analyze/Publish/account/trading action was invoked. Its
BTC/USDT daily report showed WAIT, 2/4 daily confirmations, RSI14 28.45,
deteriorating medium-term structure and no qualifying demand zone. Actual visible
levels were support 57,300.38, resistance/order block 60,458–61,622.38 and supply
66,132.01–67,568. The saved input digest was
`c5e7a9f345c5a8889b39d26118ee2a441f8ac92ed49f0f01ae7827067b97cfd8`.

The local example draws solid real historical candles followed by seven hollow,
dashed, explicitly hypothetical candles. Three presentation-only choices show a
support test, conditional recovery and range. Prices are connected to the actual
observed report levels; candle bodies are illustrative interpolation and wicks
use a bounded fraction of the recent observed range. These future OHLC values
are not supplied by the existing engine and are not validated forecasts,
probabilities, promised dates, fills or orders. The report's WAIT decision stays
fixed when the displayed scenario changes. Recovery remains conditional on new
closed-candle evidence and a fresh engine confirmation.

The historical backdrop was fetched once from Binance's public Spot daily
klines mirror: 75 contiguous closed bars ending 2026-12-01, with no forming bar,
credentials or private provider. Thirty-two bars are embedded; 25 rendered at
the inspected desktop width. This public subset is not claimed to reproduce the
complete 999-bar engine input. The displayed quote 59,854.72 is an explicitly
recorded app observation at 13:11:27 UTC, not an independently live local ticker.
The preview runtime makes no network requests.

Checks: actual OHLC ordering/positivity and seven-candle count for all three
paths; literal fragment/JavaScript syntax; runtime free of network calls; actual
browser clicks through all three scenario buttons, unchanged WAIT, seven future
candles placed strictly after historical candles, and no horizontal overflow at
the inspected desktop width. The rendered chart and scenario transitions were
visually inspected. No mobile browser, backtest, calibration, official CI or
release acceptance is claimed.

Only private local preview/data/helper/report files were created. Application
source remains unchanged and clean; no source commit, push, deployment, database,
worker, PP flag, scanner, strategy, risk, Forex, exchange, order or position change
was performed. Previous completed release/retirement work was not replayed.
The local view is left available for owner review. A validated future-price model
would require separate prospective validation; this task delivers its visual
scenario prototype only.
