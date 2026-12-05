# <Project name>

<One sentence: what this project is for.>

Stack: <language, toolchain>. Test: `<command>`. Lint: `<command>`. Build: `<command>`.

## Where things are
- Structure: `docs/STRUCTURE.md`. Workflow: `docs/WORKFLOW.md`. Tasks: `docs/TASKS.md`. Done: `docs/DEFINITION-OF-DONE.md`.
- Process files go in `.work/`. Runtime data goes in `var/`. Neither is committed.
- Never read or print the values in `.env`.

## Rules

### No code comments
Do not write comments in code you change, doc comments included (<`///` | docstrings | JSDoc>). Agents read the source; names, types, and tests carry the meaning. The reason for a change goes in the commit and the PR.
- Applies to source code and scripts. Does not apply to Markdown or prompts.
- Keep lint and type directives, generated-file banners, legal notices, and text a tool reads at runtime (CLI help, API descriptions).
- Delete an existing comment only inside a function you are already changing, and only once a test or a name carries what it said. Do not open a file to strip comments.

### Test files
<The concrete convention for this language, e.g. "Unit tests in a `#[cfg(test)]` module in the same file; integration tests in `tests/`.">
One predictable place per source file, so any agent finds the tests without searching. New tests go there; create the file if missing. No split or shortened names. Rename a mismatched test file only when you are already editing it.

### No PR without a task
Every PR (without a remote: every task merge) maps to one line in `docs/TASKS.md`, so the problem is written down before the fix. An unplanned fix gets its task line first. Does not apply to the first scaffold commit.

### Git
- Never commit to `main` after the first scaffold commit. One branch per task: `feat/<task-id>-<slug>` or `fix/<task-id>-<slug>`.
- <With a remote:> One PR per task; title starts with the task id. Body: what changed, what is deliberately unchanged, validation with test counts.
- <Without a remote:> Merge the task branch locally; the merge commit message starts with the task id and holds the PR body plus the review note.
- Merge commit; delete the branch after merge. Releases are tagged.

### Done
A task is done when its "done when" line is met and `docs/DEFINITION-OF-DONE.md` is satisfied. No "done" without evidence; say what was not verified.

### Skill pack
<Pack name, release. The lines the pack's adapter asks for, e.g. where its spec and plan files go.>

### Library docs
Check current docs through Context7 before using an API you are not certain about.
