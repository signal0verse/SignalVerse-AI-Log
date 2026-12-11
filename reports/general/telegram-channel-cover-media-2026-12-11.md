# Telegram channel cover uploads and bot button

## Metadata

- Date: 2026-12-11
- Task ID: telegram-channel-cover-media-20261211
- Module: Telegram native administration and channel publishing
- Mode: Production content and storage repair, isolated software candidate
- Repository: SignalVerse Main
- Branch: codex/telegram-channel-cover-media-20261211
- Starting commit: f84d18e8065ee049028a5d1e4527cec624875ed4
- Candidate commit: 6f6e88a00d5b53feaac65a56943a8edf61e0dab4

## Objective

Repair cover uploads, install the Persian and English Market photos, support separate MP4 covers, and add the official bot button to signed channel posts.

## Scope

Channel cover files, the cover storage service rule, two Market photo settings and six video slots. The candidate adds upload controls and the Telegram publishing button.

## Actions Taken

- Restored write access to the dedicated cover directory for the running service.
- Registered the two approved Market images and confirmed both in the official Telegram dashboard.
- Staged and registered the six supplied H.264 MP4 files for the Persian and English Market, Prediction and News slots.
- Implemented file-type validation, separate photo and video settings, independent per-language selection, video preview, and localized official-bot buttons.

## Files Inspected

Relevant native admin, publishing, service configuration and isolated release workflow files.

## Files Changed

The isolated source commit contains eleven scoped application, operations, test and handoff files.

## Findings

The service could not write to its configured cover directory because that specific path was outside its writable mount list. Both local and production content were checked against the published byte identities.

## Tests Executed

- 46 offline publishing, validation and authorization cases passed.
- Web and admin builds passed. Admin, coins, analysis and copy trade API bundles compiled.
- Production service health and a write probe in the running service namespace passed.
- Both market covers displayed in the live panel. All six MP4 endpoints returned HTTP 206 with the requested bytes.
- Browser file-chooser automation could not complete the live UI upload test.
- The unchanged historical source gate rejected the new candidate because it pins the previous scoped release to its original parent. The normal release accepts successful main-push CI only. The queued diagnostic branch run was withdrawn so it would not consume the shared runner.

## Build Result

Focused checks and builds passed. The software candidate is pending release authorization.

## Git Status

Isolated branch published. The live binary remains at the starting release.

## Remaining Issues

The live panel needs the candidate software release before it can expose the video controls and the glass button on new posts.
