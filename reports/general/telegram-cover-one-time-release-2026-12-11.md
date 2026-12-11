# Scoped Telegram cover release and welcome covers

## Metadata

- Date: 2026-12-11
- Task ID: telegram-cover-one-time-release-2026-12-11
- Module: Native Telegram cover administration and publishing
- Mode: Exact-source official release in progress
- Starting executable: f84d18e8065ee049028a5d1e4527cec624875ed4
- Requested candidate: 28f8a59285e6b929d5c2d9bc85d5d4d295002ec2

## Objective

Release the reviewed cover upload and official bot button changes only after the official test suite succeeds. Refresh the Persian and English welcome cover images.

## Scope

The candidate contains the Telegram media change and a verified historical source projection. The one-time workflow accepts this candidate and predecessor only. Existing artifact and guarded approval requirements apply.

## Actions Taken

- Created matching welcome covers using the built-in image generator and updated the two welcome cover settings.
- Verified the new Persian and English previews in the live Telegram admin panel. Both previous reusable files are still available for rollback.
- Started the official suite with the reviewed workflow on the isolated server. The first historical source-preservation check passed.
- Started the private backup and cold-restore rehearsal. The backup completed.
- Prepared a bounded release controller that requires successful official CI, an independently verified archive, and an exact one-use approval before delivery.

## Checks

- [Official CI run](https://github.com/signal0verse/signalverse-main/actions/runs/48702067816)
- [Welcome cover in Persian](https://signal.easybitpay.com/storage/telegram-covers/welcome_fa_4e888c1074b130ca.png)
- [Welcome cover in English](https://signal.easybitpay.com/storage/telegram-covers/welcome_en_41f28d31fed532fd.png)

## Remaining work

The official run and restore rehearsal are still in progress. A software deployment or live publishing verification has not yet been recorded.
