# Native Spot setup list in Telegram after deployment

December 8, 2026, approximately 13:52–13:54 Malaysia time.

The Spot Swing Trader rollout completed on December 6. The production marker, active symlink and served app bundle matched `51fc6ba7a31e1cc3f31c2108b40742b27af82322`. The service was active and the health endpoint responded successfully. The production catalog contained `public.spot_setup_latest_decisions(bigint,text,uuid[])`. Both the isolated restore proof and production migration readback were present. [Official deployment](https://github.com/signal0verse/signalverse-main/actions/runs/47556279727).

The signed-in official Mini App was opened in Telegram Web in a new browser tab. Its main bundle matched the active production bundle. The first exploratory navigation displayed loading and then populated Demo cards. Three measured navigations used the same market picker and measured wall-clock time from clicking the Spot entry through visible setup cards and a hidden spinner. The durations were **14.974, 10.403 and 2.886 seconds**, with a **10.403-second median**. Each showed seven setup cards and no refresh-failure banner at completion. The Real mode switch settled in **0.581 seconds** with a selected zero-count setup list and a visible empty state. Real mode did not exercise populated Real cards in this session.

These samples include browser interaction and observation overhead and come from one signed-in web session. They establish successful rendering with variable Demo latency. They do not identify the remaining source of latency. The app journal showed zero native Spot decision read errors and zero app-level PostgREST pool-timeout lines in the last ten minutes of the check. The prior report's 12.1-second observation began with an already-running spinner, so it is not a matched baseline for percentage comparisons.

No production writes, trade actions, application changes or release actions were performed in this verification. The report contains aggregate timing and counts without account identifiers, symbols, balances or credentials.
