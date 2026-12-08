# Weekly scenario percentages in Native Analysis — 2026-12-08

The weekly chart candidate shows observed frequencies and per-outcome counts when the 13-week study finds 1 to 19 matching historical windows. The heading identifies the limited sample. The existing 20-window threshold still controls automatic leading-scenario selection. With zero eligible windows the cards show unavailable values. The separate 13-week evidence model and the daily study retain their original logic.

## Actual local checks

- The real-data BTC weekly preview showed continued weakness 42.1% (8 of 19), conditional recovery 31.6% (6 of 19), and neutral range 26.3% (5 of 19). The default view showed the separate flat-price path and had no automatic leading scenario.
- ETH also displayed descriptive counts from 19 windows. XRP qualified with 21 windows and displayed the existing leading-scenario treatment. Returning to BTC daily produced 20.9%, 22.1% and 57% with the existing 86 windows.
- The three BTC weekly cards fit without horizontal overflow at a 390-pixel viewport. Both web and admin builds passed. All 12 tests in the focused Native Outlook suite passed, including 0, 19 and 20 weekly windows and the daily small-sample behavior.
- The full local Native Scenario command passed 29 of 31 tests. The two failures came from the previous Telegram release identity check, which expects the exact older set of 17 changed paths. The two new chart source paths bring that historical comparison to 19. Existing assertions and CI workflows were preserved. Official admission and release remain pending.

Local candidate 940d4f1b7724effc717cde63f70dc896929e62ab on codex/weekly-scenario-frequencies-20261208. Production continues to serve 7c8e4db3fdcbffb6a921eacf27ac7eefc7f084cb. The local preview runs the current source components on public market data.
