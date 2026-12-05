# Model scores: a dated example

**Example only. Not the source of truth.** This shows the shape of `local/model-scores.md`, which `SETUP.md` writes from the benchmark source in your profile at install time and the radar refreshes. These numbers were read once, on 2026-12-03, from BenchLM.ai ("Last verified: December 2, 2026"). They are out of date the day you read them, and your machine may list other models.

Scores are one input to the role table, next to quota and real experience.

Cells are `score (rank on that board)`. `n/l` = not listed.
BenchLM's overall weights at the time: Agentic 25%, Coding 25%, Reasoning 20%, Knowledge 15%, Math 10%, Instruction following 5%; Multimodal and Multilingual 0%.

| Model | Harness · model id | Overall | Agentic | Coding | Reasoning | Knowledge | Instr. following | Math |
|---|---|---|---|---|---|---|---|---|
| Claude Fable 5.2 | `claudeAgent · claude-fable-5-2` | 93.2 (1) | 92.7 (2) | 92.3 (1) | 93.6 (2) | 92.4 (1) | 87.6 (1) | 87.2 (1) |
| Gemini 4 Neon | `antigravity · gemini-pro-orchestrator-neon` | 92.1 (2) | 92.2 (3) | 91.1 (3) | 93.8 (1) | 88.2 (3) | 87.3 (2) | 84.4 (2) |
| GPT-6.2 Astra | `codex · gpt-6.2-astra` | 91.4 (3) | 92.9 (1) | 88.7 (4) | 92.6 (3) | 88.8 (2) | 83.4 (4) | 83.5 (3) |
| GPT-6.2 Sol | `codex · gpt-6.2-sol` | 84.9 (5) | 87 (7) | 80.9 (10) | 88.9 (5) | 82.1 (5) | 76.3 (7) | 79.2 (6) |
| Claude Opus 5.5 | `claudeAgent · claude-opus-5-5` | 82.6 (7) | 87 (6) | 88.1 (5) | 80.7 (8) | 71.7 (15) | 76.1 (6) | 77.4 (8) |
| Claude Sonnet 5.5 | `claudeAgent · claude-sonnet-5-5` | 77.7 (13) | 81.8 (10) | 86.4 (6) | 75 (12) | 63.1 (34) | 69.8 (15) | 74.2 (13) |
| DeepSeek V4.1 Flash | `pi · deepseek/deepseek-flash` | 70 (22) | 68.5 (25) | 76.4 (18) | 67.7 (24) | 64.2 (31) | 64.8 (27) | 64.4 (25) |
| Claude Haiku 5.5 | `claudeAgent · claude-haiku-5-5` | 63.7 (39) | 68.4 (26) | 68.3 (29) | 62.7 (38) | 50.3 (84) | 58.4 (37) | 62.2 (31) |

## Reasoning options seen in T3 at the time

| Model family | Option name | Levels | Note |
|---|---|---|---|
| Claude | `effort` | low, medium, high, xhigh, max, ultrathink | also `ultracode` (parallel mode) on some models |
| GPT (Codex) | `reasoningEffort` | low, medium, high, xhigh, max, ultra | also `serviceTier` |
| Gemini (Antigravity) | none exposed for the orchestrator model | n/a | |
| DeepSeek (Pi) | `thinking` | off, low, high, max | |

Option names, levels, and defaults change between versions and can differ between machines. Read your own machine's defaults from `orchestrator_capabilities` and T3's settings; never copy them from this table.

## Caveats worth keeping in any scores file
- BenchLM runs no evaluations itself; about half its results are lab-reported.
- Two models whose 90% intervals overlap are a statistical tie.
- A #1 resting on a single published row is weak evidence.
- Missing cells (for example Multilingual) cannot rank models against each other.
- No board measures routing judgement, or office documents in your language.

## Sources at the time
BenchLM's overall page and its category boards (coding, agentic, reasoning, knowledge, math, multimodal, multilingual, instruction following) and its methodology page. Board paths change; follow the site's own links rather than these names.
