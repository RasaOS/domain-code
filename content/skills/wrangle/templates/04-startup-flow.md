<!-- wrangle template: 04-startup-flow → docs/wrangle/04-startup-flow.md
What this teaches: what happens, in order, from process start to ready.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Startup flow

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Config, then DB pool, then routes; the server binds before migrations finish."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Sequence

<!-- One row per step that can fail on its own. Stop at "ready to serve /
render / accept input". One table per runnable thing if there are several. -->

| # | Step | Where | Depends on | On failure |
|---|---|---|---|---|
| 1 | {{STEP}} | {{path:line}} | {{config, service, file}} | {{crash \| retry \| degrade \| silent}} |

**Ready means.** {{the signal — a log line, a bound port, a first render}}
**Boot-time requirements.** {{services, env vars, files that must exist}}

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. What a contributor must have running before this boots, and where a failure at boot shows up.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
