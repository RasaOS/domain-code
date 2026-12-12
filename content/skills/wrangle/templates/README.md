<!-- wrangle template: README → docs/wrangle/README.md
What this teaches: the index, the headline, and an honest account of what
was and was not read. Written last in Learn, once every area is filled.
Fill every {{…}} field. Delete every wrangle comment, this one included. -->

# Wrangle — {{REPO OR SCOPE NAME}}

> **Headline.** {{ONE SPECIFIC SENTENCE ON THE OVERALL READ — what this is,
> and the single most important thing about its state.}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}} · branch `{{BRANCH}}`
**Scope.** {{DIRECTORIES OR FEATURES ACTUALLY READ}}
**Read.** {{N files read in full; N skimmed; ~N lines}} — {{how chosen, e.g.
"every entry point and manifest, then 2 files per source dir"}}
**Previous wrangle.** {{`<sha>` on <date> — what changed since, or "first run"}}

## Coverage

<!-- One row per area, always — a row is how a reader learns an area was
looked at and found absent, rather than forgotten. Status is `written`,
`n/a — <why>` (the area does not exist: no UI in a CLI) or
`skipped — <why>` (it exists and was not read: out of scope, too large). -->

| # | Area | Status | Confidence | Open Qs |
|---|---|---|---|---|
| 01 | [Platform & language](01-platform.md) | {{STATUS}} | {{high \| medium \| low}} | {{Q-ids or —}} |
| 02 | [Conventions](02-conventions.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 03 | [Repo layout & entry points](03-layout.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 04 | [Startup flow](04-startup-flow.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 05 | [Architecture & boundaries](05-architecture.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 06 | [Data model](06-data-model.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 07 | [Data layer](07-data-layer.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 08 | [UI layer](08-ui-layer.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 09 | [Infrastructure](09-infrastructure.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 10 | [Auth](10-auth.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 11 | [External integrations](11-integrations.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 12 | [Tests & verification](12-tests.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 13 | [Build, deploy, environments](13-build-deploy.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 14 | [Dependencies](14-dependencies.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| 15 | [Smells & risks](15-smells-and-risks.md) | {{STATUS}} | {{CONFIDENCE}} | {{Q-ids}} |
| — | [Open questions](questions.md) | {{N open}} | — | — |
| — | [Readiness](readiness.md) | {{written by Ready \| not run yet}} | — | — |

<!-- Drop the link (keep the row) for an area whose file was not written. -->

## How to read this

- A claim stated flat was **verified by reading** the cited `path:line`.
- `(inferred: <basis>)` marks a conclusion drawn from evidence, not seen
  directly.
- `unknown — Q<n>` means the code did not show it; the question is in
  [questions.md](questions.md).

## Adjacent observations

<!-- Things noticed outside the scope that were NOT audited. One line each.
Delete the section if none. -->

- {{OBSERVATION — and where}}

## Changes since the last wrangle

<!-- Re-runs only. `git diff --stat <previous sha>..HEAD`, then which docs
changed and why. Delete the section on a first run. -->

- {{DOC — what changed}}
