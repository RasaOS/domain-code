<!-- wrangle template: 06-data-model → docs/wrangle/06-data-model.md
What this teaches: the domain entities, their shapes, and where each is defined, stored and changed.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Data model

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Six entities in Prisma; `Order` is the hub and the only one with soft-delete."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Entities

| Entity | Defined at | Persisted in | Key fields | Relations |
|---|---|---|---|---|
| {{NAME}} | {{path:line}} | {{table / collection / file}} | {{3–5 fields}} | {{e.g. "has many `Item`"}} |

**Schema owner.** {{this repo | another repo — which, and the canonical source}}
**Schema registry.** {{the one file every new type / path / collection is added to, or none}}
**Migrations.** {{tool and directory, or none}}

## Sketch

```
{{SMALL ER-STYLE SKETCH — optional; delete if the table says it all}}
```

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Who owns the schema (this repo or another), and the registry a new entity must be added to.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
