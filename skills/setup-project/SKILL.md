---
name: setup-project
description: "Set up a software-development project to the workflow's conventions: folder structure, agent contract (CLAUDE.md), task list, git and PR flow, Definition of Done, the skill pack named in the profile, and Context7 if the profile turns it on. Run once on a new project, or on an existing project whose structure differs."
disable-model-invocation: true
---

# setup-project

Part of the constitution (version 1.0.0): changed only upstream. The choices it reads come from `~/.workflow-ird/local/profile.md`.

The one global skill of this workflow. Everything else a project needs is installed inside the project by this skill.

Prompt-driven, not a script: explore, ask, propose, wait for approval, write, verify.
Software-development projects only. Daily and office work gets no project setup.

## 1. Explore (read-only)

Read what exists; assume nothing.

- The profile: skill pack, Context7 (on/off), "no code comments" (on/off). The pack's adapter in `~/.workflow-ird/packs/`.
- Is the folder empty? Is it a git repo? `git remote -v`, branches, tags, uncommitted changes.
- Language and toolchain (`Cargo.toml`, `package.json`, `pyproject.toml`, ...), test runner, linter, formatter.
- `CLAUDE.md`, `AGENTS.md`, `docs/`, `.claude/`, `.agents/`, any MCP config, CI files.
- Where tests live now and how they are named.
- Prior output of this skill (`docs/WORKFLOW.md` carrying a `setup-project` line). If present, this is a re-run: change only what the user asks.

Classify the project: **new** (empty or nearly empty) or **existing** (has code).

## 2. Ask

One question per message, the recommended answer first with its reason, so the user can accept it in a word. Skip any question the exploration or the profile already settled.

1. Project name and its purpose in one sentence.
2. Language and toolchain (new projects only, when not detected).
3. Remote: create a **private** GitHub repo (recommended: a project is private until you decide otherwise), keep the existing remote as it is (public or private), or none. All three are valid.
4. Skill pack: the one in the profile (recommended), another adapter in `packs/`, or none for this project. Revision: recommend the release or commit the adapter was read at. To offer a newer one, first compare its commands and output files with the adapter's stage map and list every difference.
5. Tickets: `docs/TASKS.md` only (recommended: one list, in the repo, readable by every harness), or a GitHub issue per task as well.
6. Existing projects only: add what is missing and move nothing (recommended), or migrate to the target structure.

## 3. Propose

Write one change proposal before touching anything: every file to create, move, or change; every command that changes state (git init, repo creation, installs); how to undo. Wait for approval. Reading needs no approval.

## 4. Write

### Structure

```
<project>/
  CLAUDE.md            agent contract, 400 words at most
  AGENTS.md            new: one line pointing to CLAUDE.md; existing: content kept, pointer added
  .env  .env.example   .env is never committed
  docs/
    PRD.md  ARCHITECTURE.md  SCHEMA.md  API.md
    STRUCTURE.md       annotated tree, kept current
    WORKFLOW.md        how work moves here: stages, git, pack, what this skill installed
    TASKS.md           tasks by milestone, each with "done when"
    DEFINITION-OF-DONE.md
    specs/NNN-slug.md
  <package>/           source, laid out as the language expects
  tests/               where the language's convention puts them
  deploy/  scripts/
  var/                 runtime data, git-ignored
  .work/               agent process files, git-ignored
  .claude/  .agents/   project skills, commands, agents (as the pack installs them)
```

Create only the docs that have content to hold. An empty `SCHEMA.md` or `API.md` is noise; add them when the project grows one. `CLAUDE.md`, `AGENTS.md`, `docs/STRUCTURE.md`, `docs/WORKFLOW.md`, `docs/TASKS.md`, and `docs/DEFINITION-OF-DONE.md` are always created.

The contract file is named `CLAUDE.md` because one harness reads only that name; `AGENTS.md` points the others to it, so there is one contract, not two that drift apart.

### CLAUDE.md and AGENTS.md

Fill `templates/CLAUDE.md`. Replace every `<...>` with the project's facts (in the Git section, keep the line for "with a remote" or "without a remote" and drop the other), including the concrete test-file convention for its language. Drop the "No code comments" section if the profile turns that rule off, and the "Library docs" section if Context7 is off. Add the lines the pack's adapter asks for. Keep it within 400 words; detail belongs in `docs/`.

A new `AGENTS.md` is `templates/AGENTS.md` unchanged: one line pointing to `CLAUDE.md`. An existing `AGENTS.md` keeps its content; add that line at the top if it is missing, and show the diff in the proposal.

If a `CLAUDE.md` already exists, merge: keep the user's content, add the missing sections, and show the diff in the proposal. Never replace it.

### Task list

`docs/TASKS.md` from `templates/TASKS.md`. Task ids are `M<milestone>-T<number>` (`M1-T03`). Every task has a "done when" line. It is the one task list of record: if the pack writes its own plan file, the adapter says how the two are kept in step.

### Git

- `git init` with `main` as the default branch; the first commit holds the scaffold only.
- `.gitignore`: `.env`, `var/`, `.work/`, plus the language's usual entries.
- `main` is never committed to directly after the first scaffold commit.
- One branch per task: `feat/<task-id>-<slug>` or `fix/<task-id>-<slug>`.
- **With a remote**: one PR per task. Title starts with the task id. Body: what changed, what is deliberately unchanged, validation with test counts.
- **Without a remote**: the task branch is merged locally into `main` with a merge commit whose message starts with the task id and holds what a PR body would, plus the review note (who reviewed, which form, findings). That message stands in for the PR.
- Merge with a merge commit. **Delete the branch after merge**: stale branches hide which work is still open.
- **Tag every release** (`v0.1.0`, ...), so any shipped state can be found again.
- If the user chose issues: one issue per task, label `ready-for-agent`, PR body carries `Closes #n`.

### Definition of Done

Take the checklist the pack's adapter names as its Definition of Done source; with no pack, or a pack without one, use `templates/DEFINITION-OF-DONE.md`. Write it to `docs/DEFINITION-OF-DONE.md` and tailor it once, with the user: drop the lines that cannot apply to this project (no database, no public API, ...), name the real commands for test, lint, and build. After that it does not change per task.

### Skill pack (when chosen)

Follow the adapter's "Install into a project" section.
- Install the revision chosen in question 4, fetched from the pack's repository. Do not use an old local copy.
- Install at project scope where the harness allows it; where it does not, say so in the proposal and record the user-wide install in `docs/WORKFLOW.md`.
- Record the pack, release, and commit in `docs/WORKFLOW.md`, with the stage map from the adapter.
- Do not edit the pack's files. Project-specific rules go in `CLAUDE.md`.

### Context7 (when the profile turns it on)

Add the Context7 MCP server to the project's own MCP config, not the global one. Keep the "Library docs" line in `CLAUDE.md`. If it needs an API key, it goes through T3's secret card and into `.env`, never into a committed file.

## 5. Existing projects

- Nothing is moved or renamed without being listed in the proposal.
- Moves use `git mv`. The restructure is its own commit, with no content changes mixed in.
- Run the test suite before and after. A restructure that changes a test result is not done.
- Rename a mismatched test file only when the user chose "migrate".
- Do not strip comments from existing code as part of setup.

## 6. Verify and report

- The tree matches `docs/STRUCTURE.md`.
- `git status` is clean.
- Remote: if a private repo was chosen, `gh repo view --json visibility` says `PRIVATE` (else `fail`). If an existing remote was kept, report its visibility (no pass or fail). With no remote, `skipped`.
- The build and the tests run, or the report says plainly that there is nothing to run yet.
- A fresh agent session in the folder lists the pack's skills and, if on, the Context7 server.

Report: what was created, what was moved, what was skipped and why, and the next command for the user (normally the pack's command for the clarify or spec stage, from the adapter).

## Open checks

- How each harness picks up project-level skills and a project-level MCP config. The adapters record what is known per pack.
- Whether Context7 needs an API key and what its free tier allows.
