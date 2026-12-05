# Install manifest

Written by `SETUP.md` to `local/install-manifest.md`. A path's row is written **before** the path is touched. Resume, rollback, uninstall, update, and the radar's integrity check act only on the paths listed here, using the state table in `SETUP.md` ("The safety model"): they look at each path as it is now. No backups or snapshots are kept; an entry that was in the way is renamed in place to `<name>.before-workflow-ird`.

## Runs
One row per run, added before the run's first change. Reconfigure and update add a row; they never remove one.

| Install id | Mode | Started | Status | Constitution version | Report |
|---|---|---|---|---|---|
| `wi-<YYYYMMDD-HHMMSS>-<4 hex>` | install / reconfigure / update / uninstall | <YYYY-MM-DD HH:MM time zone> | `applying` / `applied` / `rolled-back` / `uninstalled` | <x.y.z> | empty / `sent <issue URL>` / `given as text` / `declined` |

Report: the outcome of `SETUP.md` step 8 (feedback to upstream) for this run. Empty means it was not offered yet; any value means it is not offered again in this run.

- Clone: `<absolute path>`
- `~/.workflow-ird`: clone-in-place (never removed) / symbolic link / junction

## Paths
One row per path this install takes or decided to keep. Ours: what a path holds when it is ours and unchanged. Before: what Explore saw. State: `intent` (row written, path not yet touched), `moved-aside`, `placed`, `kept` (owner's entry, nothing written), `restored`, `left` (changed or not ours; reported).

| Path (absolute) | Role | Ours: link → target, or copy SHA-256 | Before (Explore): type → target | Moved aside to | State |
|---|---|---|---|---|---|
| `~/.workflow-ird` | workflow link | junction → `<clone>` | absent | | placed |
| `<rule file path>` | rule file, <harness> | symlink → `~/.workflow-ird/local/rules.generated.md` | symlink → `<other target>` | `<rule file path>.before-workflow-ird` | placed |
| `<rule file path>` | rule file, <harness> | copy, SHA-256 `<hash>` | file | `<rule file path>.before-workflow-ird` | placed |
| `<rule file path>` | rule file, <harness> | none | file, SHA-256 `<hash>` | | kept |
| `<skill destination>` | skill `setup-project`, <harness> | directory link → `~/.workflow-ird/skills/setup-project` | absent | | placed |

A copy's SHA-256 is updated whenever update or reconfigure rewrites it.

## Radar
The scheduled task currently waiting in the chain. Each radar run replaces the row with its successor. Uninstall deletes only the task id listed here, never by title.

| Task id | T3 project id | Project created or reused | Runs at |
|---|---|---|---|
| | | created / reused | <YYYY-MM-DD HH:MM time zone> |

With the radar off or skipped, this table says `none` and why.
