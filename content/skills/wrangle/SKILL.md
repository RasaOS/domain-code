---
name: wrangle
description: Teach this domain the codebase it is sitting in, then get the project ready to develop in. Three phases, each gated. Phase 1 (Learn) is a read-only audit that fills a shipped template for every area — platform and languages, conventions and naming schemes (counted, not guessed), layout, startup, architecture, data model and layer, UI, infrastructure, auth, integrations, tests, build/deploy, dependencies with doc URLs, smells — into `docs/wrangle/`, and compresses them into `.claude/context/project-map.md`, which every later session loads on start. Phase 2 (Ready) fills the project's setup files from those findings — CLAUDE.md placeholders, runtime and cloud stamps, bookmarks, deployment identity, environments — each with consent, then runs the dev loop (install, build, test, lint, run) and records a READY / NOT READY verdict in `docs/wrangle/readiness.md`. Phase 3 (Tidy) proposes low-risk cleanups and can file them into `tasks/triage/`. Nothing outside `docs/wrangle/` and `.claude/context/` is written without explicit consent. Each writing step lands what it wrote through `land.sh auto`: the docs merge themselves, `CLAUDE.md`, `.claude/` and source go up as a PR this skill never merges. Triggered when the user wants to "wrangle", "tame", "make sense of", "learn", "set up" or "clean up" an existing codebase — e.g. "/wrangle", "wrangle this repo", "I just inherited this, help me understand it", "learn this codebase", "get this repo ready to develop in", "let's tame this codebase".
---

# /wrangle — Learn the codebase, then make it ready

This domain arrives knowing how to do engineering in general and nothing
about the repo it was installed into. `/wrangle` is how it learns: what the
code is (platform, languages, frameworks, toolchain), how it is written
(conventions, naming schemes, idioms, recipes), how it runs, and where it is
dangerous. Then it uses what it learned to fill in the project's setup so
development can start.

Three phases, in order, with a hard gate between each:

| Phase | Does | Writes | Gate to enter |
|---|---|---|---|
| **1 — Learn** | Read-only audit; fills one template per area | `docs/wrangle/`, `.claude/context/project-map.md` | the user ran `/wrangle` |
| **2 — Ready** | Fills setup files; runs the dev loop | the setup files the user approves, `docs/wrangle/readiness.md` | the user says go after Learn |
| **3 — Tidy** | Proposes cleanups; files them on request | nothing — unless the user picks items or says "file them" | the user asks |

Every writing step ends by landing exactly the files it wrote (see
**Landing** below).

Per CLAUDE.md ethos: blunt resonant honesty, calibrated confidence, no
narratives. If something is unclear after reading, say so — don't guess to
fill a template.

## Templates

Every output has a template in this skill's `templates/` folder
(`.claude/skills/wrangle/templates/` in an installed project). Read the
template before writing its file. **The template is the shape** — do not
improvise a different one, and do not write an output from memory of what
a template probably says.

| Template | Writes to | Teaches | Phase |
|---|---|---|---|
| `01-platform.md` | `docs/wrangle/01-platform.md` | platform, languages, frameworks, toolchain pins, runnable things, dev-loop commands | Learn |
| `02-conventions.md` | `docs/wrangle/02-conventions.md` | tool-enforced rules, naming schemes, formatting, organization, idioms, test style, git habits, conflicts, recipes | Learn |
| `03-layout.md` | `docs/wrangle/03-layout.md` | top-level tree, entry points, manifests, do-not-edit paths | Learn |
| `04-startup-flow.md` | `docs/wrangle/04-startup-flow.md` | boot sequence to "ready" | Learn |
| `05-architecture.md` | `docs/wrangle/05-architecture.md` | layers, seams, violations | Learn |
| `06-data-model.md` | `docs/wrangle/06-data-model.md` | entities, schema owner, schema registry | Learn |
| `07-data-layer.md` | `docs/wrangle/07-data-layer.md` | read/write paths, caching, pagination, retries | Learn |
| `08-ui-layer.md` | `docs/wrangle/08-ui-layer.md` | components, state, styling, routing | Learn |
| `09-infrastructure.md` | `docs/wrangle/09-infrastructure.md` | backing resources, config and secret **names** | Learn |
| `10-auth.md` | `docs/wrangle/10-auth.md` | identity, sessions, where access is decided | Learn |
| `11-integrations.md` | `docs/wrangle/11-integrations.md` | third-party APIs, webhooks, cron, workers | Learn |
| `12-tests.md` | `docs/wrangle/12-tests.md` | suites, how they run, what is not covered | Learn |
| `13-build-deploy.md` | `docs/wrangle/13-build-deploy.md` | the path to production | Learn |
| `14-dependencies.md` | `docs/wrangle/14-dependencies.md` | every dependency, version, purpose, doc URL | Learn |
| `15-smells-and-risks.md` | `docs/wrangle/15-smells-and-risks.md` | verified concerns, severity-tagged | Learn |
| `questions.md` | `docs/wrangle/questions.md` | what the code could not show | Learn |
| `README.md` | `docs/wrangle/README.md` | index, headline, coverage | Learn (last) |
| `project-map.md` | `.claude/context/project-map.md` | the compressed map every session loads | Learn (after README) |
| `readiness.md` | `docs/wrangle/readiness.md` | dev-loop results, setup-file state, verdict | Ready |

### Fill rules

These hold for every template:

1. **Every `{{…}}` field is resolved** — to a value with evidence, to
   `n/a — <why>`, or to `unknown — Q<n>` with Q<n> written into
   `questions.md`. A blank or a leftover `{{` is a defect.
2. **Every `<!-- wrangle … -->` comment is deleted.** They are instructions
   for you, not content for the reader.
3. **Evidence is inline.** A claim stated flat was verified by reading the
   cited `path:line`. A conclusion drawn from evidence is marked
   `(inferred: <basis>)`. Nothing else is allowed.
4. **Rows fit the repo.** Add table rows the repo needs; delete rows that do
   not apply. Do not pad a table to look complete.
5. **A whole area that does not exist is not written** (no UI in a CLI, no
   auth in a library). It still gets a row in `README.md`'s coverage table,
   marked `n/a — <why>`, so a reader can tell "absent" from "forgotten".
6. **Names, never secret values.** Env vars, keys and tokens are recorded by
   name. A value never enters a doc, a chat response, or this session's
   context.
7. **The SHA tells the truth about the tree.** On a dirty tree, "Audited
   at" reads `<sha> + uncommitted (<N> paths)`. `git ls-files` cannot see
   untracked files; if any are in scope, list them in `README.md` and say
   they were read separately or not at all.

The completeness check, run before reporting Learn or Ready done:

```bash
grep -rn -e '{{' -e '<!-- wrangle' docs/wrangle/ .claude/context/project-map.md
```

Every hit is either a field you missed (fill it) or a `{{` inside a
quoted snippet from the project's own code (leave it, and be sure). Report
the check's result in the chat response.

## Behavior contract — overall

- **Writes are allowlisted per phase.** Learn writes only under
  `docs/wrangle/` and `.claude/context/`. Ready writes only the setup files
  the user approved, one at a time, plus `docs/wrangle/readiness.md`. Tidy
  writes only the items the user picks. No phase edits source code unless
  the user picked that edit in Tidy.
- **Durable files, short chat.** The docs are the artifact. Each phase's
  chat response is a short index plus what matters most.
- **Honest confidence.** Verified claims stated flat; inferences marked;
  "I don't know" is a valid answer and goes in `questions.md`.
- **Stay in scope.** If the user pointed at a subdirectory, audit that.
  Adjacent observations go in `README.md`, not in the body.
- **No narratives, no soft no's, no soft yes's.** "This is mostly fine,
  but…" is banned. Either it's fine or it isn't.
- **Land what you wrote; never commit it by hand.** See **Landing**.

## Landing

Each writing step — Learn, Ready, filing the plan, applying Tier 1 — ends
with one call naming every file that step wrote or moved, and nothing else:

```bash
bash .claude/skills/land/land.sh auto --skill wrangle --title "<step>: <summary>" -- <every file written>
```

`auto` splits them by class (`land.sh classify <path>` shows why):

- **Docs class — lands by itself**, a PR from the latest trunk that merges
  after CI: `docs/wrangle/**` (archive moves under `docs/wrangle/archive/`
  included), `docs/glossary.md`, `tasks/triage/*`, `tasks/history.tsv`.
- **Code class — a PR this skill never merges**: `CLAUDE.md`, everything
  under `.claude/` (`project-map.md` and every Ready setup file), and any
  source file. That PR is where the user reviews them.

Exit 4 (no `gh`): finish with the session's GitHub tooling per
`land/SKILL.md` "Without `gh`". Exits 5/6/7: report, never retry blindly.
As a step of `/mission`, `/self-heal` or `/self-improve`, skip landing: the
orchestrator's branch and PR carry the files. Every chat response that
follows a writing step carries its landing lines: `Landed: PR #N merged`,
`PR: #N open, never merged by this skill`, or `Not landed: exit N —
<message>`.

## Phase 0 — Preflight

Before reading any source:

1. **Scope.** The whole repo, unless the user named a subdirectory or
   feature.
2. **Prior wrangle.** If `docs/wrangle/` or `.claude/context/project-map.md`
   exists, read `wrangled_at` from the map's frontmatter and run
   `git diff --stat <wrangled_at>..HEAD`. Offer: **update in place**
   (re-fill only the areas the diff touches, keep question numbers, write
   "Changes since the last wrangle" in the README), **archive** to
   `docs/wrangle/archive/<date>/` and start fresh, or **stop**. Never
   overwrite silently.
3. **Dirty tree.** If `git status --porcelain` is non-empty, warn — the user
   may lose track of which files wrangle wrote — and offer to stop.
4. **Size.** `git ls-files | wc -l`. Over ~2,000 tracked files, use an
   `Explore` agent for the first enumeration (tree, entry points, manifests)
   and read the highest-leverage files yourself. Record what was read and
   what was skipped in `README.md`.
5. **Read the templates.** All of `templates/` — they are short, and
   knowing every field up front tells you what to look for on each read.

## Phase 1 — Learn (read-only)

### Order

Fill the templates in this order. The first two decide how you read
everything after them.

1. **`01-platform.md`** — what the code is. Language mix from
   `git ls-files`, every manifest, toolchain pins, every runnable thing,
   every dev-loop command and its source. CI workflows are usually the most
   truthful record of how the repo really builds and tests; when they
   disagree with the README, the template has a row for it.
2. **`02-conventions.md`** — how the code is written. Tool configs first
   (what a machine enforces is a rule), then counts: classify every tracked
   file name with the template's awk snippet; read a stratified sample of
   source files (at least two per top-level source directory, the newest
   and the oldest by `git log --follow --diff-filter=A` — without
   `--follow` a rename reads as the add) and count identifier habits;
   read the last 50 commit subjects and the remote branch names.
   Where two schemes coexist, date them and say which way the code is
   moving. Ground each recipe in a real commit that made that kind of
   change.
3. **`03` → `15`** — layout, startup, architecture, data model, data layer,
   UI, infrastructure, auth, integrations, tests, build/deploy,
   dependencies, smells. For each, read enough source to make a verified
   claim, then fill the template.
4. **`questions.md`** — collected as you go, not reconstructed at the end.
   Number them Q1, Q2… in the order raised. Put intent and history
   questions ("is the legacy export path still used?") under "Only a person can
   answer".
5. **`README.md`** — last of the deep docs: headline, coverage, read counts.
6. **`project-map.md`** — compress the docs into the map. Under 200 lines.
   The frontmatter (`wrangled_at`, `wrangled_on`, `platform`, `languages`)
   is line 1. The "Write code like this" section is the most important one
   in the file: it is what makes every later session's code match this
   repo.

Then run the completeness check, and land (see **Landing**) every file
Learn wrote, plus both paths of anything it archived:

```bash
bash .claude/skills/land/land.sh auto --skill wrangle --title "Learn: <scope>" -- docs/wrangle/<each file> .claude/context/project-map.md
```

The deep docs land by themselves; `project-map.md` goes up as a PR this
skill never merges.

### Mid-audit stops

- **Something dangerous** — a committed secret, a trivially exploitable
  path. Stop, tell the user immediately, resume after they decide. Record
  the secret's location, never its value.
- **No source docs at all** (no README, no CLAUDE.md) — keep going; you
  just can't cite intent. Say so in the README headline.

### Learn chat response

Short. The docs are the artifact.

```markdown
# 🪢 Wrangle — Learn complete

> **Headline.** <same sentence as the README.>

**Learned:** <platform> · <languages, biggest first> · <framework(s)> ·
<package manager>. Conventions are <tool-enforced | habit-only | mixed> —
<one line>.

**Wrote:** <N> docs under [`docs/wrangle/`](docs/wrangle/README.md) and
[`.claude/context/project-map.md`](.claude/context/project-map.md), which
every session loads on start once its PR merges. Completeness check:
<clean | N hits, all quoted snippets>.

**Landing:**
- Landed: PR #N merged — `docs/wrangle/`
- PR: #N open, never merged by this skill — `project-map.md`

**The three things most worth knowing:**
1. <terse, specific, cited>
2. <terse, specific, cited>
3. <terse, specific, cited>

**Questions only you can answer:** <the "Only a person can answer" items,
one line each — or "none">

Phase 2 (Ready) fills the project's setup files from this and runs the dev
loop. Say "go" to see the proposals, or read the docs first.
```

## Phase 2 — Ready (consent-gated)

Only after the user says go. Ready turns what Learn found into a project
that is set up to develop in: setup files filled, every runnable thing
stamped, the dev loop proven to run.

### Ready targets

Work only the targets that exist in this project or have a template to
create them from. Each row says where its content comes from and who owns
it. **Routed** targets belong to another skill: hand off, don't duplicate.

| Target | Fill from | Rule |
|---|---|---|
| `CLAUDE.md` | 01, 02, 03, 05, 06, 09, 12, 13, 15 | Replace `{{…}}` placeholders section by section: What this is, Platform, Tech stack, Commands, Toolchain pinning, Folder layout, Schema ownership / registry, Gated files, Local dev, Environment variables, Test infrastructure, Deploy, Conventions, Pause points. **Leave Vision and Goal** — they are the user's to set (`/plan`); mark them `todo` in readiness. No `CLAUDE.md` at all → create it from the Element's `seed/CLAUDE.md.template` (installed projects: the user's Element checkout), then fill it. |
| `.claude/rasa-deployment.md` | 01, README | Fill **Project** and **Platform** from the code. **For** and **Goal** are a person's answer — ask, don't infer. |
| `.claude/runtimes/<name>.md` | 01, 04, 09 | One per row of 01's "Runnable things", copied from `.claude/runtimes/_template-<kind>.md`. Commands only as cited in 01; `env.required` by name from 09. Then run `/runtime check <name>` and record its verdict. |
| `.claude/clouds/<name>.md` | 09, 13 | One per deploy surface, copied from `.claude/clouds/_template.md`. |
| `.claude/bookmarks.md` | 02, 03, 04, 05, 06, 15 | Replace the placeholder bullets with real `path:line` pointers: entry points, seams, schema, sharp edges, the test to copy, the recipes' anchor files. |
| `.claude/environments.json` | 09, 13 | Propose environments matching what the project actually has. **Never** give an environment that deploys to production a class other than `prod` — `class` decides deploy direction. |
| `.claude/vocabulary-overrides.md` | 02, 13 | Only if the project uses a term differently from `.claude/vocabulary.md` (its own versioning scheme, its own word for a release). Otherwise `current`. |
| `.claude/done-gate.md` | 01, 12 | Its gates name commands that live in `CLAUDE.md`. Check each gate has one; propose edits only where the project's real gate differs. |
| `.env` values | — | **Routed to `/secrets`.** Values never pass through this session. |
| `env/stamps/` | 09 | **Routed to `/import-env`** when an `.env` exists. |
| `build/pipeline-config.toml` | 13 | **Routed to `/setup-deploy`**, handing it 13's findings. |
| `docs/glossary.md` | 02, 06 | **Routed to `/glossary`**, offered once. |

### How each file is filled

1. **Propose before writing.** For each target, show the diff (or the new
   file) and the docs each line came from. Ask per file. "All of them" is a
   fine answer if the user gives it; assuming it is not.
2. **Placeholders only.** In an existing file, replace `{{…}}` placeholders
   and the template's "Examples to delete" blocks. Never rewrite prose a
   person wrote. If a populated section contradicts the findings, show
   both and ask — don't pick.
3. **Unknowns stay visible.** A field the docs marked `unknown — Q<n>` is
   written as a `{{…}}` placeholder naming the question, not guessed.
4. **Record every target** in `readiness.md`, including the declined and
   routed ones.

### Running the dev loop

After the files, with consent — and say plainly what running will do
(install fetches from the network and writes dependency folders; build
writes artifacts; tests may need services running):

1. Run 01's commands in order — install, build, test, lint, type-check —
   from the repo root, each with a timeout. Then start the run command,
   wait for 04's ready signal, and stop it.
2. Record each command's real exit code, duration, and first failing line
   in `readiness.md`. Update the "Verified" column in `01-platform.md` and
   the Commands table in `project-map.md` to match.
3. **A failure is a finding, not a task for Ready.** Do not edit code to
   make a command pass. If the cause is setup (missing `.env`, a service
   not running, wrong toolchain version), name the fix and the skill that
   does it. Anything else goes to Tidy.

Then set the verdict by the rule in the readiness template, run the
completeness check again, and land every file Ready wrote — the approved
setup files, `readiness.md`, and the `01-platform.md` / `project-map.md`
updates:

```bash
bash .claude/skills/land/land.sh auto --skill wrangle --title "Ready: <verdict>" -- docs/wrangle/readiness.md docs/wrangle/01-platform.md .claude/context/project-map.md <each setup file written>
```

`readiness.md` and `01-platform.md` land by themselves. `CLAUDE.md` and
everything under `.claude/` go up as one PR this skill never merges — the
user reviews the setup there, which is the point: per-file consent decided
what was written, the PR decides what is kept.

### Ready chat response

```markdown
# 🪢 Wrangle — Ready: <READY | READY WITH GAPS | NOT READY>

> <one sentence: the reason, naming the blocking item if any>

**Dev loop:** install <✓|✗> · build <✓|✗|n/a> · test <✓ N passed|✗> ·
lint <✓|✗|n/a> · run <✓|✗|n/a>

**Setup files:** <N filled> · <N created> · <N routed> · <N declined> ·
<N todo> — [`docs/wrangle/readiness.md`](docs/wrangle/readiness.md)

**Landing:**
- Landed: PR #N merged — `readiness.md`, `01-platform.md`
- PR: #N open, never merged by this skill — the setup files

**Still needs you:**
1. <item — and the command, e.g. `/secrets`>

Phase 3 (Tidy) is ready when you are.
```

## Phase 3 — Tidy (consent-gated)

Only run Tidy after the user explicitly asks for it.

### What goes in the plan

Tailor the plan to what Learn and Ready actually found. Don't generate a
generic checklist. Group items by tier:

- **Tier 1 — Quick wins, low risk.** Mechanical or near-mechanical
  cleanups the user can approve in one read:
  - Remove commented-out code (with `file:line` citations).
  - Remove obvious dead code (verified unreachable, not "I think unused").
  - Delete stale TODO/FIXME comments that have been resolved.
  - Fix trivially broken or unused imports.
  - Bring stragglers in line with a convention 02 found clearly winning —
    only where a configured tool already enforces it, or the user agrees.

- **Tier 2 — Targeted reviews worth doing.** Non-trivial but bounded. Each
  is a candidate for a follow-up `/audit` or `/plan`:
  - "The auth flow has three branches that diverge at `auth.ts:142` — worth
    a focused audit."
  - "Data layer mixes ORM and raw SQL — worth deciding on one."
  - A dev-loop step that failed in Ready for a reason that isn't setup.

- **Tier 3 — Bigger questions for the user.** Things that need human
  judgment before any plan can form:
  - "Is the legacy `/v1` API still used? If not, we can carve it out."
  - "Two naming schemes and no clear winner — which one is the rule?"

- **Open offers.** A short list of "do you want me to dig into X?" prompts
  from what Learn surfaced, plus: "Anything you're worried about, confused
  by, or want to understand better? Tell me and I'll take a look."

### Plan output shape

Render in chat (this is a plan, not a doc — it changes as the user
responds):

```markdown
# 🪢 Wrangle — Tidy plan

Tailored to what Learn and Ready found. Nothing here runs without your
explicit go-ahead, item by item.

## Tier 1 — Quick wins

- [ ] **<short claim>** — <one-line why, with file:line>. Effort:
  <S/M>. Risk: <low/none>.
- …

## Tier 2 — Targeted reviews

- [ ] **<short claim>** — <one-line why>. Suggest: `/audit <target>`
  or `/plan <topic>`.
- …

## Tier 3 — Questions for you

- **<question>** — <why it matters; what changes based on the answer>
- …

## What else can I look at?

- <area from Learn, one line>
- <area from Learn, one line>

Or — anything you're worried about, confused by, or want to understand?
Name it and I'll take a look.

---

**To act on Tier 1**: tell me which items (e.g. "all of them", "items 1, 3,
5"). I'll apply them and open a PR I never merge, so you review the diff
there.

**To go deeper on Tier 2**: name the item and I'll route it through
`/audit` or `/plan`.

**To make this stick**: say "file them" and I'll put Tier 1 and Tier 2 into
`tasks/triage/`, so the work can be picked up later — by you or by an
agent — instead of living in this conversation.
```

### Filing the plan (consent-gated)

**Only when the user asks.** A rendered plan is not delegable work: it
cannot be picked up by `/auto-task`, it does not appear in `/backlog`, and
it is gone when the session ends. Filing executes nothing. It converts
"here is what I found" into "here is what someone could do".

1. **Use the allocator, never hand-written ids.** Run
   `bash .claude/skills/land/land.sh sync` first: ids come from the local
   ledger, and a stale one hands out an id the trunk already used. Then,
   per item:

   ```bash
   .claude/bin/task new --type upkeep --by <who> "<the item's short claim>"    # Tier 1
   .claude/bin/task new --type inquiry --by <who> "<the item's short claim>"   # Tier 2
   ```

   That files a stub into `tasks/triage/` — a real `created` stamp and a
   `tasks/history.tsv` line — with a collision-safe id. A Tier 1 cleanup is
   `upkeep` (it changes no outcome); a Tier 2 review is an `inquiry` (its
   deliverable is an answer). `<who>` is resolved as `task/SKILL.md` "Who
   is acting" says. Hand-writing task files races the id allocator.

2. **Filing does not link the work.** `bin/task new` leaves the
   `/task-enforce` current-task pointer alone. If the user said to start on
   one, it needs a phase first (`/task` graduate), then
   `.claude/bin/task start <id>` and `task-enforce.sh set <id>`.

3. **Fill in the body** from the plan item: the one-line why, the
   `file:line` citations, the effort/risk estimate, and a cross-reference
   to the `docs/wrangle/<area>.md` it came from, so the task carries its
   own evidence. A stub that says only "remove dead code" is not delegable.
   Then run `.claude/bin/check-tasks --fix` (I-34).

4. **Tier 3 is NOT filed.** Those are decisions, not work. A question filed
   as a task looks like something an agent can close, and it is not.

5. **Land them** (see **Landing**), naming each filed task file plus
   `tasks/history.tsv` and any ledger file `check-tasks --fix` changed. All
   docs class, so they land by themselves:

   ```bash
   bash .claude/skills/land/land.sh auto --skill wrangle --title "File plan: <N> items" -- tasks/triage/<each id>.md tasks/history.tsv
   ```

6. **Report the ids, the count and the landing line**, so the user can run
   `/backlog` and see them immediately.

### Applying Tier 1 items

When (and only when) the user picks specific Tier 1 items:

- Apply them to the working tree.
- **Land them as a PR, never a merge.** Source files are code class, so
  this opens a PR this skill never merges; the user reviews the diff there:

  ```bash
  bash .claude/skills/land/land.sh auto --skill wrangle --title "Tier 1: <summary>" -- <each file changed>
  ```
- Render a short summary: what changed, what was skipped, and the landing
  line.
- If a "quick win" turns out to be non-trivial once you start, **stop and
  surface it** — move it to Tier 2. Don't expand scope silently.

## Style rules

- **Imperative, specific, cited.** "Remove the commented block at
  `src/foo.ts:42-58`." not "consider cleaning up old code".
- **Code snippets ≤15 lines, always cited as `path:line`.**
- **Emoji are load-bearing.** 🪢 marks wrangle output. Don't sprinkle
  others.
- **Bold the claim, then dash, then the reason.** `- **Claim** — reason.`
- **Tables in the docs, lists in the plan.** The templates are tabular
  because they are looked up; the Tidy plan is a list because it is acted
  on.
- **No "let me know if you have questions" sign-offs.** End on the last
  actionable section.

## What you must NOT do

- **Don't write outside the phase's allowlist.** Learn: `docs/wrangle/` and
  `.claude/context/`. Ready: approved setup files and `readiness.md`.
  Tidy: picked items.
- **Don't skip a template or invent a shape.** Every output is filled from
  its template.
- **Don't guess to fill a field.** `unknown — Q<n>` is a correct answer. A
  confident wrong value in `project-map.md` is loaded into every future
  session.
- **Don't call a habit a rule.** A convention without a count is an
  impression. A config nothing runs is not enforcement.
- **Don't rewrite human prose.** Ready fills placeholders. A populated
  section is the user's.
- **Don't infer intent.** Vision, Goal, owner, "who is this for" — ask.
- **Don't read secret values.** Not from `.env`, not from config, not from
  CI. Names only; values go through `/secrets`.
- **Don't fix code in Ready.** A failing command is a finding.
- **Don't auto-run the next phase, auto-file the plan, or apply Tier 1 en
  masse** without the user saying so.
- **Don't commit or push by hand.** `land.sh auto` lands what each writing
  step wrote; name only those files.
- **Don't expand scope unilaterally.** Outside-scope findings go in the
  README's adjacent observations.
- **Don't replace `/audit` or `/plan`.** Wrangle covers the whole repo at a
  coarse grain. For a focused slice, route to `/audit`. For new work,
  `/plan`.

## Edge cases

- **Repo is huge.** `Explore` agent for the first enumeration; read the
  highest-leverage files yourself; record read vs. skipped in the README.
- **Monorepo with several platforms.** One `01-platform.md` with a row per
  package; conventions per package where they differ (a section per
  package in `02-conventions.md`). `platform:` in the map is a `+` list.
- **Prior wrangle exists.** Phase 0 step 2 — update in place, archive, or
  stop. An archive move is docs class and lands with Learn: name both the
  old and the new path.
- **Working tree is dirty.** Warn before writing; offer to stop.
- **The Element's setup files are missing** (no `.claude/runtimes/`
  templates, no `CLAUDE.md`). Ready says so in `readiness.md` and creates
  only what it has a template for; it does not run `bin/init`.
- **A dev-loop command hangs.** Kill it at the timeout and record
  `timed out after Ns` — that is the result.

## When NOT to use this skill

- **You already understand the codebase** → `/audit` for a focused slice
  or `/onboard` for a guided walkthrough of a documented project.
- **You want a focused review of one feature or directory** → `/audit`.
- **You're designing new work** → `/plan`.
- **You're reconciling docs that already exist** → `/update-docs`.
- **You're setting up deploys** → `/setup-deploy` (Ready routes there).
- **You're reviewing a PR** → `/review` or `/code-review ultra`.
- **You want to fix things without a plan stage** → describe what to fix
  directly.

## What "done" looks like

- **After Learn:** `docs/wrangle/` holds a filled file for every area that
  exists, `questions.md` and a README with a coverage row for every area;
  `.claude/context/project-map.md` exists, under 200 lines, with
  frontmatter. The completeness check is clean. The docs are landed on the
  trunk; the map is in an open PR this skill never merges. Every later session loads
  the map and writes code that matches the repo's conventions.
- **After Ready:** every setup target has a status in `readiness.md`;
  approved files are filled; every runnable thing has a runtime stamp; the
  dev loop has real exit codes; the verdict is stated; `readiness.md` is
  landed and the setup files are in an open PR for the user to review. The
  user knows exactly what is left for them.
- **After Tidy (if run):** a tailored plan in chat; picked Tier 1 items in
  an open PR this skill never merges; filed items landed in `tasks/triage/`
  and reported by id.
