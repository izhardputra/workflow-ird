# Definition of Done

A standing bar every change clears before it counts as done. It is the same for every task; the task's own "done when" line in `docs/TASKS.md` is the other half. Both must hold.

Used when the chosen skill pack has no Definition of Done of its own, or no pack is chosen. `setup-project` tailors it once with the user: drop lines that cannot apply, fill in the real commands. After that it does not change per task.

## Correctness
- [ ] The task's "done when" line is met, shown with evidence (command output, screenshot, test name).
- [ ] The code was run and behaves as intended, not only compiled or type-checked.
- [ ] New behaviour is covered by tests that fail without the change and pass with it.
- [ ] The full test suite passes: `<test command>`.
- [ ] Error paths and edge cases are handled, not just the happy path.

## Quality
- [ ] Lint and format pass: `<lint command>`.
- [ ] The build passes: `<build command>`.
- [ ] Names say what things are; no duplicated logic was added.
- [ ] Tests sit where `CLAUDE.md` says tests for that file live.

## Safety
- [ ] No secret, token, or `.env` value is in the diff or the logs.
- [ ] Input from outside (users, files, network) is validated.
- [ ] Anything that cannot be undone (data migration, deletion, deploy) was confirmed by the user.

## Delivery
- [ ] One branch and one PR for this task; the PR title starts with the task id.
- [ ] The PR body says what changed, what is deliberately unchanged, and the validation with test counts.
- [ ] `docs/` is updated where the change touches it (`STRUCTURE.md`, `ARCHITECTURE.md`, `API.md`, ...).
- [ ] The task line in `docs/TASKS.md` is marked with the PR number.
- [ ] What was not verified is said plainly.
