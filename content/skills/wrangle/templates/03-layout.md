<!-- wrangle template: 03-layout → docs/wrangle/03-layout.md
What this teaches: where things are, and where execution begins.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Repo layout & entry points

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Feature-grouped under `src/features/`; one entry point, `src/main.ts`."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Top-level tree

<!-- Annotate the structure that orients a reader; do not list every file.
This tree is copied into CLAUDE.md's "Folder layout" section in Ready. -->

```
{{TREE — one line of annotation per directory}}
```

## Entry points

| Entry point | Kind | File | Starts |
|---|---|---|---|
| {{NAME}} | {{main \| server \| app \| CLI \| job \| test}} | {{path:line}} | {{what it brings up}} |

## Manifests & build files

| File | What it declares |
|---|---|
| {{PATH}} | {{one line}} |

## Do-not-edit paths

| Path | Why |
|---|---|
| {{PATH}} | {{generated \| vendored \| owned by another repo \| security rules}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Which directories a contributor will live in, and which they should never touch.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
