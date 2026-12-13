<!-- wrangle template: readiness → docs/wrangle/readiness.md
What this teaches: whether the project is ready to develop in, and the
exact state of every setup file. Written by the Ready phase (SKILL.md
Phase 2) — never by Learn. Every row records what happened, not what
was intended: a file you proposed and the user declined is `declined`,
not `filled`.
Fill every {{…}} field. Delete every wrangle comment, this one included. -->

# Readiness — {{REPO NAME}}

> **Verdict.** {{READY | READY WITH GAPS | NOT READY}} — {{ONE SENTENCE: the
> reason, naming the blocking item if there is one.}}

**Checked at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}} · machine `{{HOSTNAME}}`

<!-- The verdict, mechanically:
READY            — every dev-loop step that applies exited 0; CLAUDE.md has
                   no `{{` left outside Vision/Goal; every runnable thing has
                   a runtime stamp; project-map.md is written.
READY WITH GAPS  — install, build and test exited 0, but a row below is
                   `declined`, `routed`, `failed` for a non-core step (lint,
                   format, type-check, run), or still `todo`.
NOT READY        — install, build or test failed, was not run, or has no
                   command at all. -->

## Dev loop

<!-- Only commands the user approved, run in order, from a clean shell at the
repo root. Record the real exit code and the first failing line. A failure
here is a finding; Ready does not fix code to make it pass. -->

| Step | Command | Result | Time | First failing line |
|---|---|---|---|---|
| Install | `{{COMMAND}}` | {{exit 0 \| exit N \| not run — why \| n/a}} | {{Ns}} | {{LINE or —}} |
| Build | `{{COMMAND}}` | {{RESULT}} | {{Ns}} | {{LINE or —}} |
| Test | `{{COMMAND}}` | {{RESULT — and the count, e.g. "142 passed"}} | {{Ns}} | {{LINE or —}} |
| Lint | `{{COMMAND}}` | {{RESULT}} | {{Ns}} | {{LINE or —}} |
| Type-check | `{{COMMAND}}` | {{RESULT}} | {{Ns}} | {{LINE or —}} |
| Run | `{{COMMAND}}` | {{RESULT — "boots, ready signal seen" or why not}} | {{Ns}} | {{LINE or —}} |

## Setup files

<!-- One row per target in SKILL.md "Ready targets", whether or not it was
touched. Status is one of:
filled    — placeholders replaced with findings, user approved the diff
created   — file did not exist; made from its template, user approved
current   — already filled and matches the findings; nothing to do
declined  — proposed; the user said no
routed    — owned by another skill; handed off (name it)
todo      — needs a person's input (Vision, Goal, owner) — name what
n/a       — does not apply to this project, with why -->

| File | Status | Filled from | Notes |
|---|---|---|---|
| `CLAUDE.md` | {{STATUS}} | {{docs, e.g. 01, 02, 03, 13}} | {{e.g. "Vision and Goal left for you"}} |
| `.claude/rasa-deployment.md` | {{STATUS}} | {{01, README}} | {{NOTES}} |
| `.claude/runtimes/{{name}}.md` | {{STATUS}} | {{01, 04, 09}} | {{`/runtime check <name>` verdict}} |
| `.claude/clouds/{{name}}.md` | {{STATUS}} | {{09, 13}} | {{NOTES}} |
| `.claude/bookmarks.md` | {{STATUS}} | {{02, 03, 04, 15}} | {{NOTES}} |
| `.claude/environments.json` | {{STATUS}} | {{09, 13}} | {{NOTES — class of every env stated}} |
| `.claude/vocabulary-overrides.md` | {{STATUS}} | {{02, 13}} | {{NOTES}} |
| `.claude/done-gate.md` | {{STATUS}} | {{01, 12}} | {{NOTES}} |
| `.env` values | routed | — | `/secrets` — values never pass through this session |
| `env/stamps/` | {{STATUS}} | {{09}} | {{`/import-env`, if an .env exists}} |
| `build/pipeline-config.toml` | {{STATUS}} | {{13}} | {{`/setup-deploy`}} |
| `docs/glossary.md` | {{STATUS}} | {{02, 06}} | {{`/glossary`}} |

## What a person still has to do

<!-- Ordered. Each item names who and the command. Delete if nothing. -->

1. {{e.g. "Fill `.env` — run `/secrets`; needs the Stripe test key."}}

## Next

{{ONE LINE — e.g. "Phase 3 (tidy plan) is ready", or the blocking item to
clear first.}}
