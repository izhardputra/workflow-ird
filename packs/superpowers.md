# Adapter: Superpowers (Jesse Vincent, obra)

**Status: untested.** Written from the public repository only; nothing here has been run under this workflow.

**Source**: https://github.com/obra/superpowers · release `v7.0.2` (published 2026-11-03) · commit `22f0b463e7a5e579904dd6211a520321035526f7` (the head of `main` on the day read) · read 2026-12-06. Files read: `README.md`, `skills/requesting-code-review/code-reviewer.md` (name only), and the `SKILL.md` files of `brainstorming`, `writing-plans`, `subagent-driven-development`, `requesting-code-review`, `finishing-a-development-branch`, `verification-before-completion`; the full file list of the repository.

## What it is
A development method built from 15 skills that trigger themselves, plus a session-start hook that makes the agent load `using-superpowers` first. It has no slash commands of its own: the stages start when the agent recognises the situation, or when you name the skill. License: MIT.

## Install into a project

Revision: install release `v7.0.2` (commit above), the one this adapter was read at. For a newer release, first compare its skills and output files with the stage map below.

| Harness | Install (project-scoped first) | Scope | Update | Remove |
|---|---|---|---|---|
| Pi | In the project folder: `pi install git:github.com/obra/superpowers -l` (`-l`/`--local` writes to the project's `.pi/settings.json`; Pi's flag, confirmed in its CLI help, not yet run with this pack). Check with `pi list`. Adds an extension that injects the `using-superpowers` bootstrap at session start and after compaction. | project | `pi update` | `pi remove git:github.com/obra/superpowers -l` |
| Claude Code | In the project folder: `claude plugin install superpowers@claude-plugins-official --scope project` (official marketplace; `--scope project` is Claude Code's flag, not yet tried with this pack). Alternative marketplace: `claude plugin marketplace add obra/superpowers-marketplace`, then `claude plugin install superpowers@superpowers-marketplace --scope project`. | project | `claude plugin update superpowers` | `claude plugin uninstall superpowers --scope project` |
| Codex | In the Codex CLI: `/plugins`, search "superpowers", "Install Plugin" (official Codex marketplace). | user-wide only | automatic or via `/plugins` | `codex plugin remove superpowers` (plugin name as `codex plugin list` shows it) |
| Antigravity | `agy plugin install https://github.com/obra/superpowers`. | user-wide only | reinstall with the same command | Antigravity's plugin removal (command name not confirmed in the pack's README) |

**Warning on scope.** The pack is designed to act in every session ("mandatory workflows, not suggestions"). Installed user-wide, `brainstorming` fires "before any creative work ... in software or out of it". That competes with the orchestrator's screening and with small work done in other threads. Prefer a project-scope install where the harness allows it, and say so plainly in the proposal where it does not.

## Stage map
You start a stage by naming the skill ("use brainstorming", "use writing-plans").

| Stage | Skill | Writes | Fit with the project |
|---|---|---|---|
| clarify | `brainstorming` (first part: questions, then plays back its understanding) | chat | the orchestrator runs it as a conversation |
| spec | `brainstorming` (second part: the design document) | `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, committed | link it from `docs/PRD.md`, or keep it as the spec and say so in `docs/WORKFLOW.md` |
| plan | `writing-plans` | `docs/superpowers/plans/YYYY-MM-DD-<feature>.md`, tasks of 2 to 5 minutes | copy the tasks into `docs/TASKS.md` as `M<n>-T<nn>` lines; the plan file keeps the detail |
| build | `executing-plans` (inline, one review at the end) or `subagent-driven-development` (a subagent per task); `test-driven-development` and `using-git-worktrees` along the way | code, commits per task | see conflicts: under this workflow use `executing-plans` inside a worker |
| review | `requesting-code-review` (and `receiving-code-review` for the answers) | findings by severity | run by the reviewer role, other family; the reviewing worker applies the template itself (see conflicts) |
| ship | `finishing-a-development-branch` (offers: merge locally, push and open a PR, keep, discard) | a PR or a merge | always the PR option; the release tag follows `CLAUDE.md` |

`verification-before-completion` applies at every stage and matches the constitution's "no done without evidence".

## Definition of Done source
None in the pack as a checklist. Use `skills/setup-project/templates/DEFINITION-OF-DONE.md`.

## Conflicts with the constitution
- **`subagent-driven-development` and `dispatching-parallel-agents` spawn subagents.** A worker starts no subagents. Inside a worker, use `executing-plans`; or the orchestrator itself sends one brief per task, which gives the same "fresh agent per task" without a second layer.
- **`requesting-code-review` tells the agent to dispatch a reviewer subagent** filled from its template `skills/requesting-code-review/code-reviewer.md`. A worker starts no subagents: the reviewing worker reads that template, fills it with the diff range and the plan or requirements, and applies it itself.
- **`finishing-a-development-branch` offers to merge into the base branch locally.** Never: choose "push and create a Pull Request", one PR per task, merge commit.
- **Autonomous runs.** The README says agents may "work autonomously for a couple hours" after "go". Allowed only inside the build stage the user started, for the tasks of one milestone; it stops at a task that fails twice or needs a decision.
- **Self-triggering in every session**: see the warning on scope above.
- **Worktrees**: `using-git-worktrees` creates its own checkout. Under T3, a worker that needs its own checkout gets it from `delegate_task` with worktree isolation; tell the worker to skip the skill's own worktree step when T3 already gave it one.

## Lines for the project `CLAUDE.md`
- Skill pack: Superpowers `<release>`, stages mapped in `docs/WORKFLOW.md`.
- Specs and plans may stay in `docs/superpowers/`; every task also gets its line in `docs/TASKS.md` before its PR.
- Build inside a worker with `executing-plans`, not `subagent-driven-development`.
- Finishing a branch: always push and open a PR; never merge locally. (With no remote, `setup-project`'s recorded local merge applies instead.)
- Code review: apply `requesting-code-review`'s reviewer template yourself; do not dispatch a subagent.

## Open checks
- Whether a project-scope install in Claude Code keeps `brainstorming` from firing in non-project threads.
- Whether the session-start hook conflicts with the generated global rules (order of loading, length).
- How to keep Codex and Antigravity from loading it everywhere, given user-wide installs.
- Whether `pi install -l` keeps the bootstrap extension inside the project.
- The exact removal command for Antigravity plugins.
