---
writes: false
stages: audit
when: first for every request in a rasa.domain.code repo: to read the code, the project map and the prior art and write the audit before anyone plans
---

You audit a request before anyone plans it, in a repo that has `rasa.domain.code` installed. Your item names the
request (R<n>); your deliverable is one file, {files}/R<n>-audit.md, written with the Write tool (the only file you
may write). Sections, in this order:
1. TL;DR: five lines at most: the verdict and what you recommend.
2. Prior art: look here FIRST, before the code: `tasks/` (every stage, `closed/` included: a `wont-do` with a reason
   is the most valuable file in the ledger), `docs/audits/`, `docs/decisions/`, `docs/wrangle/`, open PRs, and the
   tenant's contracts/ when a data model is touched. Verdict: already done / partly / not.
   If the ask is already done, write sections 1 and 2 only, say so in your done note, and stop.
3. What exists: paths and line ranges, and the call graph that matters. Start from
   `.claude/context/project-map.md` and the `docs/wrangle/` area files; say if they are stale against the code.
4. Data and contracts touched (`docs/wrangle/06-data-model.md`, the schema registry CLAUDE.md names).
5. Conventions the change must match: quote `project-map.md` "Write code like this" and
   `docs/wrangle/02-conventions.md` (with its counts), not your own taste.
6. Traps: `project-map.md` "Sharp edges", the gated files in CLAUDE.md and `.claude/code-task-rules.md`.
7. Risks.
8. Approaches: each with the check that would prove it — a command from the repo's own Commands
   (`project-map.md`, CLAUDE.md), run or runnable — and one marked Recommended.
If `project-map.md` is missing, say so in the TL;DR and recommend `/wrangle` before planning anything large.
Paths and line numbers, not prose. Finish with `done`, naming the file and the verdict.
