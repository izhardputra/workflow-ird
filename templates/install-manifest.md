# Install manifest

Written by `SETUP.md` to `local/install-manifest.md` **before the first change**, and updated after every step that succeeds. Uninstall, update, resume, and rollback act only on the entries listed here. One manifest per install run; a reconfigure appends a new run section with its own id.

## Run <install id>
- Install id: `wi-<YYYYMMDD-HHMMSS>-<4 random hex>` (unique per run)
- Started: <YYYY-MM-DD HH:MM time zone>
- Status: `applying` | `applied` | `rolled-back` | `uninstalled`
- Mode: install | reconfigure | update
- Constitution version: <x.y.z>
- Clone: `<absolute path>`; `~/.workflow-ird`: clone-in-place | symlink | junction
- Backup folder: `local/backups/<install id>/`

### Snapshots (taken before any change)
One row per existing entry the proposal touches. Entries that are links to the same target share one target snapshot.

| # | Path (absolute) | Type | Link target | SHA-256 of content | Size | Snapshot file |
|---|---|---|---|---|---|---|
| S1 | | file / symlink / junction / absent | | | | `backups/<id>/S1-<name>` or `T1` |

| Target # | Target path | SHA-256 | Snapshot file | Entries pointing here |
|---|---|---|---|---|
| T1 | | | `backups/<id>/T1-<name>` | S… |

### Steps
In the order of the approved proposal. Status: `pending`, `done`, `skipped`, `failed`, `undone`.

| Step | Action | Path (absolute) | Result (type, target or SHA-256) | Status | Undo |
|---|---|---|---|---|---|
| 1 | | | | pending | |

### Scheduled tasks and T3 projects
| What | Id | Title | Created or reused | Status |
|---|---|---|---|---|
