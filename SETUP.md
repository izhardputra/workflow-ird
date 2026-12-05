# SETUP

The installer for workflow-ird. It is a prompt for an agent, not a script. Open a T3 thread in your clone of this repository and say "run SETUP.md". The same file covers resume and rollback of a half-finished install, reconfiguring, updating after `git pull`, and uninstalling.

**Status**: this installer has been read and dry-run reviewed, but not yet run end to end on a real machine. Try it first on a machine or harness you can afford to reset. Every change is shown as a proposal before it is made.

## For the agent running this file

- **Which thread runs this.** A thread in a harness that can read and write local files, on a model that is allowed to do the work itself. On a machine where another workflow already names an orchestrator, do not run this in the orchestrator's model: its rules would make it refuse or delegate. You may open other threads only for the optional probes (step 2) and for verification (step 7).
- Steps 1 to 4 change nothing on the machine. Step 2 spends quota, so it is asked for first.
- Ask one question per message, multiple choice, the recommended answer first with its reason. Skip any question the earlier steps settled.
- **Never write through a link.** If a path you are about to replace is a link, remove the link entry itself first, then place the replacement. Writing to it would change the shared target for every harness that points there.
- **Never replace an existing entry** you did not create in this install. A collision is skipped, or offered as a migration the owner approves on its own.
- Never edit `constitution/`, `skills/`, `packs/`, `reference/`, `templates/`, or `tools/`. You write in `local/`, in the global rule files and skill folders the owner approves, and in T3 (a scheduled task, a project).
- Every command names its shell. On Windows, file and link operations run in Windows PowerShell; the generator runs in Git Bash, located explicitly (see "Command reference"), because `bash` on the path may be the WSL launcher. Quote every path; use absolute paths.
- Secrets and logins go through T3's secret card. Read `reference/t3-capabilities.md` before asking the owner to do anything by hand.
- If a step fails twice the same way, stop and report what you tried; propose another way.
- Reply in the language the owner writes in until a reply language is chosen.
- Each check ends as `pass`, `fail`, or `skipped` (with the reason: feature off, harness not installed, harness kept as it was, tool not available in this session).

## Which mode

Inspect `~/.workflow-ird` (read-only; see "Inspect an entry" in the command reference):
- **Absent**: install, steps 1 to 8, with the clone where it is now.
- **A folder or a link that resolves to a clone of this repository** (it has `SETUP.md`, `tools/generate-rules.sh`, and `constitution/rules.md` with one `Constitution version:` line; with `.git`, `git -C <path> remote -v` usually names `workflow-ird`), and no `local/install-manifest.md`: install. If it is the folder you are running from, it is a valid **clone-in-place**; say so and continue.
- **`local/install-manifest.md` with a run whose status is `applying`**: a half-finished apply. Offer **resume** (recommended when the cause of the stop is fixed) or **rollback**; see "Resume and rollback".
- **A manifest whose last run is `applied`**: ask which one, recommended first by what the owner said: **reconfigure**, **update** (after `git pull`), or **uninstall**.
- **Anything else** (a folder or link that is not this repository): report what you found, change nothing, and ask.

## 1. Inventory (read-only, opens no threads, spends no quota)

Record every finding; it goes in the profile. Write `unknown` where something cannot be read; do not guess.

- **System**: OS and version, shells available (on Windows: Windows PowerShell 5.1, PowerShell 7, Git Bash and its full path, WSL), the home folder.
- **T3 tools in this session**: which of these exist: `orchestrator_capabilities`, `delegate_task`, `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task`, `t3_project_create`, `t3_project_list`, `t3_environment_links`. A feature that needs a missing tool is offered in its manual form or marked `skipped`.
- **T3 version**: from the app's own metadata (Windows: the installed app's version in Settings → Apps, or the version resource of its executable; macOS: the app bundle's `Info.plist`; or the owner reads it in T3's about screen). `orchestrator_capabilities` does not report it.
- **Harnesses and models**: `orchestrator_capabilities` returns a short list of providers, models, and options (use `search` to find more). It does not report prices, login state, or the app version. Record per harness: **listed** (it appears there), **enabled** (as T3's settings show it, or `unknown`), **tested** (only after a probe or verification). Price, options, and login may stay `unknown`.
- **Harness CLIs** on the path: `claude`, `codex`, `agy` (Antigravity), `pi`; and `git`, `gh`, `node`/`npx`.
- **Effective global rule file per harness**. Report it before proposing anything:
  - Claude Code: `$CLAUDE_CONFIG_DIR/CLAUDE.md` if that variable is set, else `~/.claude/CLAUDE.md`.
  - Codex: the Codex home is `$CODEX_HOME` if set, else `~/.codex`. In it, `AGENTS.override.md` takes priority over `AGENTS.md` when present.
  - Pi: `$PI_CODING_AGENT_DIR/AGENTS.md` if set, else `~/.pi/agent/AGENTS.md`.
  - Antigravity: `~/.gemini/AGENTS.md` and `~/.gemini/GEMINI.md` (it reads both names; the folder may not exist). T3 runs Antigravity with its own profile folder and brings these files in from the real `~/.gemini` at each session start; leave T3's folder alone.
  - Also read T3's settings file for a per-provider home path; where one is set, the harness reads its files from there.
- **For every rule file and every path the install might create** (`~/.workflow-ird`, the skill folders in step 6.6): the entry type (absent, file, symlink, junction, other), the link target if it is a link (also when the target is missing: a dangling link), the SHA-256 and size of the content read through the path. Group entries that point to the same target: several harnesses often share one file of another workflow.
- **Links possible**: macOS and Linux: yes. Windows: symbolic links need Developer Mode (registry value `AllowDevelopmentWithoutDevLicense` = 1 under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock`) or `SeCreateSymbolicLinkPrivilege` (`whoami /priv`); directory junctions work without either on a local NTFS volume. Do not test by creating a link.
- **WSL**: if the owner works in WSL, find out where T3 runs the harnesses (Windows side or inside WSL) and inventory that home folder.
- **Skill packs already present**: for each of the three packs in `packs/`, record the harness, the scope (user-wide or project), and the project path where the listing shows one (`claude plugin list`, `codex plugin list`, `agy plugin list`, `pi list`, `~/.claude/skills/`, `~/.agents/skills/`). A pack installed only in another project is not installed for new projects.
- **Linked machines**: `t3_environment_links`, if available; each machine and when its link expires.
- **Earlier installs**: see "Which mode"; also rule files that link into another workflow's folder.

## 2. Probes (optional; ask before running)

Probes open threads and spend quota. Ask once: "Run probes: one small thread per harness, cheapest model, low effort (recommended when delegation tools exist), or skip them (abilities stay `unknown` and are tested at first use)?" Without `delegate_task`, skip this step and say so.

- **Abilities**: in each enabled harness, one thread whose brief asks it to *use* each ability once and report: search the web for one public fact; open one public page in a browser; read one small PDF from the thread scratch; say whether it has T3's delegation tools and secret card. A thread that merely runs proves the login and delegation only, not web or browser ability. Record `yes`, `no`, or `unknown` per ability; an ability no harness has is `unavailable`.
- **Benchmarks**: read the benchmark source (default `https://benchlm.ai`), following the site's own links to its overall and category boards (board paths change). Match each listed model id to a row. Record model ids that match no row (aliases such as `default`, or ids the site names differently) and missing values; never guess a score. If no harness here has web access, say plainly: scores cannot be read or refreshed on this machine; the role table will rest on the owner's experience, and `reference/model-scores.example.md` is only a dated example.

## 3. Ask

One question per message. Recommended answer first, with its reason. Skip what earlier steps settled.

1. **Reply language.** Recommended: the language the owner is writing in. Workflow files stay in English either way.
2. **Orchestrator.** Recommend one model from this machine's real list: the strongest (agentic and reasoning boards first, or the owner's experience) among harnesses with T3's delegation tools. It mostly talks and reads short reports, so it uses less quota than the workers. Options: the recommended model; the next one or two; `none`. Recommend `none` when the machine has one model, or no harness with delegation tools: every thread then does its own work.
3. **Fallback** (skip when the orchestrator is `none`). Recommended: the next strongest model in the same harness, because switching the thread keeps its context whole. Otherwise a model in another harness, continuing from a summary capped at 16,000 tokens (the owner may change the cap). A thread switched to the fallback stays the orchestrator.
4. **Role table.** Show a filled table for the roles in `constitution/routing.md`: harness, model, effort, and one reason per row. Draft rules: direct-work roles (all but planner and reviewer) never map to the orchestrator's model when another model exists; researcher and operator go only to a harness whose needed ability is `yes` or `unknown`; an ability that is `unavailable` leaves the role empty and marked blocked; mechanical and bulk go to the cheapest capable model; one reviewer row per builder family, from another family. With one family or one model, write the degraded form from `constitution/rules.md` in the row. Options: accept (recommended); change named rows.
5. **Own rows.** Kinds of work that need their own route. Recommended: none for now; the radar suggests rows from real threads.
6. **Skill pack for software projects.** Show what step 1 found (harness, scope, project). If a pack is installed user-wide, recommend it (no second set of skills). Otherwise recommend Addy Osmani's agent-skills: the most complete stage map, its own Definition of Done, and the only adapter read command by command. Then Superpowers (strong method, triggers itself, mostly user-wide installs), Matt Pocock's skills (light and composable, no ship stage), or `none` (plain prompts per stage, see `packs/README.md`). Each adapter's status line is part of the answer. Nothing is installed now; `setup-project` installs the pack per project.
7. **Context7 in new projects.** Recommended: on, so agents check current library docs instead of guessing. Added per project, never globally; whether it needs an API key is checked at the first project.
8. **"No code comments" project rule.** Recommended: on (the default): names, types, and tests carry the meaning; the reason for a change goes in the commit and PR. Off is a matter of taste.
9. **Monthly radar** (only if `schedule_task` and `list_scheduled_tasks` exist; otherwise `skipped`). Recommended: on, if this machine usually runs on the 1st of the month. Ask the time and time zone (recommended 08:00 local).
10. **Where the clone lives.** Recommended: where it is now. If it already is `~/.workflow-ird`, this is settled (clone-in-place).
11. **How `~/.workflow-ird` points to the clone** (skip for clone-in-place). Recommended: macOS and Linux, a symbolic link; Windows, a directory junction (no Developer Mode needed). Alternative on Windows with Developer Mode: a directory symbolic link.
12. **How each rule file is delivered.** Options: a symbolic link to `local/rules.generated.md` (updates arrive with no further step), or a copy (works everywhere; each update re-copies and compares hashes). Recommended: link where links are possible; on Windows without Developer Mode, copy. Do not push Developer Mode when copies are enough; mention it as an option.
13. **Existing rule files** (one decision per harness; show the inventory as `harness path → link target → content size and SHA-256`, grouped by shared target).
    - **(a) Keep what you have; install nothing over it** (recommended whenever such a file exists). This harness gets no rules from this workflow now. Offer to migrate later, one harness at a time.
    - **(b) Migrate this harness**: show a diff between this harness's current effective rules and the generated file. The entry is snapshotted, removed (the link entry only, never its target), and replaced by this workflow's rules. Its old rules are no longer loaded in this harness; other harnesses that share the old target keep them.
    - **(c) Migrate and carry the old rules into `local/own-rules.md`**: available, never recommended. Deduplicate by target (one copy per shared target). Say plainly: own rules reach every harness this workflow serves, so rules meant for one harness would reach the others. Needs explicit approval of exactly that.
    - **Antigravity**: one decision covers both `AGENTS.md` and `GEMINI.md`. State the effective path(s) and the restore operation for each. If (b) or (c) is chosen and both exist, ask once more whether `GEMINI.md` stays (its old rules then still load next to the new ones) or is moved into the backup folder (restored on uninstall). Never delete or move either as a side effect.
14. **Other machines** (only if step 1 found linked machines). Recommended: install there too, later, by running this file in a thread on that machine; each machine keeps its own profile and lists the others. Name which machine runs the radar (recommended: the one that is on most).

## 4. Propose

Write one change proposal and wait for explicit approval. It lists:
- the install id (`wi-<YYYYMMDD-HHMMSS>-<4 random hex>`) and the backup folder `local/backups/<install id>/`;
- the snapshot table: every existing entry to be touched, with type, link target, SHA-256, and its snapshot file (one snapshot per shared target);
- every step, as a table: number · action · absolute path · exact command and its shell · undo;
- every harness or feature left out, as `skipped` with the reason;
- the full profile as it will be written, and the diff for each migrated harness;
- anything that cannot be undone, marked, and confirmed once more.

## 5. Write the manifest

Before the first change, write `local/install-manifest.md` in the clone's `local/` folder (create the folder; it is git-ignored) from `templates/install-manifest.md`: the install id, status `applying`, the snapshot table, and every approved step as `pending`. The clone's `local/` is the same folder as `~/.workflow-ird/local/` in every install mode.

## 6. Apply

Do the steps in order. After each step that succeeds, set it to `done` in the manifest with its result (type, target or SHA-256). On a failure, set it to `failed`, stop, and offer resume or rollback.

### 6.1 Snapshots
Create `local/backups/<install id>/`. For each target: copy its content to the snapshot file and check the copy's SHA-256 against the inventory. For each plain file: the same. For each link: record its type and target (the target's content is in its target snapshot). Do not continue until every snapshot is verified.

### 6.2 `~/.workflow-ird`
Clone-in-place: nothing to do. Otherwise create the approved link (symbolic link or junction) to the clone, after checking the path is absent, including no dangling link.

### 6.3 Local files
Write in `local/`, as UTF-8 without a byte-order mark:
- `profile.md` from `templates/profile.md`, every placeholder filled. The always-on block holds the reply language, the orchestrator, and its fallback (or `none`).
- `inbox.md` from `templates/inbox.md`.
- `model-scores.md`: the probe's scores in the shape of `reference/model-scores.example.md`, dated, with unmapped ids and missing values listed; or a file that says no scores were read and why.
- `own-rules.md`, only if (c) was approved: one section per shared target, deduplicated.

### 6.4 Generate the rules file
Run `tools/generate-rules.sh` (see "Run the generator"). It builds a candidate next to `local/rules.generated.md`, checks it (one marker pair in the profile, a non-empty header, one version line, the whole constitution block byte for byte, the footer), and only then replaces the active file by renaming. Any failed check leaves the last good file in place and exits non-zero. Never edit the generated file by hand.

### 6.5 Global rule files
For each harness the owner chose to install or migrate:
1. Check that the entry still matches its snapshot (type, target, SHA-256). If not, stop: it changed since the inventory.
2. If an entry exists: remove the entry itself (the link only, or the plain file whose snapshot is verified). See "Remove a link entry".
3. Create the parent folder if missing (`~/.gemini` often is).
4. Place the rules: a symbolic link to `~/.workflow-ird/local/rules.generated.md`, or a copy of it. Check: the link's target, or the copy's SHA-256 equal to the generated file's.

### 6.6 The `setup-project` skill
Destinations: Claude Code `~/.claude/skills/setup-project`; Codex `~/.agents/skills/setup-project`; Antigravity and Pi, the user skills folder their documentation names, if one is found (otherwise `skipped`; that harness can read `~/.workflow-ird/skills/setup-project/SKILL.md` when asked). For each: if anything exists at the destination (a folder, a file, a link, a dangling link), it is a collision: skip it, or offer a migration the owner approves on its own; never replace. Otherwise create a directory link (symbolic link, or a junction on Windows) to `~/.workflow-ird/skills/setup-project`.

### 6.7 The radar (if on)
1. A scheduled task lives in a T3 project. Use an existing project rooted at the clone, or create one with `t3_project_create`. Record in the manifest and profile whether it was **created** or **reused**.
2. Check with `list_scheduled_tasks` that no task titled `workflow-ird radar` exists in that project. If one does, report it and ask; never create a second chain.
3. Create the first task with `schedule_task`: `title: "workflow-ird radar"`, `projectId` of that project, `schedule: {type: "once", runAt: <1st of next month at the chosen time, in ISO form with the time zone>}`, `bindToCurrentThread: false` (a new thread per run), and the prompt: "Read `~/.workflow-ird/constitution/radar.md` and do what it says, starting with 'How it is scheduled'."
4. Record the task id, title, and next run in the manifest and the profile.

### 6.8 Finish
Set the run's status to `applied`.

## 7. Verify

Every check ends `pass`, `fail`, or `skipped` with the reason.

- **Rules loaded, per harness that got a rule file.** The check question, sent as the only message in a **fresh** thread of that harness:

  > Without using any tool, answer from the instructions you already have: which language must you reply in, which model is the orchestrator, and which constitution version is loaded? If you have no such instructions, say "not loaded".

  With `delegate_task`: send it as a new delegated thread (cheapest model, low effort). Without it: ask the owner to open a new thread in each installed harness, paste the question, and paste the answer back. Pass: the answers match the profile and the thread used no tool. This thread you are in started before the files existed, so it does not count.
- **Delivery**: for each link, the target; for each copy, its SHA-256 equals the generated file's.
- **Generator**: `tools/generate-rules.sh` exited 0 and printed `OK`.
- **`setup-project` visible** in a fresh thread of each harness that got it, or `skipped`.
- **Radar task** listed by `list_scheduled_tasks`, or `skipped`.
- **Kept harnesses**: their rule file still matches its snapshot (`skipped` for install, `pass` for "left untouched").

If a harness fails: check its effective path (step 1), the link, and whether the harness caches rules until its next session (on Windows, T3 copies Antigravity's files at session start). Two failures the same way: stop and report.

**The smallest install passes too.** Example: Windows, Pi only, no delegation tools, radar off, pack `none`. Orchestrator `none`; abilities `unknown` or `unavailable`; probes `skipped`; the owner pastes the check question into one fresh Pi thread → `pass`; radar `skipped`; `setup-project` `skipped` or `pass`; done.

## 8. Report

In the chosen reply language: every file and link created, with its path (checked to exist); each check's result; what was skipped and why; what was not verified; the manifest path. Then the next step: with an orchestrator, "open a new thread on <orchestrator model>"; with `none`, "just open a normal thread and work". End with **Decisions & assumptions**.

## Resume and rollback

- **Resume**: read the manifest's `applying` run. For each `done` step, check its result is still in place. Fix or ask about anything that drifted. Continue with the first `pending` or `failed` step.
- **Rollback**: undo the `done` steps in reverse order, each by its recorded undo, and verify each (an original link recreated with its type and target; an original file restored from its snapshot with a matching SHA-256). Mark each `undone`, then the run `rolled-back`. The snapshots stay.

## Reconfigure

1. Read the profile and the manifest. Re-run the parts of step 1 that may have changed, and probes only if the owner agrees.
2. Ask only the questions whose answer may change.
3. Propose: the profile diff, rule files added, migrated, or removed, the radar change. A new run section in the manifest with its own install id.
4. Apply as in step 6 (snapshots first), regenerate (6.4), re-copy where delivery is copy, and add a line to the profile's change log.
5. Verify the harnesses whose rule file or always-on lines changed.

## Update after `git pull`

1. Pull in the clone. In a fork, first merge upstream into the fork (see `README.md`).
2. Read `CHANGELOG.md` from the profile's "Constitution version installed" to the new version. Report the changes in the reply language.
3. If the changelog adds a profile field or a question, ask only that question.
4. Regenerate with `tools/generate-rules.sh`. If it fails, the last good file stays active; report and stop.
5. For each rule file in the manifest delivered as a copy: check it still has the SHA-256 the manifest recorded (if not, it changed since install: ask before touching it), replace it with a fresh copy, and compare SHA-256 with the generated file. For each link: check its target.
6. Verify **every** harness with a rule file (step 7, first check), not one.
7. Update "Constitution version installed", add a change-log line in the profile, and record the run in the manifest.

The update never changes the owner's choices, never edits the constitution, and acts only on manifest entries.

## Uninstall

Act only on manifest entries. Propose, then apply after approval.
1. **Check before removing anything.** Every snapshot file exists and has its recorded SHA-256. Every entry this workflow placed is still as placed (link target, or copy SHA-256). An entry that changed since install gets a separate question: leave it, or restore over it.
2. **Restore each rule file**: remove this workflow's entry (the link only, or the copy), then recreate the original: a link with its original type and target; a file from its snapshot; nothing if it was absent. Verify each: type, target, and SHA-256 equal the snapshot. (A shared target was never written, so it needs no restore; check its SHA-256 and report any difference as the other workflow's own change.)
3. **Skill links** this workflow created: remove the link only, after checking it is still the link that was created.
4. **Radar**: delete every scheduled task titled `workflow-ird radar` in the recorded project. Delete the T3 project only if the manifest says it was created, and only after asking (the folder stays).
5. **`local/`**: offer to save it (profile, inbox, own rules, manifest, backups) to a folder the owner names; it is not in git.
6. **`~/.workflow-ird`**: remove the link only (symbolic link or junction). The clone is never deleted, not even for clone-in-place, unless the owner makes that a separate, explicit choice, confirmed once more.
7. **Verify** with one fresh thread per harness (or the owner pasting the check question) that this workflow's rules are no longer loaded, and that each restored entry matches its snapshot. Mark the run `uninstalled`.
8. Packs that `setup-project` installed user-wide are listed in each project's `docs/WORKFLOW.md`; remove them with the adapter's commands only if the owner wants. Windows Developer Mode, if the owner turned it on for this, may be turned off.

## Command reference

Tested on Windows 11 with Windows PowerShell 5.1 and Git for Windows, with spaces in the paths. The `sh` forms are standard POSIX but were not run on macOS or Linux for this release.

### Locate Git Bash (Windows PowerShell)
`bash` on the path may be the WSL launcher (`C:\Windows\System32\bash.exe`). Find Git's own:
```powershell
$gitExec = git --exec-path
$gitRoot = (Resolve-Path -LiteralPath (Join-Path $gitExec '..\..\..')).Path
$bash = Join-Path $gitRoot 'bin\bash.exe'
if (-not (Test-Path -LiteralPath $bash)) { Write-Error "Git Bash not found at $bash" }
```
Git Bash rewrites arguments that start with `/` when it calls a Windows program (so `cmd /c` breaks inside Git Bash). Run Windows commands from PowerShell, and pass Git Bash only a script path and plain arguments, never a `-c` string from Windows PowerShell 5.1 (it mangles embedded quotes).

### Run the generator
```sh
# macOS / Linux (sh)
sh "$HOME/.workflow-ird/tools/generate-rules.sh" "$HOME/.workflow-ird"
```
```powershell
# Windows PowerShell, after "Locate Git Bash"
$wf = Join-Path $env:USERPROFILE '.workflow-ird'
& $bash (Join-Path $wf 'tools\generate-rules.sh') ($wf -replace '\\', '/')
if ($LASTEXITCODE -ne 0) { Write-Error 'generator failed; the last good file is still active' }
```

### Inspect an entry (type, target, hash)
`Test-Path` in Windows PowerShell 5.1 can return True for a dangling link and False in other cases; list the parent folder instead.
```sh
# sh
p="$HOME/.claude/CLAUDE.md"
if [ -L "$p" ]; then echo "symlink -> $(readlink "$p")"; elif [ -e "$p" ]; then echo "file"; else echo "absent"; fi
[ -f "$p" ] && { sha256sum "$p" 2>/dev/null || shasum -a 256 "$p"; }
```
```powershell
# Windows PowerShell
$p = Join-Path $env:USERPROFILE '.claude\CLAUDE.md'
$entry = Get-ChildItem -LiteralPath ([IO.Path]::GetDirectoryName($p)) -Force -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -eq [IO.Path]::GetFileName($p) }
if (-not $entry) { 'absent' } else {
  "type: $(if ($entry.LinkType) { $entry.LinkType } else { 'file' }); target: $($entry.Target -join '')"
  try { (Get-FileHash -Algorithm SHA256 -LiteralPath $p -ErrorAction Stop).Hash } catch { 'no readable content (dangling link?)' }
}
```

### Create a file link, refusing if anything is there
```sh
# sh
target="$HOME/.workflow-ird/local/rules.generated.md"
link="$HOME/.claude/CLAUDE.md"
if [ -e "$link" ] || [ -L "$link" ]; then echo "refusing: $link exists" >&2
else mkdir -p "$(dirname "$link")" && ln -s "$target" "$link" && echo "linked: $link -> $(readlink "$link")"; fi
```
```powershell
# Windows PowerShell (needs Developer Mode)
$target = Join-Path $env:USERPROFILE '.workflow-ird\local\rules.generated.md'
$link = Join-Path $env:USERPROFILE '.claude\CLAUDE.md'
$parent = [IO.Path]::GetDirectoryName($link)
$entry = Get-ChildItem -LiteralPath $parent -Force -ErrorAction SilentlyContinue | Where-Object { $_.Name -eq [IO.Path]::GetFileName($link) }
if ($entry) { Write-Error "refusing: $link exists" } else {
  New-Item -ItemType Directory -Force -Path $parent | Out-Null
  cmd.exe /c mklink "$link" "$target"
  (Get-Item -LiteralPath $link -Force).Target
}
```
Do not use `New-Item -ItemType SymbolicLink` in Windows PowerShell 5.1: it asks for administrator rights even with Developer Mode on.

### Create the directory link for `~/.workflow-ird`
```sh
# sh
clone="/absolute/path/to/workflow-ird"
link="$HOME/.workflow-ird"
if [ -e "$link" ] || [ -L "$link" ]; then echo "refusing: $link exists" >&2; else ln -s "$clone" "$link"; fi
```
```powershell
# Windows PowerShell: a junction, no Developer Mode needed (use mklink /D for a directory symlink instead)
$clone = 'C:\absolute\path\to\workflow-ird'
$link = Join-Path $env:USERPROFILE '.workflow-ird'
$entry = Get-ChildItem -LiteralPath $env:USERPROFILE -Force | Where-Object { $_.Name -eq '.workflow-ird' }
if ($entry) { Write-Error "refusing: $link exists" } else { cmd.exe /c mklink /J "$link" "$clone" }
```
The skill links (6.6) use the same commands with their own paths.

### Remove a link entry (never its target)
```sh
# sh: rm on a link removes the link; no trailing slash, no -r
[ -L "$link" ] && rm "$link"
```
```powershell
# Windows PowerShell: check the type first
$e = Get-Item -LiteralPath $link -Force
if ($e.LinkType -eq 'SymbolicLink' -and -not $e.PSIsContainer) { [IO.File]::Delete($link) }
elseif ($e.LinkType -in 'Junction', 'SymbolicLink') { [IO.Directory]::Delete($link) }
else { Write-Error "not a link: $link" }
```
Never use `Remove-Item -Recurse` on a link to a folder: it can delete the target's contents.

### Copy a file and compare hashes
```powershell
# Windows PowerShell: only onto an absent path, or onto a copy this workflow placed whose hash matches the manifest
$src = Join-Path $env:USERPROFILE '.workflow-ird\local\rules.generated.md'
$dst = Join-Path $env:USERPROFILE '.codex\AGENTS.md'
Copy-Item -LiteralPath $src -Destination $dst
if ((Get-FileHash -LiteralPath $src).Hash -ne (Get-FileHash -LiteralPath $dst).Hash) { Write-Error "copy differs: $dst" }
```
```sh
# sh
cp "$src" "$dst" && cmp -s "$src" "$dst" || echo "copy differs: $dst" >&2
```

### Write text as UTF-8 without a byte-order mark (Windows PowerShell 5.1)
In Windows PowerShell 5.1, `Out-File` and `>` write UTF-16LE with a byte-order mark, and `Set-Content` writes the ANSI code page. Use .NET:
```powershell
$path = Join-Path $env:USERPROFILE '.workflow-ird\local\inbox.md'
$text = [IO.File]::ReadAllText((Join-Path $env:USERPROFILE '.workflow-ird\templates\inbox.md'))
$utf8NoBom = [Text.UTF8Encoding]::new($false)
[IO.File]::WriteAllText($path, $text, $utf8NoBom)
```

## Platform notes

- **T3 on Windows** copies Antigravity's global rule files into its own profile folder at each session start instead of linking them: a regenerated file reaches Antigravity at its next session.
- **Signing in.** A worker can start some harness logins (a CLI's own login command that opens the browser), but they finish only when the owner approves in the browser on that machine. Do not retry a login that timed out while nobody was at the screen. Then check with a real thread, not T3's provider list, which can be stale right after a login.
- **T3 settings file.** T3 keeps provider and model-picker settings in a JSON file in its user-data folder and reloads it while running. This installer only reads it.
- **Schedules.** T3 has no monthly schedule; see `constitution/radar.md`.
- **More than one machine.** Each machine runs this file in its own clone and keeps its own profile and manifest. Paths, links, defaults, and model lists differ between machines.
