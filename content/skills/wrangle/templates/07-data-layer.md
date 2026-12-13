<!-- wrangle template: 07-data-layer → docs/wrangle/07-data-layer.md
What this teaches: how the app reads and writes data.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Data layer

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "SQLAlchemy ORM everywhere except reports, which use raw SQL with no pagination."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Access paths

| Path | Mechanism | Used for | Where |
|---|---|---|---|
| {{NAME}} | {{ORM \| raw SQL \| REST \| GraphQL \| RPC \| file IO \| queue}} | {{one line}} | {{path:line}} |

| Concern | How it is handled | Where |
|---|---|---|
| **Caching** | {{approach or none}} | {{path:line}} |
| **Pagination** | {{approach or none}} | {{path:line}} |
| **Retries / timeouts** | {{approach or none}} | {{path:line}} |
| **Transactions** | {{approach or none}} | {{path:line}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. The one way a contributor should read and write data here, and the places that do it differently.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
