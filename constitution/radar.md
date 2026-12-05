# Monthly radar

Constitution version: 1.0.1

Optional. The profile says whether it is on, when it runs, and on which machine. It works on one machine; steps about a second machine apply only when the profile lists one.

## How it is scheduled
T3 schedules are one-off, daily, or every N milliseconds; there is no "first of the month". The radar is therefore a **chain** of one-off tasks titled `workflow-ird radar`. The task waiting in the chain is recorded in `local/install-manifest.md` ("Radar"): its task id and T3 project id. Each run, before anything else:
1. Check that `list_scheduled_tasks` and `schedule_task` are available in this session. If not, say so in the report and stop the chain there: the owner reschedules with `SETUP.md` "Reconfigure".
2. List the scheduled tasks in the manifest's radar project. If a pending task other than this run is titled `workflow-ird radar`, schedule nothing and report its id: the owner decides which one stays.
3. Otherwise create the successor with `schedule_task`: title `workflow-ird radar`, the manifest's project id, schedule `{type: "once", runAt: <1st of next month, the profile's time and time zone>}`, `bindToCurrentThread: false` (a new thread per run), and this same prompt.
4. Replace the manifest's radar row with the successor's task id, project id, and run time. This bookkeeping row is the one edit the radar makes without approval.

Never delete a scheduled task this run did not create; uninstall deletes only the id in the manifest. If a run fails before step 3, the chain stops silently, so a missing radar report means: check T3's scheduled-task list. `SETUP.md` creates the first run.

## Prompt

You are running the monthly radar for this machine's workflow (`~/.workflow-ird`). First do "How it is scheduled" in `constitution/radar.md`. Then this prompt, in two parts: **checking** writes nothing; **proposals** change local files only, and only after the owner approves each one.

You may propose changes to `local/profile.md`, `local/model-scores.md`, and `local/inbox.md`; nothing else. An idea that would change any other file (constitution, skills, packs, reference) becomes a written suggestion for an issue or pull request upstream, with the evidence, for the owner to send if they choose. The radar itself sends nothing: no issue, no pull request, no comment, no message.

If you are the orchestrator named in the profile, delegate web reading and thread reading to the researcher role; otherwise do it yourself.

### Checking (read-only)
0. **Inbox.** Read `local/inbox.md` first: notes collected during the month. Check each against the month's threads (step 6) to see whether it recurred.
1. **Roster.** Call `orchestrator_capabilities` (on each machine the profile lists). It returns a short list of models and options, nothing about prices, logins, or versions. Compare with the profile. Report anything new, removed, or changed, including a stronger model with delegation tools than the current orchestrator.
2. **Benchmarks.** Re-read the benchmark source named in the profile, following the site's own links to its boards (paths change). Match each model in the profile to a row; list model ids that match no row (aliases such as `default`) and missing values instead of guessing. If no harness here has web access, say plainly that scores could not be refreshed.
3. **Harnesses and T3.** Read the changelogs of the harnesses in the profile and of T3 Code since the last radar. Keep only changes that affect how the owner works. Anything for `reference/t3-capabilities.md` becomes an upstream suggestion.
4. **Upstream.** Write nothing: no `git fetch`, no pull. With a `.git` folder, `git ls-remote <upstream URL from the profile> HEAD` shows whether upstream moved. With or without `.git`, read upstream's `constitution/rules.md` and `CHANGELOG.md` over the web (the raw file URLs on the repository host). If the constitution version is newer than the profile's "Constitution version installed", list the changelog lines in between and tell the owner to run "Update" in `SETUP.md` when they choose.
5. **Price, quota, terms.** Note changes to subscription limits, API prices, and terms of service for the providers in the profile. Alerts, not legal advice.
6. **The month's threads.** List the threads worked on since the last radar (not subagent threads), on each machine the profile lists. Read final messages, "Decisions & assumptions", and the owner's messages. Report: what kinds of work were done, which roles and models were used, where work stalled or was redone, repeated agent mistakes, whether the orchestrator screened and opened new threads as the rules say, whether work was reported blocked for a missing ability, and whether models asked for approval too often or too rarely. If a machine is unreachable, say so and leave that part for a rerun.
7. **How the owner communicates.** From the same threads: where the owner had to repeat or correct an instruction, what was misunderstood and why, and requests that recur often enough to become a skill. At most 3 concrete tips, each with a thread link and a rewritten example of the owner's message.
8. **Workflow integrity.** For each path in the install manifest, check that it is still ours and unchanged (a link with the recorded target, or a copy with the recorded SHA-256 that equals `local/rules.generated.md`), that each `kept` path was not changed by this workflow, and report each `.before-workflow-ird` entry still waiting. Check that the generated file's constitution block equals `constitution/rules.md`, and that any link between machines is valid and when it expires.
9. **Prune and rethink.**
   - For each row of the profile's role table and each own row, check whether this month's threads used it. Propose removing or merging rows that did no work.
   - For each constitutional rule, note whether the month's threads show it doing work or being worked around. That is evidence for an upstream suggestion, not a local change.
   - Name one assumption of the whole approach that the month's evidence weakens (for example the pure orchestrator, or refusing small work) and say whether to keep it, with the evidence.
   - A proposal that adds a profile row names the row it replaces, or says why none can go.

### Proposals
10. At most 3, each: the problem with evidence, the change, the local file it touches. The default outcome is "no change". Upstream suggestions are listed separately.

Reply in the profile's reply language, one page at most. End with the list of proposals, or "no change" in that language.

### Applying (only after approval, in a follow-up turn)
Apply each approved proposal to its local file, add a line to the profile's change log, and clear the inbox lines it dealt with. If `local/profile.md` changed its always-on block, run `tools/generate-rules.sh` and, where a harness gets a copy, rewrite it by temporary file and rename against the manifest's SHA-256, as `SETUP.md` "Update" step 5 describes.
