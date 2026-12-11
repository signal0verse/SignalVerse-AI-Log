# Telegram cover release retry — 2026-12-11

## Status and scope

The first official run had 9 successful workflow steps. In the historical routing step, 80 of 84 assertions passed. Four failed because the new cover files were missing from the file inventory exported to older validation layers. The final audit blocked the release. The previous executable stayed active.

The correction updates only the release verification script. The approved video upload and Telegram button implementation is byte-identical. The prior candidate is retained for comparison.

## Release evidence

- First official run: https://github.com/signal0verse/signalverse-main/actions/runs/48702067816
- Exact-source retry: https://github.com/signal0verse/signalverse-main/actions/runs/48706935199
- Candidate commit: a390c2e01cf0e51c5ab57f6d108f4d3165f5d9a8
- Release-control commit: 98c8ba620baa17166ef4ee2b9b9e5388054a950c
- The private backup and cold-restore receipt covering 159 relations were independently rebound to the verification-only candidate. No schema changes were made.

The retry uses the reviewed isolated runner profile and retains the original official gates. The historical routing and source-preservation stage that failed in the first run passed on the retry. Eight workflow stages had succeeded at this checkpoint. The official suite was still running. The release controller requires successful official CI, independently verified artifact bytes and one-use guarded approval. Production video-upload and signed-message button checks follow activation.
