# SignalVerse Native Analysis · first official CI failure

Date: 2026-12-04. Source `dad8f51009c6f38c5bcbda1ac46157b085659230`. No new source was released to production.

[Official main/push attempt 1](https://github.com/signal0verse/signalverse-main/actions/runs/47304970759/attempts/1) passed all 84 CI selftests, including the previous chart quote and viewport regression. The unchanged independent admin suite then reported 209 tests, 205 passes, 1 failure and the 3 pre-existing skips. A GET in the isolated authenticated-admin HTTP denial test failed while awaiting its loopback response. The configured client request deadline was 5 seconds. The GitHub log contains no failed authorization assertion, but does not establish why the loopback response was lost. GitHub recorded the admin gate and final required-gate audit as failures. The remaining checks, build and artifact were not eligible for acceptance.

The same author's prior successful official baseline had 209 admin tests, 206 passes and the same 3 skips. An attempted local Node 22 run on Windows could not exercise the same Linux filesystem protections. Its 58 failures include Unix private-directory mode and symlink failures. That diagnostic is not a Linux result and is preserved separately.

The CI controller's local SSH session disconnected and retained exit 255. The approved read-only checks verified that the one owned job continued on the isolated runner. After official completion, the exact owned container's diagnostics were saved on the server and only that container was removed. The exact runner registration was already absent. The exact source remains on remote main and the reviewed branch.

A single [full rerun of the same official workflow](https://github.com/signal0verse/signalverse-main/actions/runs/47304970759/attempts/2) was requested for the same SHA, same main/push event and unchanged test bodies, deadlines, workflow, resource limits and release gates. No extra source push, artifact, backup, approval or deployment was performed at this checkpoint.

