---
id: TASK-078
type: change
created: 2026-12-11
created_by: claude
updated: 2026-12-11
phase: P10
---
# TASK-078: wrangle: a template for every output, a platform and conventions profile, and a Ready phase that fills the project's setup files

> **Type `change`.** Something new or different should exist.

## Intent

As **someone who has just installed `rasa.domain.code` into an existing
repo**, I want `/wrangle` to teach the domain what this code is — platform,
languages, conventions, naming schemes — through a fixed template for every
output, and then fill in the project's setup so development can start, so
that every later session writes code that matches the repo and the project
is provably ready to develop in.

Asked for 2026-12-11: "a template structure on everything to look over and
fill out … teach the domain brain the code base it's sitting in … then fill
out everything needed to set up and get ready for development."

## Scope

**In.** `content/skills/wrangle/` only: a rewritten `SKILL.md` and a new
`templates/` folder (19 files). Skills are a `directory-mirror` entry in
`rasa.json`, so no manifest change.

**Out.** Every other skill and rule file. The skills Ready routes to
(`/secrets`, `/import-env`, `/setup-deploy`, `/glossary`, `/runtime`) are
called, not changed.

## What was wrong before

- The shapes lived inline in `SKILL.md` for only 4 of 16 outputs; the
  other 12 shared one generic three-heading shape, so the reader got
  whatever a session felt like writing.
- No area covered **conventions or naming** at all, and none covered the
  **platform/language profile** as its own subject — the two things a
  domain most needs to write code that belongs.
- Nothing filled the setup files `bin/init` seeds (CLAUDE.md placeholders,
  runtime stamps, bookmarks, deployment identity); only a blank CLAUDE.md
  got drafted. Nothing proved the dev loop runs.
- `13-dependencies.md` claimed `/task`'s Expand reads it. It does not
  (`task/expanding-a-task.md` is vendored and names no such file).

## Artifacts expected to change

- `content/skills/wrangle/SKILL.md` — three phases (Learn, Ready, Tidy),
  template table, fill rules, completeness check, Ready targets.
- `content/skills/wrangle/templates/*.md` — new, 19 files.
- `CHANGELOG.md` — Unreleased entry.
- `tasks/ROADMAP.md` — Phase P10 (Skill depth), this task.

## Acceptance criteria

- [x] Every file Learn and Ready write has a template under
      `content/skills/wrangle/templates/`, and `SKILL.md`'s template table
      lists exactly those files.
- [x] `01-platform.md` and `02-conventions.md` exist; conventions are
      recorded as counts with a stated sample.
- [x] Ready lists every setup target with its source docs and owner, writes
      only with per-file consent, and records each in `readiness.md`.
- [x] Every template field resolves to a value, `n/a — why`, or
      `unknown — Q<n>`; the completeness check is stated in `SKILL.md`.
- [x] No template claims a consumer that does not exist.
- [x] `bin/check-manifest` passes; `bin/lint` findings unchanged;
      `bin/check-invocations` advisories not increased; `bin/init` into a
      scratch directory installs all 19 templates.
- [x] A trial fill of `01` and `02` against a real repo completes with a
      clean completeness check, and the defects it found are fixed.

## Verification

Results are recorded in `## Notes` before submit.

## Risks and open questions

- Ready writes into project-owned files (`CLAUDE.md`, `environments.json`).
  Mitigated by placeholders-only and per-file consent; `environments.json`
  carries the prod-class rule.
- The dependency doc is not wired into task expansion. The seam is
  `code-task-rules.md` (expanding-a-task.md Step 6 says the authority's
  location lives in `<domain>-task-rules.md`); filed separately.

## Notes
### Verification (2026-12-11)

- `bin/check-manifest` — OK, 231 tracked files under content/ + seed/ (the
  templates ride the `content/skills/` directory-mirror entry).
- `bin/lint` — exit 0; the 9 MEDIUM findings are byte-identical to `main`'s.
- `bin/check-invocations` — clean; 13 advisories, same as `main`.
- `bin/init` into a scratch git repo — exit 0; 19 templates under
  `.claude/skills/wrangle/templates/`; `.claude/runtimes/_template-*.md`
  and `.claude/clouds/_template.md` present at the paths Ready names.
- **Trial fill.** A separate agent filled `01-platform` and `02-conventions`
  against this repo from the templates alone. Completeness check: 0 hits.
  Defects it found, and what was done:
  - extension one-liner skipped the 27 extensionless files → replaced with
    an awk counter that reports `(no extension)` / `(dotfile)`, plus a
    shebang tally;
  - name classifier stripped one extension only, so `AUDIT.md.template`
    and dotfiles fell into "other" (78 of 138 under seed/ + tasks/) → strips
    leading dots and every extension, adds `ID-prefixed slug` and
    `UPPER-KEBAB` classes, and says to inspect "other"; re-run: 0 "other";
  - `git log --diff-filter=A` dates renames as adds (the `kit→content` move
    made every skill look added 2026-05-22) → `--follow` in the template and
    `SKILL.md`; checked: `audit/SKILL.md` now dates to 2026-04-28;
  - overlapping add dates left conflicts undecidable → second test: share of
    each scheme among files added in the last 90 days;
  - no platform fitted a shell toolkit → template now says `universal`, which
    is what CLAUDE.md's Platform section already defines it as;
  - 20+ scripts forced into per-script rows → one row per script family;
    product scripts marked "product, not dev loop";
  - no Docs value for bare bash / stdlib → the runtime's own manual;
  - dirty tree had no SHA rule → fill rule 7, `<sha> + uncommitted (N)`;
  - grep-over-all vs read-ten samples → template says to state which.
  Not changed: naming rows that do not apply to a given repo — deleting
  them is the template's instruction, by design.
