<!-- wrangle template: 15-smells-and-risks → docs/wrangle/15-smells-and-risks.md
What this teaches: verified concerns from reading the code — not impressions.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Smells & risks

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Two dangerous: an unauthenticated admin route and an unbounded query on the home page."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Findings

<!-- Every row cites path:line. "Dangerous" means a contributor or user gets
hurt if nobody knows — those, and only those, go into project-map.md. -->

| # | Finding | Where | Severity | Why it matters |
|---|---|---|---|---|
| 1 | {{SHORT CLAIM}} | {{path:line}} | {{dangerous \| risky \| smell}} | {{one line}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Which of these a fresh contributor will hurt themselves on (those go in project-map.md's Sharp edges).}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
