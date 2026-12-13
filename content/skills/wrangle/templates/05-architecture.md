<!-- wrangle template: 05-architecture → docs/wrangle/05-architecture.md
What this teaches: the layers, how they call each other, and where the seams are.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Architecture & module boundaries

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Three layers — routes, services, repositories — and the routes reach past services into the DB in 6 places."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Layers

| Layer | Anchored at | Role | May call |
|---|---|---|---|
| {{LAYER}} | {{path}} | {{one line}} | {{layers below it}} |

## Seams

<!-- A seam is real if the code respects it everywhere. Count the violations. -->

| Seam | Respected? | Violations |
|---|---|---|
| {{e.g. "views do not touch the DB"}} | {{yes \| mostly \| no}} | {{N, with the first path:line}} |

## Sketch

```
{{ASCII OR MERMAID SKETCH of the main call paths — optional; delete if the
tables say it all}}
```

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Which seams are real and enforced, which are only intended, and which a change usually crosses.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
