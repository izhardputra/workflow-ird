# Changelog

The constitution's version is the line `Constitution version:` in `constitution/rules.md`. It follows semantic versioning:
- **major**: a rule is removed or changes meaning; owners should read the change before updating.
- **minor**: a rule, a role, a profile field, or a setup question is added.
- **patch**: wording, a reference file, an adapter, or a fix that changes no rule.

Each entry says whether `SETUP.md` "Update" must ask a new question, and whether the generated rules file's format changed.

## 1.0.0 (2026-12-06)

First public version.

- Constitution: `constitution/rules.md`, `constitution/routing.md`, `constitution/radar.md`, and the `setup-project` skill. No model or vendor is named as a requirement; every rule has a form for the smallest setup (one harness, one machine, one model).
- Choices made at install time and stored per machine in `local/profile.md`: reply language, orchestrator and its fallback, role table, skill pack, Context7, the "no code comments" project rule, the monthly radar.
- Installer: `SETUP.md` (install, resume and rollback, reconfigure, update, uninstall). It inventories read-only, asks before probes that spend quota, and keeps existing rule files by default. A migrated entry is renamed in place to `<name>.before-workflow-ird`, never copied over or deleted. Each path is recorded in `local/install-manifest.md` (template in `templates/`) before it is touched, and resume, rollback, and uninstall act on each path's current state, so they are safe to run again after an interruption. Copies are written by temporary file and rename, only over an absent path or our own unchanged copy.
- Generator: `tools/generate-rules.sh` builds `local/rules.generated.md` in a private temporary folder, checks it, and replaces the active file only when every check passes and the destination is absent or a regular file.
- Skill pack adapters: Addy Osmani agent-skills (read, not yet run), Superpowers (untested), Matt Pocock skills (untested).
- Reference: `reference/t3-capabilities.md`, `reference/model-scores.example.md` (a dated example only).
- New question on update: none (first version). Generated file format: first version.
