<!-- wrangle template: 12-tests → docs/wrangle/12-tests.md
What this teaches: what is tested, how tests run, and what is not covered.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Tests & verification

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "142 unit tests run in CI in 40s; nothing exercises the payment path end to end."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Suites

| Suite | Kind | Count | Command | Runs in CI? |
|---|---|---|---|---|
| {{NAME}} | {{unit \| integration \| e2e \| snapshot \| smoke}} | {{N}} | {{COMMAND}} | {{yes \| no}} |

**Needs to run.** {{services, emulators, test accounts, fixture data}}
**Not covered.** {{the load-bearing paths with no test, with path:line}}
**Test/task pairing.** {{how a test names the work it proves, or none}}

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. What a passing run actually proves, and which change would land untested.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
