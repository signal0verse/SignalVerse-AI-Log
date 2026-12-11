# Telegram cover release — 2026-12-12

The approved scope is the Telegram admin media uploader, bilingual Market, News, Prediction and Welcome covers, and the bot button under signed posts. Copy-trading changes are limited to the Telegram post button. This release has no trading-engine, account access, or risk-policy changes.

The product source is `381fa51455183686f7e99b461275543cfdb02f16`, with 12 declared changed paths relative to production predecessor `f84d18e8065ee049028a5d1e4527cec624875ed4`. The official CI passed all 97 stages at 02:52 Malaysia time. Forty-six focused checks had already passed. Independently, all six original MP4 files matched their source SHA-256 and decoded all 121 video frames in Google Colab. The official workflow remained the release gate.

The completed, isolated CI container was cleaned up after its local controller disconnected. The GitHub success, the runner log and the exact run provenance were verified before resuming. The official artifact workflow passed and its archive digest and exact source contents were independently verified. The one-use production release was dispatched only after those checks and verification of the predecessor restore receipt.

- Official CI https://github.com/signal0verse/signalverse-main/actions/runs/48766490820
- Official artifact https://github.com/signal0verse/signalverse-main/actions/runs/48852930207
- Production delivery https://github.com/signal0verse/signalverse-main/actions/runs/48853336532

## Production and live verification

The production workflow passed. The Mini App and admin service both resolved to the approved source SHA. At 03:04:39 Malaysia time, the temporary VPS release route was closed and the temporary GitHub controls were removed from `main` by `280fc6bc481eb59e3cdbcf810ee9735c84f17438`. The explicitly approved omission of the historical handoff archive applied only to the install bundle. The archive remains present in the pinned Git source.

The HTTPS smoke check verified all six video assets and both welcome image assets. In the authenticated Telegram Mini App, the English Market cover was switched to video, loaded from the live media store and played without a media error. The original image selection was restored and remained selected after reload. The glass button was displayed under both signature fields. Clicking it opened the correct official bot in Telegram.

The live browser control did not return a file-selection handle or expose a selectable native dialog. A fresh MP4 submission through the live browser was therefore not completed. An independent offline test invoked the exact deployed upload handler with all six original MP4 files, synthetic settings and temporary storage. All six returned HTTP 200 from the handler, saved byte-identical files and preserved the previous image records. The signed test did not use production credentials or publish a post. The read-only public channel observer was active at handoff. The latest visible channel post preceded activation, so the button on a newly published production post remained unobserved at that checkpoint.
