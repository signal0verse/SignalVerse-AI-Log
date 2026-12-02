# Spot Swing overview loading repair

- Ending commit: b02154e31aa7835c8cd2b4cf5febe70efd8650e0
- Verified active runtime: 385a9569d8cb8acf1530a4b7399dba0326c7cea8
- Source review: https://github.com/signal0verse/signalverse-main/pull/327
- Candidate Production CI: https://github.com/signal0verse/signalverse-main/actions/runs/46919941867
- Existing main-branch Production CI: https://github.com/signal0verse/signalverse-main/actions/runs/46907903970

The native Demo and Real setup list now reads latest decisions with one
owner- and mode-scoped SQL request using the existing Spot decision index.
The saved chart request and cycle-history request can complete independently.
The public market preview can use verified rankings while ticker statistics
are unavailable. It retries temporary failures and can serve the last valid
server snapshot while rereading its providers. Public chart retries preserve
the same venue and pair.

The exact candidate passed 129 targeted tests, the disposable PostgreSQL
migration and role checks, the frontend and API builds, the canonical
archive check, and the historical scope verification. The focused tests ran
with private networking and no production database access. The targeted
frontend diagnostic comparison introduced zero new diagnostics after a
narrowing correction. The API comparison introduced none and the final
successor kept API source identical. The initial full-project compiler
comparison reached its time limit and is not counted as a pass.

The candidate was read back on its private feature branch. The official
candidate check started on a separate hosted runner via a draft pull request.
The pre-existing main-branch production check was still active when the
release lane was last checked. Official main-branch CI, artifact validation,
production migration and activation are pending. No live application
settings, orders or schema were changed.
