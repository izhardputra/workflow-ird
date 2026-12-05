# Adapter: Matt Pocock, skills

**Status: untested.** Written from the public repository only; nothing here has been run under this workflow.

**Source**: https://github.com/mattpocock/skills (confirmed to exist and public, MIT, described as "Skills for Real Engineers. Straight from my .agents directory.") · latest release `v1.3.2` (published 2026-10-29) · read at commit `f72828b1963140a33111a18bb3c4c64ebac305bc` (head of `main`, 2026-12-05), which is newer than the release · read 2026-12-06. Files read: `README.md`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and the `SKILL.md` of `to-spec`, `to-tickets`, `implement`, `code-review`, `pr`, `setup-matt-pocock-skills`, `grill-with-docs`; the full file list.

## What it is
Small, composable skills in four folders: `engineering/`, `productivity/`, `misc/`, `in-progress/`. User-invoked skills (you type `/<name>`) orchestrate; model-invoked skills hold the discipline and may also fire by themselves. The author's stance is that these skills should not "own the process", which suits a workflow that already has one. License: MIT.

## Install into a project

Revision: the latest release is `v1.3.2`, but this adapter was read at commit `f72828b1…` on `main`. Recommend that commit for the skills CLI (it can pin a Git commit through `skills-lock.json`); plugin installs follow the marketplace's version, so compare its skill list and output files with the stage map below before offering it.

**Skills to take.** The plugin manifest (`.claude-plugin/plugin.json`) ships the 20 `engineering/` and 7 `productivity/` skills, and not `in-progress/` or `misc/`. The skills CLI asks which skills to install: the proposal names them. Recommended set, matching the stage map: `setup-matt-pocock-skills`, `grill-with-docs`, `grilling`, `domain-modeling`, `to-spec`, `to-tickets`, `implement`, `tdd`, `code-review`, `pr`, `codebase-design`, `diagnosing-bugs`, `grill-me`. Never `in-progress/` skills (the author's unfinished work).

| Harness | Install (project-scoped first) | Scope | Update | Remove |
|---|---|---|---|---|
| Pi, or any harness through the skills CLI | In the project folder: `npx skills@latest add mattpocock/skills -a pi --skill <name>` once per chosen skill (`-a` names the harness; the README lists `pi` as a value). The skills CLI (github.com/vercel-labs/skills, read at commit `71e158fd4abf3aa2f1c9d51d06e83d74a1cfa862`) installs into the project by default and records it in `skills-lock.json`; `-g` would make it user-wide. Copies editable files. | project | `npx skills@latest update` | `npx skills@latest remove <name> ...` |
| Claude Code | In the project folder: `claude plugin install mattpocock-skills@claude-plugins-official --scope project` (`--scope project` is Claude Code's flag; not tried with this pack). The pack also ships its own marketplace, `mattpocock`. Takes the whole plugin set above. | project | updates itself by default; `claude plugin update mattpocock-skills` | `claude plugin uninstall mattpocock-skills --scope project` |
| Codex | `codex plugin marketplace add mattpocock/skills`, then `codex plugin add mattpocock-skills@mattpocock`. Updates itself at startup. Takes the whole plugin set. | user-wide only | automatic | `codex plugin remove mattpocock-skills` |
| Antigravity | No Antigravity section in the README. Whether the skills CLI supports it as a target was not confirmed. | unconfirmed | n/a | n/a |

The README warns: pick one install method per harness; a plugin plus the skills CLI gives every skill twice.

Then run **`/setup-matt-pocock-skills`** once per project. It asks for the issue tracker (GitHub, GitLab, local Markdown under `.scratch/`, or "anything else you describe"), the triage labels, and where domain docs go, and records them in `docs/agents/`.

## Stage map

| Stage | Skill | Writes | Fit with the project |
|---|---|---|---|
| clarify | `/grill-with-docs` (or `/grill-me` for non-code) | `GLOSSARY.md`, ADRs under `docs/adr/` | the orchestrator runs the interview as a conversation; a worker writes the docs |
| spec | `/to-spec` | a spec published to the issue tracker, label `ready-for-agent` | with the tracker set to `docs/TASKS.md` plus `docs/specs/`, the spec lands in `docs/specs/NNN-slug.md` (open check) |
| plan | `/to-tickets` (or `/wayfinder` for work larger than one session) | tickets with blocking edges, in the tracker | ticket lines in `docs/TASKS.md` as `M<n>-T<nn>` |
| build | `/implement` (drives `/tdd`, ends with `/code-review`) | code, committed "to the current branch" | the brief names the task branch; one PR per task |
| review | `/code-review` (two axes: standards and spec) | findings | run by the reviewer role, other family |
| ship | none in the pack. `/pr` shapes the PR body. | PR | the release and its tag follow `CLAUDE.md`; a worker does it after the user confirms |

## Definition of Done source
None in the pack. Use `skills/setup-project/templates/DEFINITION-OF-DONE.md`.

## Conflicts with the constitution
- **`/code-review` runs its two axes "as parallel sub-agents"**, and `/implement-spec` and `/research` run subagents too. A worker starts no subagents: inside a worker, read the skill's instructions for each axis and apply them yourself, one after the other; for `/implement-spec`, the orchestrator sends one brief per ticket instead; `/research` is not used inside a worker.
- **`/setup-matt-pocock-skills` edits `AGENTS.md` and `CLAUDE.md`** (an `## Agent skills` section). Here `AGENTS.md` only points to `CLAUDE.md`: let it write to `CLAUDE.md` only, and keep the contract within 400 words.
- **The issue tracker** defaults to GitHub issues. This workflow keeps tasks in `docs/TASKS.md`; choose "anything else you describe" and describe that file.
- **`/implement` commits to the current branch.** The brief names the task branch; never `main`.
- **`in-progress/` skills** are the author's unfinished work; the plugin leaves them out, and a skills-CLI install must not choose them.

## Lines for the project `CLAUDE.md`
- Skill pack: Matt Pocock skills `<release or commit>`, stages mapped in `docs/WORKFLOW.md`.
- Issue tracker for the pack's skills: `docs/TASKS.md` (one line per ticket, `M<n>-T<nn>`), specs in `docs/specs/`.
- `/implement` runs on the task's own branch. Review axes run in sequence inside a worker.

## Open checks
- Whether `/to-spec` and `/to-tickets` follow a tracker described as `docs/TASKS.md`.
- Antigravity support.
- Whether `claude-plugins-official` carries the same version as the repository's own marketplace.
