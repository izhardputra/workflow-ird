# Adapter: Addy Osmani, agent-skills

**Status: read, not yet run.** Every command below was read in the repository; none has been run under this workflow.

**Source**: https://github.com/addyosmani/agent-skills · release `0.6.19` (published 2026-12-03) · commit `57d90c8b288b6d87787e6451f24af6e095ef4488` · read 2026-12-06. Files read: `README.md`, `.claude/commands/{spec,plan,build,test,review,ship}.md`, `.claude-plugin/plugin.json`, `docs/codex-setup.md`, `docs/antigravity-setup.md`, `references/definition-of-done.md`, `skills/interview-me/SKILL.md`.

## What it is
26 skills (25 lifecycle skills and the meta-skill `using-agent-skills`), 10 slash commands for Claude Code, 5 reviewer personas in `agents/`, and checklists in `references/`. The skills are plain Markdown and work in every harness; the slash commands are Claude Code's only. License: MIT.

## Install into a project

Revision: install release `0.6.19` (commit above), the one this adapter was read at. For a newer release, first compare its commands and output files with the stage map below.

| Harness | Install (project-scoped first) | Scope | Update | Remove |
|---|---|---|---|---|
| Claude Code | In the project folder: `claude plugin marketplace add https://github.com/addyosmani/agent-skills.git`, then `claude plugin install agent-skills@addy-agent-skills --scope project`. (`--scope project` is Claude Code's own flag, confirmed in its CLI help; not yet run with this pack. The marketplace is added by HTTPS because its SSH clone fails without GitHub SSH keys.) Inside a session the README's form is `/plugin marketplace add addyosmani/agent-skills` and `/plugin install agent-skills@addy-agent-skills`, which installs user-wide unless a scope is chosen. | project | `claude plugin update agent-skills` | `claude plugin uninstall agent-skills --scope project` |
| Codex | `codex plugin marketplace add addyosmani/agent-skills`, then `codex plugin add agent-skills@agent-skills` (Codex CLI 0.122 or later). Start a new session afterwards. | user-wide only: `codex plugin add` has no scope option | re-run the install | `codex plugin remove agent-skills` |
| Antigravity | `agy plugin install https://github.com/addyosmani/agent-skills.git`. Lands in `~/.gemini/config/plugins/agent-skills/`. | user-wide only | re-run the install | Antigravity's plugin removal (command name not confirmed in the pack's docs) |
| Pi, or any harness through the skills CLI | In the project folder: `npx skills add addyosmani/agent-skills` (the open skills CLI, github.com/vercel-labs/skills, read at commit `71e158fd4abf3aa2f1c9d51d06e83d74a1cfa862`; it installs into the project by default and records the install in `skills-lock.json`; `-g` would make it user-wide). Whether the CLI lists Pi as a target was not confirmed. | project | `npx skills update` | `npx skills remove <skill names>` |

A user-wide install makes the skills available in every thread, not only in projects; say so in the proposal and record it in the project's `docs/WORKFLOW.md`.

The pack warns: do not copy its own root `AGENTS.md` or `CLAUDE.md` into a project or global config; they are for contributors to the pack.

## Stage map

Claude Code uses the slash commands. Codex calls the skill with `@<skill>`. Antigravity calls `/agent-skills:<skill>` (its docs say the short wrappers do not show up in affected releases).

| Stage | Claude Code | Codex / Antigravity skill | Writes | Fit with the project |
|---|---|---|---|---|
| clarify | skill `interview-me` (no slash command; or `idea-refine` for a vague idea) | `interview-me` | requirement notes in the chat | the orchestrator runs it as a conversation |
| spec | `/spec` | `spec-driven-development` | `SPEC.md` at the project root, or a delta spec `SPEC-<change>.md` | the workflow's spec is `docs/PRD.md`; see the `CLAUDE.md` lines below |
| plan | `/plan` | `planning-and-task-breakdown` | `tasks/plan.md` and `tasks/todo.md` | `docs/TASKS.md` stays the list of record; see below |
| build | `/build` (one task, then stop) and `/test` | `incremental-implementation` with `test-driven-development` | code, one commit per task | one branch and PR per task, as `CLAUDE.md` says |
| review | `/agent-skills:review` (the short `/review` clashes with a built-in) | `code-review-and-quality` | findings: Critical, Required, Optional, Nit | run by the reviewer role, other family |
| ship | `/ship` | `shipping-and-launch` | go / no-go with a rollback plan | then the release tag |

Optional, any stage: `/constraints` (`constraint-driven-development`) sets a quality bar in `CONSTRAINTS.md`; `/code-simplify`, `/webperf`, `/a11y`.

## Definition of Done source
`references/definition-of-done.md` (copies sit in `skills/*/references/shared/`). `setup-project` copies it to `docs/DEFINITION-OF-DONE.md` and tailors it once.

## Conflicts with the constitution
- **`/build auto`** plans and builds every task after one approval. Not used: the user starts each stage.
- **`/ship` spawns three subagents** (code reviewer, security auditor, test engineer). A worker starts no subagents: the worker reads each persona's file in `agents/` (`code-reviewer.md`, `security-auditor.md`, `test-engineer.md`) and applies it itself, one after another (the command describes this sequential form for harnesses without an agent tool); or the orchestrator sends three separate briefs and merges the reports.
- **`/build` commits after each task**, on whatever branch is checked out. The brief must name the task branch; nothing is committed to `main`.
- **Spec and plan files** differ from the project structure (`SPEC.md`, `tasks/`). `/plan` says that when the project's agent rules name an issue tracker, it creates one item per task and keeps its own list as an index. Whether naming `docs/TASKS.md` as that tracker works is an open check.
- **Skills trigger themselves** by task (for example API design). With a project-scope install in Claude Code this stays inside the project; with Codex and Antigravity it is user-wide.

## Lines for the project `CLAUDE.md`
- Skill pack: Addy Osmani agent-skills `<release>`, stages mapped in `docs/WORKFLOW.md`.
- Spec: write it to `docs/PRD.md`, not `SPEC.md` at the root.
- Tasks: `docs/TASKS.md` is the issue tracker for `/plan`; one line per task with its `M<n>-T<nn>` id. `tasks/plan.md` may hold the reasoning.
- `/build auto` is not used. Each `/build` runs on the task's own branch.

## Open checks
- Whether `/spec` and `/plan` follow the redirects above, or still write `SPEC.md` and `tasks/`. If they do not, keep their files and copy the task lines into `docs/TASKS.md`; record the choice in `docs/WORKFLOW.md`. Note that `/build auto` looks for the spec at `SPEC.md`, `docs/SPEC.md`, or `spec/`, not at `docs/PRD.md`.
- Whether a project-scope Claude Code plugin install works from a worker thread without a prompt.
- Pi support.
