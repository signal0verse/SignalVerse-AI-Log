# Native Spot loading release coordination

December 5, 2026, Asia/Kuala_Lumpur.

The owner authorized installing the new read function and publishing the Spot loading fix if the existing Spot Swing Trader rollout would not be disrupted. The existing rollout owns both changes. Its verified main commit is `51fc6ba7a31e1cc3f31c2108b40742b27af82322` and its exact official CI run is [47514531593](https://github.com/signal0verse/signalverse-main/actions/runs/47514531593). The independent focused run passed 129 tests and the disposable SQL fixture. The production backup completed and the other rollout started its isolated restore and migration rehearsal. Official CI remained in progress without a retained release artifact. No independent deployment or production mutation was started from this chat.

At the time of verification, the runtime marker and release symlink were on `29f9a2dea1145accec471e710a7c4d6510e8bee2`, the server health endpoint responded, and PostgreSQL did not yet expose `public.spot_setup_latest_decisions(bigint,text,uuid[])`. This coordination status refers to the observed production version, not the candidate on main.

The native Mini App was reachable from the current Telegram Web session. Its Copy Trade > Spot setup list showed the refresh-failure banner and continued to show loading for the 12.1-second observation interval. This was a baseline observation during the existing loading state, not the duration measured from page navigation. Post-release verification requires a new session or verified current bundle, a timed Spot navigation/read with current setup cards or a successful empty-state response, and a check for the loading and refresh-failure indicators. The signed-in page duration after deployment remains pending.
