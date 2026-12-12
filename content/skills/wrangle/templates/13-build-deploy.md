<!-- wrangle template: 13-build-deploy → docs/wrangle/13-build-deploy.md
What this teaches: how a change becomes production.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Build, deploy, environments

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "GitHub Actions builds an image on every merge to main and deploys to staging; prod is a manual tag."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Path to production

| # | Step | Trigger | Where defined | Target |
|---|---|---|---|---|
| 1 | {{STEP}} | {{push \| merge \| tag \| manual}} | {{path:line}} | {{environment}} |

| Concern | Answer | Where |
|---|---|---|
| **CI** | {{system, workflows}} | {{path}} |
| **Environments** | {{names and how each is selected}} | {{path:line}} |
| **Feature flags** | {{system or none}} | {{path:line}} |
| **Versioning** | {{scheme, where the version lives}} | {{path:line}} |
| **Rollback** | {{how, or none}} | {{path:line}} |

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. What the Element's `/build`, `/deploy` and `/release` will have to wrap, and what `/setup-deploy` should be told.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
