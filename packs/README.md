# Skill packs: the adapter contract

The constitution names six generic development stages (`constitution/routing.md`): **clarify, spec, plan, build, review, ship**. A skill pack is someone else's set of skills and commands for the same journey. An adapter is one file here that maps a pack onto those stages, so the orchestrator and `setup-project` can use any pack without the constitution naming one.

The profile names one pack (or `none`). `setup-project` reads that pack's adapter for every project; the user may pick another adapter for a single project.

## Adapters in this repo

| Adapter | Pack | Status |
|---|---|---|
| `addy-osmani.md` | Addy Osmani, agent-skills | read, not yet run |
| `superpowers.md` | Jesse Vincent (obra), Superpowers | untested |
| `matt-pocock.md` | Matt Pocock, skills | untested |

**Status words.** *untested*: written from the pack's public repository only. *read, not yet run*: the same, plus its commands were read against the stage map line by line. *run*: used on at least one real project from clarify to ship; the adapter names it. Change the status only with that evidence.

## Choosing none
No pack is installed. The Definition of Done comes from `skills/setup-project/templates/DEFINITION-OF-DONE.md`. Each stage runs on a plain prompt: the user starts it by naming it, and the orchestrator (with none, the thread itself) puts the stage's prompt into the brief.

| Stage | Plain prompt | Writes |
|---|---|---|
| clarify | "Ask me one question at a time until you can state the goal, the users, what is in and out of scope, and how we will know it works. Then play it back in five lines." | requirement notes (in the thread) |
| spec | "Write the spec from these notes: goal, users, behaviour with acceptance criteria, data, interfaces, constraints, out of scope, open questions." | `docs/PRD.md` |
| plan | "Split the spec into milestones and tasks that each fit one branch, one PR, and one worker. Every task gets an id `M<n>-T<nn>` and a 'done when' line." | `docs/TASKS.md` |
| build | "Do task `<id>` on its own branch: a failing test first, then the code, then the full test suite; report with evidence against its 'done when' line and `docs/DEFINITION-OF-DONE.md`." | code, one PR per task |
| review | "Review the milestone's merged work against the spec and the Definition of Done: correctness, tests, security, readability. List findings by severity with file and line." | findings |
| ship | "Check the Definition of Done for the milestone, write the release notes, tag the release." | release and tag |

## What every adapter must contain

1. **Status line** at the top, then **Source**: the repository URL, the release tag, the full commit hash read, and the date it was read. If a repository or command could not be confirmed, say so in place; never guess a name.
2. **What it is**: two or three lines, and its license.
3. **Install into a project**, per harness (the four T3 harnesses), with the project-scoped command first. Where only a user-wide install exists, say so, because it then affects every thread, not only the project. For every install method listed, name its update **and** removal command. Where an installer asks which skills to take, name the skills the proposal will choose. Say which revision to install: the release or commit the adapter was read at, unless a newer one has been compared with the stage map.
4. **Stage map**: a table of the six stages → the pack's skill or command → the file it writes → how that file fits the project structure (`docs/TASKS.md` is the one task list of record; the spec lives in `docs/`). A stage the pack has no command for says so and names what to do instead.
5. **Definition of Done source**: the path in the pack, or "none, use the template".
6. **Conflicts with the constitution** and how each resolves. The constitution wins. Check at least:
   - skills that spawn subagents or tell the agent to dispatch one (workers start no subagents; the worker reads the subagent's prompt or template and applies it itself, in sequence, or the orchestrator splits the parts into separate briefs). A harness parallel mode the orchestrator turns on in the brief is not a subagent the skill starts;
   - automatic modes that run several stages without the user starting each one (not used);
   - steps that commit or merge to `main` (never directly; one branch and one PR per task, or without a remote a recorded local merge, as `setup-project` says);
   - skills that trigger themselves on every request (screening comes first; say whether project scope contains this);
   - its own task or plan files versus `docs/TASKS.md`.
7. **Lines for the project `CLAUDE.md`**: the few lines `setup-project` adds so the pack's files land in the right place.
8. **Open checks**: what must be confirmed at the first real run.

## Adding an adapter
Copy the section list above, read the pack's actual repository, and mark the new file *untested*. An adapter is part of the shared repo: propose it upstream as a pull request.
