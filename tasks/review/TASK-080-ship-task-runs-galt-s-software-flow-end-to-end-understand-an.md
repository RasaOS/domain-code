---
id: TASK-080
type: change
created: 2026-12-12
created_by: claude
updated: 2026-12-12
phase: P10
---
# TASK-080: ship-task runs galt's software flow end to end: understand and spec steps, merges through the integrator, crew cards drive it, rasa.core is required

> **Type `change`.** Something new or different should exist.

## Intent

As **the operator running DevelopOS crews on repos with this Element
installed**, I want the crew's development flow and this Element's
`ship-task` flow to be one flow, so that a crew request moves through the
repo's own ledger, done-gate and merge path with `rasa flow` enforcing the
gates, instead of two parallel tracks that never meet.

Asked for 2026-12-12: "fill all the gaps" — the five listed after PR #25
(`ship-task`) merged.

## The five gaps, and what closes each

1. **Nothing ran the flow.** `rasa.core` was not required and `bin/init`
   never installed it → `requires.elements` gains `rasa.core >=0.4.0`;
   `bin/init --with-core <checkout>` installs core first; without it the
   summary says the flows are not runnable.
2. **Crews did not use it.** → `content/crew/` → `.claude/crew/` (galt's
   brain layer for an Element's cards): a `code` lead that runs one
   `ship-task` per request with each step's crew stage mapped, and
   auditor / builder / tester / reviewer members that keep the role
   library's contracts and read this Element's sources.
3. **Review merged.** `/peer-review` merges on accept → new
   `--verdict-only` mode; the flow's review runs it, and merge is a separate
   `approval: person` step closed on the merge record.
4. **Deploy path.** → deploy names `galt land … --deploy lower` beside
   `/deploy`.
5. **Stage mismatch.** → `understand` and `spec` steps added; the flow is
   galt's eight stages in order plus build and pr.

## Artifacts expected to change

- `content/flows/ship-task/FLOW.md`
- `content/skills/peer-review/SKILL.md` (the `--verdict-only` mode)
- `content/crew/leads/code.md`, `content/crew/members/{auditor,builder,tester,reviewer}.md` (new)
- `rasa.json` (crew mirror, `rasa.core` requirement), `bin/init` (`--with-core`, summary line)
- `bin/test-flows` (new), `.github/workflows/checks.yml` (both jobs)
- `README.md`, `CHANGELOG.md`, the ledger (this task, TASK-081, TASK-082, ROADMAP)

## Acceptance criteria

- [x] `ship-task` holds galt's software stages in galt's order; every
      `skill:` it names ships here.
- [x] Review never merges; merge needs a person's approval from the merge
      record.
- [x] `galt crew cards` in an installed project resolves the code lead and
      the four members from `.claude/crew/` (brain layer).
- [x] `bin/init --with-core` installs rasa.core, then this Element; `rasa
      check` passes; a `ship-task` run refuses out-of-order, evidence-free
      and unapproved steps, then completes.
- [x] Without core, `bin/init` says the flows are not runnable; a non-core
      `--with-core` path is refused with exit 2 and nothing written.
- [x] `bin/test-flows` passes (7/7 with core, also under /bin/bash 3.2) and
      fails 7/7 against the previous `main`.
- [x] check-manifest, schema validation, lint (unchanged), check-invocations
      (unchanged), check-bash32 and the existing suites pass.

## Notes

### Verification (2026-12-12)

- `RASA_CORE_DIR=<core v0.6.0> bin/test-flows` → 7 passed; `/bin/bash`
  (3.2.57) → 7 passed; without the variable → 6 passed, 1 skipped (says so).
- Control: the same test against `origin/main` → 0 passed, 7 failed, each for
  the gap it covers.
- By hand in a scratch project: `bin/init --with-core` → `rasa check` OK (0
  errors; 5 warnings, 4 of them TASK-081/082 and one for session hooks not
  installed); `rasa flow list` → `ship-task 11 steps`; a run refused `audit`
  before `understand`, `understand` without evidence, and `merge` without
  `--approved-by`, then completed with `deploy` skipped.
- `galt crew cards` in that project → `code`, `auditor`, `builder`,
  `reviewer`, `tester` all from `brain .claude/crew/…`; `galt crew card
  check` → all five parse.
- `bin/check-manifest` OK; `RasaOS/schema` v0.2.0 validate → OK;
  `bin/lint` 9 MEDIUM, same as before; `bin/check-invocations` clean, 13
  advisories, same; `bin/check-bash32` clean; `bin/test-root` 21/21.
