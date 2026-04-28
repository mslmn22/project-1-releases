# project-1 releases

Public installer artifacts + DB sync for the private [`mslmn22/project-1`](https://github.com/mslmn22/project-1) repo.

- `app-vX.Y.Z` — Windows installer artifacts for Batch Tracker desktop app (used by `electron-updater`).
- `db-latest` — Rolling DB backup (used by `npm run db:pull` and the desktop app's first-run bootstrap).
- `db-YYYY-MM-DD` — Daily snapshots.

Do not commit code here — this repo is for binary release artifacts only.
