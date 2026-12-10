# Telegram Mini App verification of a closed Standard Futures Demo position

December 10, 2026, Malaysia time. Opened SignalVerse through Telegram Web using the requester-designated signed-in test account and inspected Standard Futures in Demo mode. The open-position section did not render, consistent with the active UI rendering it only when at least one open trade exists. The intended stopped position was the first row in history and its details panel opened successfully.

The row and details both showed the stop-loss exit label and a negative USD result. The recorded close price matched the stop level. Recalculation from the displayed gross PnL and modeled fee matched the rounded history and detail results. The Demo fee model excludes funding. This was a readback of an existing closure, with no new test position, order, database modification, code change, or deployment. Account identity, amounts, and session information are omitted.
