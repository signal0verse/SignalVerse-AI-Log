# Native app access settings — 2026-12-11

The primary administrator has one collapsed App access for users section. It contains independent switches for Analysis, Market, News, Copy Trade, Prediction, and Spot Swing Trader. Analysis history follows Analysis. Telegram home and bottom navigation open the section and let the native server decision determine whether the selected view is public or requires VIP. Market and News retain their existing API protection. Defaults preserve the existing page-access policy. Account authorization, trading restrictions, signals, portfolio state and analysis quotas are outside this change.

The bundle includes the previous correction for ordinary-user navigation. The exact source `f84d18e8065ee049028a5d1e4527cec624875ed4` changes ten paths relative to active predecessor `f0542d02d77427646f58041ddef5a25ba3f83749`. 33 focused offline tests and both Vite builds passed. The verified archive fits the unchanged receiver cap. [Official CI](https://github.com/signal0verse/signalverse-main/actions/runs/48606594664) is running in an isolated runner. No production changes have been applied at this checkpoint.


## Production verification

The active runtime is `f84d18e8065ee049028a5d1e4527cec624875ed4`. [Official CI](https://github.com/signal0verse/signalverse-main/actions/runs/48606594664), [immutable artifact](https://github.com/signal0verse/signalverse-main/actions/runs/48688035470) and [guarded release](https://github.com/signal0verse/signalverse-main/actions/runs/48692311875) succeeded. The server-only backup was restored and checked in an isolated PostgreSQL cluster. No SQL migration or access-setting write was required.

Both runtime health endpoints returned 200. The active admin assets contain all six controls and unauthenticated access to the admin settings was rejected. The observed anonymous access status was {'analysis': 200, 'market': 200, 'news': 200, 'copytrade': 403, 'prediction': 403, 'spot-scalp': 200}, where 200 allows entry and 403 requires VIP. No membership or trading rules were changed. One-time release controls closed: False.
