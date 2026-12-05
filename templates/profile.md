# Profile: <machine label>

Written by `SETUP.md` on <YYYY-MM-DD>. One file per machine, at `~/.workflow-ird/local/profile.md` (git-ignored). Changed only as `constitution/rules.md` says ("Roles"), with a line in the change log at the bottom. The install manifest is `local/install-manifest.md`.

Constitution version installed: <x.y.z>

## Always-on lines
The block between the markers is copied verbatim to the top of `local/rules.generated.md` by `tools/generate-rules.sh`, so every thread sees it without a tool call. Keep exactly one pair of markers, and keep the block short.

<!-- always-on:start -->
## This machine
- Reply to the user in <language>. Workflow files stay in English.
- Orchestrator: `<harness> · <model>`. Fallback: `<harness> · <model>`; a thread switched to the fallback while orchestrating stays the orchestrator, a new thread on that model does not. From another harness, continue from a summary of at most <N> tokens.
- Role table and machine facts: `~/.workflow-ird/local/profile.md`.
<!-- always-on:end -->

With no orchestrator, the second line reads instead: `- Orchestrator: none. Every thread does its own work; read constitution/routing.md on entering a development stage.`

## Choices

| Choice | Value | Options offered |
|---|---|---|
| Reply language | <language> | |
| Orchestrator | `<harness> · <model>` / none | recommended from this machine's model list |
| Orchestrator fallback | `<harness> · <model>` / not asked (orchestrator none) | |
| Skill pack | addy-osmani / superpowers / matt-pocock / none | adapters in `packs/` |
| Context7 in new projects | on / off | |
| "No code comments" project rule | on / off | on by default |
| Monthly radar | on / off / skipped | details under "Radar" below |
| Benchmark source | https://benchlm.ai | the one place this URL is set; replace the line to change it |
| Upstream repository | https://github.com/izhardputra/workflow-ird | or your fork's upstream |
| Where the clone lives | `<absolute path>` / clone-in-place at `~/.workflow-ird` | |
| How `~/.workflow-ird` points to it | symlink / junction / none (clone-in-place) | |
| Rule-file delivery | per harness, see "Global rule files" | link / copy / kept (not installed) |

## Roles
Roles are defined in `constitution/routing.md`. Effort uses the harness's own option name. Direct-work roles never use the orchestrator's model when another model exists.

| Role | Harness · model | Effort | Why (score, quota, experience) |
|---|---|---|---|
| planner | | | |
| heavy coder | | | |
| routine coder | | | |
| analyst | | | |
| researcher | | | needs web search |
| operator | | | needs browser or computer use |
| mechanical | | | |
| bulk | | | |
| reviewer of `<family A>`-built work | | | |
| reviewer of `<family B>`-built work | | | |

A role left empty because its ability is `unavailable` reads `blocked: <ability> unavailable`.

### Own rows
Work types the owner adds. A row here overrides the rows above for that kind of work.

| Work | Harness · model | Effort |
|---|---|---|

### Not used
Models listed on this machine but left out, with the reason.

## Facts found on this machine
- OS and version:
- Shells (with full paths; on Windows, Git Bash's own `bash.exe`):
- Symbolic links possible: yes / no (how checked). Junctions (Windows): yes / no.
- T3 Code version: <from app metadata> / unknown
- T3 tools in the setup session: orchestrator_capabilities, delegate_task, schedule_task, list_scheduled_tasks, t3_project_create, t3_environment_links: each yes / no
- Linked machines: none / `<label>` (environment id, link expiry)

### Harnesses
Listed = in `orchestrator_capabilities`. Enabled = as T3's settings show. Tested = a real thread ran in it. Unknown values stay `unknown`.

| Harness | Listed | Enabled | Tested | Signed in | Models listed | Options (name: levels, default) | Price / plan |
|---|---|---|---|---|---|---|---|

### What each harness can do
Each ability: `yes` (used successfully in a probe), `no`, `unknown` (not probed), or `unavailable` (no harness here has it). A thread that runs proves login and delegation only.

| Harness | Web search | Browser | Computer use | PDFs | T3 delegation | T3 secret card |
|---|---|---|---|---|---|---|

### Global rule files
Paths, link targets, hashes, and moved-aside names are in `local/install-manifest.md`.

| Harness | Effective path | Decision (kept / migrated) | Delivery (link / copy / none) |
|---|---|---|---|

### Skill packs found before install
| Pack | Harness | Scope (user / project) | Project path |
|---|---|---|---|

### Benchmarks
- Last read: <YYYY-MM-DD>, into `local/model-scores.md` (source: the Choices table)
- Unmapped model ids (aliases, names the site does not list):
- Web access on this machine: yes / no (if no: scores cannot be refreshed here)

### Radar
Keep one of the three forms.
- **on**: chain title `workflow-ird radar`; T3 project <name>; schedule: the 1st of each month at <HH:MM> <time zone>. The waiting task's id and the project id are in `local/install-manifest.md` ("Radar").
- **off**: the owner chose not to run it.
- **skipped**: <reason, for example `schedule_task` missing in the setup session>.

### Other machines
- 

## Change log
- <YYYY-MM-DD>: written by SETUP.md, install id <id> (constitution <x.y.z>).
