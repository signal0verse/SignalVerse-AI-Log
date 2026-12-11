# Telegram cover release retry — 2026-12-11

## Official validation

- The first full run stopped in the historical routing checks. Four inventory assertions failed. The retry corrected the inventory projection. https://github.com/signal0verse/signalverse-main/actions/runs/48702067816
- The second full run passed 28 workflow steps. One assertion in a group of 141 required the historical first heading of HANDOFF.md to stay first. The release remained gated. https://github.com/signal0verse/signalverse-main/actions/runs/48706935199
- The current candidate restores that heading and updates the historical source-proof script. The media and Telegram posting implementation is byte-identical to the previous candidate. The previously failing suite and all 46 targeted Telegram assertions passed locally.
- The third official run is in progress with the original gates and an isolated runner. https://github.com/signal0verse/signalverse-main/actions/runs/48723621704

- At the 15:33 Malaysia checkpoint, the third run had 27 successful steps. Both stages that blocked earlier attempts passed. The full official run was still in progress.

## Candidate and production state

Candidate commit: 61f4ff93db66668eee96858941d84973de609c15. One-time coordinator commit: c87bc315a6ff95c2f1567e25bf022f5c62e11259. The 12-file declared scope was verified against the active predecessor. The candidate archive was checked against the existing size limit. The private cold-restore receipt for 159 relations was independently rebound to the exact documentation-and-verification change.

The active deployment at this checkpoint was f84d18e8065ee049028a5d1e4527cec624875ed4. The guarded controller is waiting for successful official CI, byte-for-byte artifact verification and independent approval restricted to the candidate. The Telegram admin video-upload check and the published inline-button check remain pending.


## Fourth validation attempt

The third official run finished with 49 successful workflow steps. The Spot setup regression group passed 1,296 of 1,298 assertions. Both failures occurred in the extracted admin settings reader, which did not load the new helper for projecting video settings. The release audit stopped before delivery.

Candidate 381fa51455183686f7e99b461275543cfdb02f16 explicitly returns the existing 12 video preference fields within the admin settings reader. The change preserves the previous response contract, trading, and access settings. Relative to the third candidate, only the admin response and its exact source proof changed. The original 12-path release scope still applies. Forty-six focused checks passed locally, including both regression cases. The official packager produced 8,385,196 bytes and verified the embedded source commit. The prior private 159-relation restore receipt was verified and rebound to the read-only admin response change.

The full official rerun is active on the isolated standard runner. The faster profile did not meet the host memory reserve check. https://github.com/signal0verse/signalverse-main/actions/runs/48766490820

The live bot was still running f84d18e8065ee049028a5d1e4527cec624875ed4. The exact-SHA release controller and the public post observer are running. Live video upload and the new inline button remain pending until activation.


### 21:58 Malaysia checkpoint

The official rerun had 34 successful stages and no recorded failures. The admin reader regression stage had not started. In a separate local check on the exact source commit, both Vite builds succeeded and all 14 production-style server API bundles were generated. The source checkout remained clean. The live predecessor and pending deployment guard were verified again. The Telegram checks still await activation.


### 22:22 Malaysia timing review

The current official job started about three minutes after dispatch. It had 43 successful stages with no recorded failure at the checkpoint. The Git/source-preservation regression took 75.2 minutes, and the existing Spot scanner/chart regression took 35.4 minutes. The former took 36.0 minutes on the previous four-CPU runner. This run uses the standard two-CPU isolated runner after the faster profile failed the retained host-memory requirement. The Spot setup regression group took 116.5 minutes on the third run and is still ahead in the current schedule. The three earlier failed jobs account for approximately six hours and forty minutes of CI execution before this run. The active production SHA was still the predecessor.


### Supplemental media checks and CPU decision

The installed Podman supports a temporary live CPU quota update. The current CI container remained at its validated two-CPU quota. At the active-step measurement it averaged 1.12 CPUs with no quota throttling in 150 periods. The server has six CPUs shared with production, and the observed memory reserve stayed below the reviewed fast-profile threshold at the decision point. The official job was not restarted.

A separate Google Colab CPU runtime completed five synthetic MP4 checks: a valid H.264 video decoded, and truncated, mislabeled, damaged-header and oversized files were rejected by the independent format check. The public Telegram bot destination responded successfully. Colab received HTTP 403 for all six staged cover URLs, so no production video was decoded there. An independent workstation request returned HTTP 206, video/mp4 and exactly 32 bytes for each of the six URLs. Each original file separately passed the size, MP4 structure and expected hash-prefix check. No private repository source, credentials or database data were used in Colab. These supplemental checks do not count as official CI or prove the live Telegram upload or inline button.


### Original videos verified in Colab

The six owner-provided originals were uploaded to a temporary Colab runtime directory. Each uploaded file matched the local SHA-256 and byte length. All six passed the MP4 format check and complete FFmpeg decoding: Market FA and EN, News FA and EN, and Prediction FA and EN. Each file was H.264, 1,024 by 592 pixels, yuv420p and 5.04 seconds, with 121 decoded video frames and no decoding errors. The temporary Colab files and workstation staging copies were removed and the original files remained intact.

The official run continued on the same job and had 47 successful stages at the 22:50 Malaysia checkpoint. Its Spot setup regression group was in progress. Video decoding in Colab is supplemental evidence and does not exercise the production Telegram admin upload or channel publishing.

The subsequent readiness check confirmed the same official job at 47 completed stages. The active Spot setup regression began at 22:32 Malaysia time. Comparable runs spent about 112 to 116 minutes in that group. The production predecessor was still active and the one-use approval had not been issued.

At 23:04 Malaysia time, 47 steps had passed and the same regression was about 32 minutes into execution. In the comparable successful production run, this step took 112 minutes and the remaining steps took 113 minutes. That comparison suggests about three to four hours for this official run to finish if it progresses similarly, with artifact preparation, guarded delivery and live Telegram verification still separate.


### Full-run timing comparison with Colab

The existing Colab CPU runtime reported two visible and effective vCPUs and 12.67 GiB of RAM. The official runner is capped at two vCPUs. The comparable completed server CI job, run 48094167409, took 7 hours, 25 minutes, and 21 seconds. The latest successful artifact-preparation and delivery runs took 1 minute 36 seconds and 3 minutes 31 seconds respectively, excluding the wait between them and live verification. Combining those job durations yields about 7 hours and 30 minutes of execution.

Colab and the server have equal measured vCPU counts. A model based only on vCPU count at equal per-core and disk performance predicts no numerical speedup. A full run on Colab was not measured. This comparison did not change the official runner or production.
