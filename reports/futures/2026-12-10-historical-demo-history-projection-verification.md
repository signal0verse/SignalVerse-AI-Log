# Production history projection for the four historical Demo settlements

December 10, 2026, Malaysia time. The requester clarified that the affected Telegram account belongs to a different user. This verification used a bounded read-only production query and the source of the active release `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb`.

The query mirrored the owner, mode, Fast Trader exclusion, opening-date order and limit of the Standard Futures Demo data read. The exact active source's list predicates, history limit, exit label, accounting functions and currency formatter were evaluated on the minimized projection. The result contained zero open positions. All four recovered positions were among the first twenty history items, with three stop-loss labels and one first-target label. All four after-modeled-fee PnL values matched the recorded amounts. Funding is outside this Demo model.

This independently verified the data and display logic. It did not exercise the affected user's authenticated Telegram UI. No owner identifiers, account details or amounts are included in this report. [Settlement receipt](https://github.com/signal0verse/SignalVerse-AI-Log/blob/8266d126fd72fa0cb2b4a79a90480cc3b8bff82f/reports/futures/2026-12-10-four-native-demo-historical-settlements.md).
