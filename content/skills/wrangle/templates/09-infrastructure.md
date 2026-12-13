<!-- wrangle template: 09-infrastructure → docs/wrangle/09-infrastructure.md
What this teaches: what backs the running app, and how config and secrets reach it.
Fill every {{…}} field. Delete every wrangle comment, this one included.
A field you cannot fill is `n/a — <why>` or `unknown — Q<n>`, with Q<n>
written into questions.md. Add or delete table rows to fit the repo. -->

# Infrastructure

> **Read.** {{ONE SPECIFIC, VERIFIED SENTENCE — e.g. "Postgres on RDS, S3 for uploads, Redis for sessions; all config through env vars read once at boot."}}

**Audited at.** `{{SHORT_SHA}}` on {{YYYY-MM-DD}}
**Confidence.** {{high | medium | low}} — {{WHY, one line}}

## Resources

| Resource | Kind | Used for | Configured at | Local substitute |
|---|---|---|---|---|
| {{NAME}} | {{DB \| bucket \| queue \| cache \| service}} | {{one line}} | {{path:line}} | {{e.g. docker-compose service, emulator, none}} |

## Config & secrets

<!-- NAMES ONLY. Never read, copy or quote a secret value — not from .env,
not from a config file, not from CI. If you find a committed secret, stop
the audit and tell the user (see SKILL.md "Edge cases"). -->

| Variable | Required? | Read at | Purpose |
|---|---|---|---|
| {{NAME}} | {{yes \| no — default}} | {{path:line}} | {{one line}} |

**Env files present.** {{e.g. `.env.example` committed; `.env` gitignored}}
**Environments seen.** {{e.g. local, staging, prod — and where each is named}}

## What's actually here

{{2–6 PARAGRAPHS OR A TIGHT LIST. Cite files as `path:line`. A code snippet
only when it makes a point — 15 lines at most, with one line after it on why
it matters.}}

## How it fits

{{2–4 SENTENCES. What must exist in each environment, and which of it a developer needs locally.}}

## Open questions

- {{Q<n> — one line. Delete the section if empty.}}
