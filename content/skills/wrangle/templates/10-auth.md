<!-- wrangle template: 10-auth → docs/wrangle/10-auth.md
What this teaches: who a user is, how that is proven, and where access is decided.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo.
If this area does not exist in the repo, do not write this file: say so in
README.md's "What I couldn't audit" instead. -->

# Auth

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Firebase Auth ID tokens, checked by one middleware; authorization is ad hoc in 14 handlers."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Model

| Concern | Answer | Where |
|---|---|---|
| **Identity provider** | {{NAME}} | {{path:line}} |
| **Session / token model** | {{approach}} | {{path:line}} |
| **Where credentials live** | {{e.g. httpOnly cookie, keychain}} | {{path:line}} |
| **Authorization decided at** | {{one place \| scattered — count}} | {{path:line}} |
| **Public surfaces** | {{list}} | {{path:line}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. Which surfaces are public, and the one place a new protected route must be wired.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
