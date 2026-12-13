<!-- wrangle template: 11-integrations → docs/wrangle/11-integrations.md
What this teaches: the third-party APIs, webhooks, scheduled jobs and background workers.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# External integrations

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Stripe and SendGrid, both called synchronously from request handlers; one nightly cron."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Integrations

| Integration | Direction | Trigger | Where | Local / test story |
|---|---|---|---|---|
| {{NAME}} | {{outbound call \| inbound webhook \| cron \| worker}} | {{what fires it}} | {{path:line}} | {{sandbox, mock, none}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Which integrations a local developer can run against, and which need credentials or a sandbox.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
