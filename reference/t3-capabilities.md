# T3 capabilities

Shared reference, kept current in the upstream repository. What T3 Code can do for an agent, so the agent uses it instead of asking the user to open a terminal or another app.

Source: the T3 tools offered to a thread in December 2026 (T3 Code 0.1.x). Which harness gets which tools on your machine is in your profile (`local/profile.md`, "What each harness can do"). Tools not yet called in this workflow are marked *untested*. If your radar finds a difference, it writes it up as an upstream suggestion.

## How to use this file
- Before asking the user to do something by hand, look for the need below. If T3 covers it, use T3.
- T3 tools load late. Try a tool's name once before deciding it is missing.
- If a need is not listed and you had to ask the user to do it by hand, add one line to `local/inbox.md`.

## Need → T3 feature

| Need | T3 feature | Notes |
|---|---|---|
| A password, sudo password, token, one-time code, pairing code, login | `request_secret` (secret card) | Never ask in chat. For sudo use `delivery: "file"`. Never print the value. |
| Show the user a draft or a block they must read before answering | `send_to_user` | Text written before a tool call may be cut to one line. |
| Show a chart, table, or page | `html_preview`, then `html_render` | No local server. An image to send elsewhere is a `.png` file plus its path. |
| Hand work to another model or harness | `orchestrator_capabilities` once per thread, then `delegate_task` | It returns a short list of providers, models, and options (`search` finds more); not prices, login state, or the app version. Settings go in `target.options`. Cancel with `task_cancel`. Do not poll. |
| A worker needs its own checkout | `delegate_task` with `isolation: "worktree"` | Never create the checkout in the shell. |
| Open a new thread with a handoff note | `t3_thread_launch`, `create_threads` | Only for a new top-level thread, as `constitution/rules.md` describes. |
| Read or search earlier threads | `t3_thread_read`, `t3_thread_search`, `t3_thread_list` | Read a thread before answering about it. |
| Work on another machine | `t3_environment_links`, then pass `environmentId` | No link yet: `t3_environment_link`. Links expire. |
| Run something on a schedule | `schedule_task`, `list_scheduled_tasks`, `run_scheduled_task_now`, `delete_scheduled_task` | One-off (`once` with `runAt`), daily (`fixed_time`, optionally by weekday), every N milliseconds, or a webhook; no monthly option. Give a stable `title`; set `bindToCurrentThread: false` for a new thread per run (its default depends on the project). The radar is a chain of one-off runs. Check the tools exist in the session first. |
| Wait for a long command (tests, a build) | `t3_background_wait` | No sleep loops. |
| Use a web page in a browser | `preview_open`, `preview_navigate`, `preview_act`, `preview_snapshot` | Only when the request asks for browser work. Multi-step browser and desktop work goes to the operator role. |
| Create or manage a T3 project | `t3_project_create`, `t3_project_clone`, `t3_project_update`, `t3_project_list` | A scheduled task lives in a project. *Untested.* |
| Pull requests | `pull_request_create`, `pull_request_read`, `pull_request_review`, `pull_request_merge`, `link_pull_request`, `watch_pull_request` | Link every PR you create or push to. |
| CI results | `ci_logs`, `ci_rerun` | *Untested.* |
| GitHub issues | `create_issue`, `read_issue`, `list_issues`, `comment_on_issue`, `set_issue_state`, `link_issue` | This workflow keeps tasks in `docs/TASKS.md`; issues are optional. *Untested.* |
| Send a file to another thread | `t3_thread_send_attachments` | *Untested.* |
| Test on a phone or simulator | `device_list`, `device_open`, `device_screenshot` | *Untested.* |

## Still done by the user
- Signing in to a provider in T3's settings (some logins can be started by a worker, but finish only with the user at the machine's browser).
- Switching a thread's model when the orchestrator's quota runs out (`constitution/routing.md`).
- Turning on linked environments in T3's settings (a Labs option at the time of writing), if the link tools are missing.
- Turning on Windows Developer Mode, if the installer needs links on Windows.
- Approving a change proposal.

## Known behaviour
- T3's provider list can be stale after a login: it may still show a harness as signed out while a delegated worker in it already runs. Test with a real worker, not the list.
- T3 reloads its settings file while running; no restart is needed after a change.
- On Windows, T3 copies Antigravity's global rule files into its own profile folder at each session start instead of linking them, so a change is picked up at the next Antigravity session.

## Open checks
- Whether `t3_thread_configure` lets the orchestrator set its own thread's effort.
- The same tool list in every harness (some harnesses may get fewer T3 tools).
