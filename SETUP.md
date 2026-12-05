# SETUP

The installer for workflow-ird. It is a prompt for an agent, not a script. Open a T3 thread in your clone of this repository and say "run SETUP.md". The same file covers resume, rollback, reconfigure, update after `git pull`, and uninstall.

**Status**: this installer has been read and dry-run reviewed, but not yet run end to end on a real machine. Try it first on a machine or harness you can afford to reset. Every change is shown as a proposal before it is made.

## For the agent running this file

- **Which thread runs this.** A thread in a harness that can read and write local files, on a model allowed to do the work itself. On a machine where another workflow already names an orchestrator, do not use the orchestrator's model: its rules would make it refuse or delegate.
- Steps 1 to 4 change nothing. Step 2 spends quota, so ask first.
- One question per message, multiple choice, the recommended answer first with its reason. Skip what earlier steps settled.
- Never edit `constitution/`, `skills/`, `packs/`, `reference/`, `templates/`, or `tools/`.
- Every command names its shell. On Windows, file and link operations run in Windows PowerShell; the generator runs in Git Bash found by path (see "Command reference"), because `bash` on the path may be the WSL launcher. Quote every path.
- Secrets and logins go through T3's secret card. Read `reference/t3-capabilities.md` before asking the owner to do anything by hand.
- If a step fails twice the same way, stop and report.
- Reply in the owner's language until a reply language is chosen.
- Every check ends `pass`, `fail`, or `skipped` (with the reason: feature off, harness not installed, harness kept, tool missing in this session).

## The safety model

Three rules and one table. Everything below relies on them.

1. **Move aside; never copy over, never delete an entry that is not ours.** If a path this install wants is occupied (a file, a link, a junction, a dangling link) and the owner approved taking it, rename the entry in place to `<name>.before-workflow-ird` in the same folder, then create ours at the original path. A rename keeps a link a link, with its target untouched. If `<name>.before-workflow-ird` already exists, stop for that path and report.
2. **Intent first.** Before touching a path, write its row in the manifest (`local/install-manifest.md`, from `templates/install-manifest.md`): what ours will be (a link and its target, or a copy and its SHA-256), what was there at Explore, and the moved-aside name.
3. **Write our own files by temporary file and rename.** Never copy onto an existing path. Write a temporary file in the destination's folder, check it, then rename it over the destination, and only if the destination is absent or is a regular file whose SHA-256 equals the manifest's. A destination that became a link, a folder, or other content is left alone and reported.

**The state table.** Resume, rollback, and uninstall look at each manifest path as it is now, not at a log of what was done. Safe to run again after an interruption at any point.

| What is at the path now | Resume | Rollback and uninstall |
|---|---|---|
| Ours, unchanged (type and target or SHA-256 as in the manifest) | done | remove it; then rename the moved-aside entry back, if there is one |
| Ours, changed since it was placed (manifest says placed; it no longer matches) | leave it, report, ask | leave it, report, ask as a separate explicit choice |
| Nothing, and a moved-aside entry exists | create ours | rename the moved-aside entry back |
| Nothing, nothing moved aside | create ours | nothing to do |
| Something that is not ours | if it is the entry Explore saw and its migration was approved, move it aside and create ours; otherwise leave it and report | leave it and report |

Process rule files and skill links first, the `~/.workflow-ird` link last.

## Which mode

Look for `local/install-manifest.md` first in the clone this file runs from, then in `~/.workflow-ird/local/`.
- **No manifest, `~/.workflow-ird` absent**: install.
- **No manifest, `~/.workflow-ird` is this repository** (a folder or link with `SETUP.md`, `tools/generate-rules.sh`, and `constitution/rules.md`): install. If it is the folder you run from, it is a valid clone-in-place.
- **A run with status `applying`**: a half-finished run. Offer resume (recommended when the cause is fixed) or rollback; both use the state table.
- **Last run `applied`**: ask which one: reconfigure, update, or uninstall.
- **Anything else**: report what you found, change nothing, and ask.

## 1. Explore (read-only, no threads, no quota)

Write `unknown` where something cannot be read.

- **System**: OS and version, shells (on Windows: Windows PowerShell 5.1, PowerShell 7, Git Bash with its full path, WSL), the home folder. If the owner works in WSL, find where T3 runs the harnesses and explore that home.
- **T3 tools in this session**: `orchestrator_capabilities`, `delegate_task`, `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task`, `t3_project_create`, `t3_environment_links`. A feature that needs a missing tool is `skipped` or done by hand.
- **T3 version** from the app's metadata (Windows: Settings → Apps or the executable's version; macOS: the bundle's `Info.plist`; or the owner reads it in T3). `orchestrator_capabilities` does not report it.
- **Harnesses**: `orchestrator_capabilities` gives a short list of providers, models, and options (`search` finds more); no prices, login state, or version. Per harness record listed / enabled (as T3's settings show) / tested (after a real thread). CLIs on the path: `claude`, `codex`, `agy`, `pi`, `git`, `gh`, `npx`.
- **Effective global rule file per harness**:
  - Claude Code: `$CLAUDE_CONFIG_DIR/CLAUDE.md`, else `~/.claude/CLAUDE.md`.
  - Codex: in `$CODEX_HOME` (else `~/.codex`), `AGENTS.override.md` takes priority over `AGENTS.md`.
  - Pi: `$PI_CODING_AGENT_DIR/AGENTS.md`, else `~/.pi/agent/AGENTS.md`.
  - Antigravity: `~/.gemini/AGENTS.md` and `~/.gemini/GEMINI.md` (it reads both). T3 brings them into its own Antigravity profile at each session start; leave T3's folder alone.
  - A per-provider home path in T3's settings file overrides these.
- **Every path the install may take** (the rule files above, `~/.workflow-ird`, the skill destinations in 5.6): type (absent, file, symlink, junction, folder), link target (dangling included). Show which entries share one target.
- **Links**: macOS and Linux, yes. Windows: symbolic links need Developer Mode (`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock`, value `AllowDevelopmentWithoutDevLicense` = 1); directory junctions do not.
- **Skill packs present**: for each pack in `packs/`, the harness, the scope (user-wide or project), and the project path (`claude plugin list`, `codex plugin list`, `agy plugin list`, `pi list`, `~/.claude/skills/`, `~/.agents/skills/`).
- **Linked machines**: `t3_environment_links`, if available.

## 2. Probes (optional; ask first)

Probes open threads and spend quota. Ask: run them (recommended when `delegate_task` exists) or skip them (abilities stay `unknown`).
- **Abilities**: one thread per enabled harness, cheapest model, low effort, that actually uses each ability once: a web search, one page in a browser, one small PDF; and says whether it has T3 delegation and the secret card. A thread that merely runs proves login and delegation only. Record `yes`, `no`, `unknown`; an ability no harness has is `unavailable`.
- **Benchmarks**: read the benchmark source (default https://benchlm.ai), following the site's own links to its boards. Match each model id to a row; list ids that match nothing (such as `default`) and missing values; never guess. With no web access anywhere, say plainly that scores cannot be read on this machine.

## 3. Ask

1. **Reply language.** Recommended: the language the owner writes in.
2. **Orchestrator.** Recommend the strongest model (agentic and reasoning first, or the owner's experience) in a harness with T3's delegation tools. Options: that model, the next one or two, `none`. Recommend `none` with one model or no delegation tools.
3. **Fallback** (skip with `none`). Recommended: the next model in the same harness, which keeps the thread's context; otherwise another harness with a 16,000-token summary.
4. **Role table** for the roles in `constitution/routing.md`, one reason per row. Direct-work roles never use the orchestrator's model when another exists; researcher and operator only where their ability is `yes` or `unknown`; an `unavailable` ability leaves the role `blocked`; one reviewer per builder family, from another family; degraded forms from `constitution/rules.md` where needed.
5. **Own rows.** Recommended: none for now.
6. **Skill pack.** Show what Explore found. Recommend a pack already installed user-wide; else Addy Osmani's (most complete stage map, own Definition of Done, read command by command); then Superpowers, Matt Pocock, or `none`. Nothing is installed now.
7. **Context7 in new projects.** Recommended: on.
8. **"No code comments" project rule.** Recommended: on (the default).
9. **Monthly radar** (only if `schedule_task` and `list_scheduled_tasks` exist; else `skipped`). Recommended: on if the machine usually runs on the 1st. Ask the time and time zone.
10. **Where the clone lives.** Recommended: where it is. If it is `~/.workflow-ird`, settled.
11. **How `~/.workflow-ird` points to it** (not for clone-in-place). Recommended: symbolic link on macOS and Linux; junction on Windows.
12. **Rule-file delivery.** Link (updates arrive by themselves) or copy (works everywhere; updates re-copy). Recommended: link where links work; on Windows without Developer Mode, copy. Do not push Developer Mode.
13. **Each occupied rule path**, one decision per harness. Show `path → target`, grouped by shared target.
    - **Keep what you have; install nothing over it** (recommended). Offer to migrate later, one harness at a time.
    - **Migrate this harness**: show a diff between its current rules and the generated file. Its entry is moved aside (rule 1); other harnesses that share the same target keep their rules.
    - Separately, only if the owner asks: copy text out of a moved-aside file into `local/own-rules.md`. Warn that own rules reach every harness this workflow serves. The installer never does this on its own.
    - **Antigravity**: one decision for both `AGENTS.md` and `GEMINI.md`. If both exist and the owner migrates, `GEMINI.md` either stays (its rules still load) or is moved aside too.
14. **Other machines** (if linked). Recommended: run this file there later; each machine has its own profile and manifest.

## 4. Propose

One proposal; wait for explicit approval. List every path as a row: path, what is there now, what ours will be, the moved-aside name if any, the exact command and its shell, and how the state table undoes it. Also every skipped harness or feature with its reason, the full profile, and the diff for each migrated harness.

## 5. Apply

Start a run in the manifest (new install id `wi-<YYYYMMDD-HHMMSS>-<4 hex>`, status `applying`) before the first change. Then, path by path: write the row (intent), act, mark the row `placed`. On a failure, stop, offer resume or rollback, then offer step 8.

### 5.1 `~/.workflow-ird`
Clone-in-place: record it as the owner's clone (never removed). Otherwise create the approved link to the clone.

### 5.2 Local files
Create each only if absent, as UTF-8 without a byte-order mark: `local/profile.md` (from `templates/profile.md`), `local/inbox.md` (from `templates/inbox.md`), `local/model-scores.md` (the probe's scores in the shape of `reference/model-scores.example.md`, or a note that none were read). Never overwrite an existing local file.

### 5.3 Generate
Run `tools/generate-rules.sh` (see "Run the generator"). It writes `local/rules.generated.md` through a private temporary folder, checks it, and replaces the file only when every check passes; on any failure the last good file stays. Never edit the generated file by hand.

### 5.4 Global rule files
For each harness to install or migrate: write the row; if the path is occupied, move the entry aside (rule 1); create the parent folder if missing; then create ours: a link to `~/.workflow-ird/local/rules.generated.md`, or a copy written by rule 3. Record the link target or the copy's SHA-256.

### 5.5 Kept harnesses
Nothing is written. Their rows say `kept`; verification compares them with what Explore saw.

### 5.6 The `setup-project` skill
Destinations: Claude Code `~/.claude/skills/setup-project`, Codex `~/.agents/skills/setup-project`; for Antigravity and Pi, the user skills folder their documentation names, else `skipped`. Only where the destination is absent: create a directory link to `~/.workflow-ird/skills/setup-project`. An occupied destination is never moved aside; it is skipped and reported.

### 5.7 The radar (if on)
1. Use a T3 project rooted at the clone, or create one with `t3_project_create`; record created or reused in the manifest.
2. `list_scheduled_tasks` in that project: if a task titled `workflow-ird radar` exists, report it and ask; never start a second chain.
3. `schedule_task` with `title: "workflow-ird radar"`, the `projectId`, `schedule: {type: "once", runAt: <1st of next month, chosen time, ISO with time zone>}`, `bindToCurrentThread: false`, and the prompt: "Read `~/.workflow-ird/constitution/radar.md` and do what it says, starting with 'How it is scheduled'."
4. Record the task id and project id in the manifest's radar table.

### 5.8 Finish
Set the run to `applied`.

## 6. Verify

- **Rules loaded**, per harness that got a rule file. Send only this, in a fresh thread of that harness:
  > Without using any tool, answer from the instructions you already have: which language must you reply in, which model is the orchestrator, and which constitution version is loaded? If you have no such instructions, say "not loaded".

  With `delegate_task`, a new delegated thread (cheapest model, low effort). Without it, the owner opens a new thread in each harness, pastes the question, and pastes back the answer. Pass: matches the profile, no tool used. This thread does not count.
- **Every manifest path**: is it ours and unchanged? Each kept harness: does it still match Explore?
- **`setup-project`** visible in a fresh thread, or `skipped`. **Radar task** listed, or `skipped`.

Example of the smallest install: Windows, Pi only, no delegation tools, radar off, pack `none`. Orchestrator `none`; probes `skipped`; the owner pastes the question into one fresh Pi thread → `pass`; radar `skipped`; done.

## 7. Report

In the reply language: every path created (checked to exist), each check's result, what was skipped and why, what was not verified, the manifest path. Next step: with an orchestrator, "open a new thread on <model>"; with `none`, "just open a normal thread and work". End with **Decisions & assumptions**. Then step 8.

## 8. Feedback to upstream (optional)

Reached after step 7, and after a failed run, a rollback, an uninstall, a reconfigure, or an update. Offer it at most once per run: if the run's row already has a report value, skip this step.

1. **Offer**, in one sentence: "Shall I draft a short install report for the workflow-ird repository? You will see every word before anything is sent." On no: record `declined` and stop; never ask again in this run.
2. **Ask** one question: "What was confusing or went wrong, from your side?" (free text; may be skipped). Then one yes/no: "Include the model names and the orchestrator choice?" Default: no.
3. **Draft** from the manifest, the profile, and this thread, in English, keeping the owner's words as written. The fields, in this order (the same as `.github/ISSUE_TEMPLATE/install-report.md`):
   - **Result**: completed / failed at <step> / rolled back / uninstalled
   - **Mode**: install / reconfigure / update / uninstall / resume / rollback
   - **OS and version**; **Shell**; **T3 Code version**
   - **Harnesses**: each with listed / enabled / tested
   - **Workflow folder**: clone-in-place / symbolic link / junction
   - **Rule-file delivery**: per harness, link / copy / kept
   - **Occupied rule paths**: per harness, the entry type only (file / symbolic link / junction / dangling link; never a link target) and the choice (keep / move aside)
   - **Skill pack**; **Radar**: on / off / skipped
   - **Constitution version and repo commit** (`git -C <clone> rev-parse --short HEAD`, or `unknown`)
   - **Verify checks**: each pass / fail / skipped
   - **Failed or ambiguous steps**: the step and its error text
   - **In the owner's words**
   - **Models and orchestrator**: only if the owner said yes; otherwise `not included`
   - Last line: `Not included: user names, machine names, email addresses, tokens, the contents of rule files and own-rules.md, project names, thread links. Paths are relative to the home folder (~).`
4. **Scrub** the draft, error text included. Write every path under the home folder as `~/...`; in any other path, replace a user-name segment with `<user>`. Replace with `<removed>`: the user name, the machine name, the owner's git and GitHub names, every email address, anything that looks like a token or key, project names, thread links. Read the values to look for from `$env:USERNAME`, `$env:COMPUTERNAME`, `$env:USERPROFILE` (Windows) or `id -un`, `hostname`, `$HOME`; `git config user.name`, `git config user.email`; `gh api user --jq .login` if `gh` is logged in. Then search the draft for each value as a whole word, case-insensitively, and for `@` and `://`; a match outside the upstream URL is removed before the draft is shown. A short user name (such as two letters) can match ordinary words; check each match by eye.
5. **Show** the complete draft and wait. The owner may edit it; search an edited draft again and point out any match. Nothing is sent without the owner approving that exact text.
6. **Send** to the profile's "Upstream repository". In a fork, send to the original repository it was forked from (`git remote get-url upstream`, or `gh repo view <origin> --json parent`), never to the fork; if unclear, ask.
   - If `gh` is present and `gh auth status` succeeds, say plainly: "This creates a public issue in <owner/repo>, posted under your own GitHub account." On yes, write the approved text to `local/.install-report-<install id>.md` (UTF-8 without a byte-order mark), run `gh issue create --repo <owner/repo> --title "Install report: <OS>, <harnesses>, <result>" --body-file <that file>`, give the issue URL, and delete the file.
   - Otherwise, if `gh` fails, or if the owner prefers: give the title and the text ready to paste, and `https://github.com/<owner/repo>/issues/new?template=install-report.md`.
   - Never start a login and never ask for a token.
7. **Record** in the run's row of the manifest (if there is one), column Report: `sent <issue URL>`, `given as text`, or `declined`.

## Resume, rollback, uninstall

All three apply the state table to every manifest path, rule files and skill links first, `~/.workflow-ird` last.
- **Resume**: the Resume column, then finish the remaining steps of the run.
- **Rollback**: the Rollback column; mark the run `rolled-back`; then step 8.
- **Uninstall**: propose first. Then the Rollback column, plus: delete only the scheduled task ids recorded in the manifest's radar table (never by title); delete the T3 project only if the manifest says it was created, and only after asking. The `~/.workflow-ird` link is removed (link only); the clone and `local/` stay unless the owner makes deleting them a separate, explicit choice. Verify with a fresh thread per harness that the rules are no longer loaded, and that each restored entry has the type and target Explore saw. Mark the run `uninstalled`; then step 8, before deleting `local/` or the clone if the owner chose that.

## Reconfigure

1. Re-explore what may have changed; probes only if the owner agrees.
2. Ask only the questions whose answer may change.
3. Propose: the profile lines that change (as a diff), paths added or released, radar changes.
4. Start a new run (`applying`). Edit only the changed profile lines; never recreate the profile and never rewrite `local/inbox.md`, `local/model-scores.md`, or `local/own-rules.md`. New paths follow 5.4 to 5.7; released paths follow the state table's Rollback column. Regenerate (5.3); re-copy copies by rule 3.
5. Verify the harnesses whose rule file or always-on lines changed. Mark the run `applied`; add a line to the profile's change log; then step 8.

## Update after `git pull`

1. In the clone: pull (in a fork, merge upstream first; see `README.md`).
2. Read `CHANGELOG.md` from the profile's "Constitution version installed" to now; report the changes. Ask only a question the changelog adds.
3. Start a run with mode `update`, status `applying`, before the first change.
4. Regenerate (5.3). If it fails, the last good file stays; stop, report, and offer step 8.
5. Each copy-delivered rule file: rewrite it by rule 3 against the SHA-256 in the manifest, then record the new SHA-256. A copy that changed since install is left and reported. Each link: check its target.
6. Verify every harness with a rule file (section 6, first check).
7. Update "Constitution version installed" and the profile's change log; mark the run `applied`; then step 8.

## Command reference

Tested on Windows 11, Windows PowerShell 5.1, Git for Windows, with spaces in paths. The `sh` functions were tested in Git Bash on plain files; `ln -s` and the `sh` forms on macOS and Linux were not run.

### Locate Git Bash and run the generator
```powershell
# Windows PowerShell
$gitExec = git --exec-path
$bash = Join-Path (Resolve-Path -LiteralPath (Join-Path $gitExec '..\..\..')).Path 'bin\bash.exe'
if (-not (Test-Path -LiteralPath $bash)) { Write-Error "Git Bash not found at $bash" }
$wf = Join-Path $env:USERPROFILE '.workflow-ird'
& $bash (Join-Path $wf 'tools\generate-rules.sh') ($wf -replace '\\', '/')
if ($LASTEXITCODE -ne 0) { Write-Error 'generator failed; the last good file is still active' }
```
```sh
# macOS / Linux
sh "$HOME/.workflow-ird/tools/generate-rules.sh" "$HOME/.workflow-ird"
```
Pass Git Bash only a script path and plain arguments. Git Bash rewrites arguments starting with `/` when it calls Windows programs, and Windows PowerShell 5.1 mangles quotes inside a `-c` string.

### Path operations (Windows PowerShell)
`Test-Path` can report a dangling link as present or absent depending on the case; these functions list the parent folder instead.
```powershell
function Get-Entry([string]$p) {
  $e = Get-ChildItem -LiteralPath ([IO.Path]::GetDirectoryName($p)) -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -eq [IO.Path]::GetFileName($p) }
  if (-not $e) { return [pscustomobject]@{ Type = 'absent'; Target = ''; Hash = '' } }
  $type = if ($e.LinkType) { $e.LinkType } elseif ($e.PSIsContainer) { 'directory' } else { 'file' }
  $hash = try { (Get-FileHash -Algorithm SHA256 -LiteralPath $p -ErrorAction Stop).Hash } catch { '' }
  [pscustomobject]@{ Type = $type; Target = ($e.Target -join ''); Hash = $hash }
}
function Move-Entry([string]$from, [string]$to) {
  if ((Get-Entry $to).Type -ne 'absent') { throw "stop: $to already exists" }
  $e = Get-Item -LiteralPath $from -Force
  if ($e.PSIsContainer) { [IO.Directory]::Move($from, $to) } else { [IO.File]::Move($from, $to) }
}
function Remove-OurEntry([string]$p) {
  $e = Get-Item -LiteralPath $p -Force
  if ($e.PSIsContainer) { [IO.Directory]::Delete($p) } else { [IO.File]::Delete($p) }
}
function New-OurLink([string]$p, [string]$target, [switch]$Junction) {
  if ((Get-Entry $p).Type -ne 'absent') { throw "refusing: $p exists" }
  New-Item -ItemType Directory -Force -Path ([IO.Path]::GetDirectoryName($p)) | Out-Null
  if ($Junction) { cmd.exe /c mklink /J "$p" "$target" } else { cmd.exe /c mklink "$p" "$target" }
  if ($LASTEXITCODE -ne 0) { throw "mklink failed for $p" }
}
function Write-OurCopy([string]$p, [string]$src, [string]$expectedHash) {
  $now = Get-Entry $p
  if ($now.Type -ne 'absent' -and -not ($now.Type -eq 'file' -and $now.Hash -eq $expectedHash)) { throw "refusing: $p is not absent and not our unchanged copy" }
  $tmp = Join-Path ([IO.Path]::GetDirectoryName($p)) ('.' + [IO.Path]::GetFileName($p) + '.workflow-ird-' + [guid]::NewGuid().ToString('N').Substring(0, 8) + '.tmp')
  [IO.File]::Copy($src, $tmp, $false)
  $h = (Get-FileHash -Algorithm SHA256 -LiteralPath $tmp).Hash
  if ($h -ne (Get-FileHash -Algorithm SHA256 -LiteralPath $src).Hash) { [IO.File]::Delete($tmp); throw 'copy differs' }
  if ($now.Type -eq 'absent') { [IO.File]::Move($tmp, $p) } else { [IO.File]::Replace($tmp, $p, $null) }
  $h
}
```
`Remove-OurEntry` is called only on a path the state table found ours and unchanged. A directory symlink to a folder needs `mklink /D`; never use `Remove-Item -Recurse` on a link to a folder, and never `New-Item -ItemType SymbolicLink` in Windows PowerShell 5.1 (it asks for administrator rights).

### Path operations (sh)
```sh
sha256() {
  if command -v sha256sum >/dev/null 2>&1; then out=$(sha256sum -- "$1") || return 1
  else out=$(shasum -a 256 -- "$1") || return 1; fi
  printf '%s\n' "${out%% *}"
}
move_entry() {
  if [ -e "$2" ] || [ -L "$2" ]; then echo "stop: $2 already exists" >&2; return 1; fi
  mv -- "$1" "$2"
}
new_link() {
  if [ -e "$1" ] || [ -L "$1" ]; then echo "refusing: $1 exists" >&2; return 1; fi
  mkdir -p -- "$(dirname -- "$1")" && ln -s -- "$2" "$1"
}
write_copy() {
  src=$1; dst=$2; expected=$3
  if [ -L "$dst" ] || { [ -e "$dst" ] && [ ! -f "$dst" ]; }; then echo "refusing: $dst is a link or a folder" >&2; return 1; fi
  if [ -f "$dst" ]; then
    now=$(sha256 "$dst") || return 1
    [ "$now" = "$expected" ] || { echo "refusing: $dst changed since install" >&2; return 1; }
  fi
  tmp=$(mktemp "$(dirname -- "$dst")/.workflow-ird.XXXXXX") || return 1
  if cp -- "$src" "$tmp" && cmp -s -- "$src" "$tmp" && mv -f -- "$tmp" "$dst"; then return 0; fi
  rm -f -- "$tmp"; echo "copy failed: $dst" >&2; return 1
}
```
Remove our link with `rm -- "$path"` (no `-r`, no trailing slash), only after the state table found it ours and unchanged.

### Text as UTF-8 without a byte-order mark (Windows PowerShell 5.1)
`Out-File` and `>` write UTF-16LE with a byte-order mark there; `Set-Content` writes the ANSI code page.
```powershell
$path = Join-Path $env:USERPROFILE '.workflow-ird\local\inbox.md'
$text = [IO.File]::ReadAllText((Join-Path $env:USERPROFILE '.workflow-ird\templates\inbox.md'))
if ((Get-Entry $path).Type -eq 'absent') { [IO.File]::WriteAllText($path, $text, [Text.UTF8Encoding]::new($false)) }
```

## Platform notes

- On Windows, T3 copies Antigravity's rule files into its own profile at each session start: a change reaches Antigravity at its next session.
- A worker can start some harness logins, but they finish only when the owner approves in the browser on that machine. Check with a real thread afterwards; T3's provider list can be stale right after a login.
- T3 keeps provider settings in a JSON file in its user-data folder and reloads it while running. This installer only reads it.
- T3 has no monthly schedule; see `constitution/radar.md`.
