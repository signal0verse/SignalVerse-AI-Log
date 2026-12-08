# 2026-12-08 Telegram analysis post scenario parity

## Published ZEC report

The public report from 16:00:46 MYT (08:00:46 UTC) returned the native daily and
weekly Binance Spot chart evidence. Its daily engine verdict was WAIT, matching
the supplied Mini App view. The Mini App quote in that view was from 14:55:09
UTC and is a separate observation. The published snapshot omitted scenario
frequencies, and its chart link rendered only the saved chart evidence.

## Local change

New automatic and manual posts use the existing scenario study at the
immutable report cutoff. Available daily and weekly frequencies are retained
in the report, rendered in the image and caption, and shown on the public
chart link. Older report links can rebuild the frequencies with the saved
evidence and public closed history through the original cutoff. Missing data
stays unavailable. Weekly samples below 20 are explicitly labeled and do not
select a leading scenario. The saved chart continues to display its original
candles and decision. The Telegram image and caption already published remain
the original snapshot.

## Evidence

| ZEC horizon | Samples | Weakness | Conditional recovery | Neutral range |
| --- | ---: | ---: | ---: | ---: |
| 7 daily candles | 114 | 71% | 4.4% | 24.6% |
| 13 weekly candles | 18 (small sample) | 38.9% | 61.1% | 0% |

Both tabs were verified in the local browser using the actual published ZEC
report and read-only public Binance Spot history. All three daily values
matched the Mini App screenshot. The new image was rendered and visually
checked locally. The local publishing and outlook suites passed 46 of 46
cases, including report cutoff, no newer candle leakage, public-field
projection, caption and PNG consistency, and existing one-send protections.
The application and admin production builds passed locally. The broader
scenario suite passed 29 of 31, with two failures at the historical
release file boundary. The original tests and workflow gates remain intact.

## Publication state

Local source commit `ef389e9e2cf4813df02cbbcd1a8c7c76fc159f0b` follows
the local weekly-frequency preview. The last independently verified live
release was `7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb`. This candidate was not
pushed or deployed. No message was sent or edited, no Telegram setting was
changed, and no trading or account runtime was exercised. Full official CI and
live post delivery have not been verified for this candidate.
