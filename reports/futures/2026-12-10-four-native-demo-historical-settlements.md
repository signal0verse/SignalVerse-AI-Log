# Historical settlement of four MEXC Standard Futures Demo trades

December 10, 2026, Malaysia time. The owner approved settling the four identified Demo positions using previously verified one-minute MEXC Futures candles. All four were re-identified by symbol, venue, opening timestamp and accepted exit levels. Preflight confirmed they were open, fully unfilled, standard native Demo rows for one account. [Previous deployment and candle evidence](https://github.com/signal0verse/SignalVerse-AI-Log/blob/b81bc2e535f0a6173861f7286199271d936af89f/reports/futures/2026-12-10-native-demo-stop-settlement-release.md).

An isolated PostgreSQL 17 fixture passed the exact recovery transaction. A new consistent production backup completed, and its archive checksum and table inventory were verified before the write. The production runtime was `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb` with the corrected settlement function from `d5aa7584`. One database transaction called that function for each of the four rows, in candle order. The closed timestamp is the end of the observed one-minute candle, as the exact touch second is unavailable. The exit uses the accepted Demo level and existing gross-PnL and estimated-fee formulas.

| Symbol | Recorded status | Trigger minute in Malaysia time | Modeled exit price |
| --- | --- | --- | ---: |
| ETH | SL_HIT | December 2, 19:42 | 1676.4016448403042 |
| BTC | SL_HIT | December 2, 19:45 | 59967.737501201744 |
| BNB | SL_HIT | December 3, 00:10 | 563.84011227274 |
| DOGE | TP1_HIT | December 3, 07:21 | 0.05757431749388405 |

Readback within the transaction verified exactly one new fill, zero remaining size and the exact individual margin-plus-PnL credit for each position. The shared account's balance moved by the exact sum of the four credits. All four duplicate calls returned false, and subsequent queries established that fills and the account balance matched the committed receipt. A separate read-only session repeated the readback after commit. The server holds the private transaction receipt.

The write was limited to the four Demo trade rows and their shared Demo account through the existing function. The operation did not enqueue a paid post-trade review. The two open symbol locks found in preflight belonged to different opening times and levels, so they were left outside the scope. No live exchange operation, strategy change or redeployment was involved.
