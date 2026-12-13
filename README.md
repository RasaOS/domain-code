# rasa.domain.code (formerly claude-kit)

The RasaOS **Domain · Code** Element. A portable foundation for
engineering work — skills, rules, and templates that work across any
repo, any language, any platform. Loaded by the rasa-kernel at install
time per the Connection Contract (canon Spec §6).

**Aliases:** `claude-kit` (legacy), `rasa-domain-code` (transition).
**Canonical name:** `rasa.domain.code`.
**Repo:** `github.com/RasaOS/domain-code`. (`ChazzCoin/claude-kit` was
the pre-RasaOS upstream this Element was renamed from.)
**Source of truth for behaviour:** `~/rAI/rasa-os/canon/` (LOCKED v1.3.0).

The README below is the original `claude-kit` README, preserved for
the content surface (skills, modes, agents, rules, build pipeline)
this Element ships. Only the structural shape (file/folder names per
the Element primitive) was locked to canon vocabulary in the
2026-05-22 drift-fix pass. See `~/rAI/rasa-os/DRIFT_REPORT.md` for
the audit trail.

**Version:** 0.54.0 — see `CHANGELOG.md`.

---

## The task system (from 0.53.0)

The task lifecycle this Element installs is **`rasa.module.tasks` v1.0.0**,
vendored byte-identical (`vendored.json` pins every file's sha256, and
`bin/check-manifest` fails on an edit in place):

| installs to | what it is | owner |
|---|---|---|
| `.claude/task-rules.md` | the lifecycle spine — seven stage directories, no `status:` field | the module |
| `.claude/bin/task`, `.claude/bin/check-tasks` | the twelve lifecycle verbs, and the validator | the module |
| `.claude/task-templates/` | one body template per task type | the module |
| `.claude/skills/{task,backlog,roadmap}/` | the three task skills | the module |
| `.claude/code-task-rules.md` | the engineering extension: PR flow, hotfixes, gated files, postmortems | this Element |
| `.claude/done-gate.md` | what *done* means here — seeded once, then the project's | the project |
| `tasks/` — ROADMAP, intake, `history.tsv`, `tasks.config.yml`, the seven stages | the ledger | the project |

In this domain `review/` is an open PR and `completed/` is a passed
done-gate plus a merged PR. Every move is `.claude/bin/task <verb>`.

## Flows and galt crews

The development order — understand → audit → plan → spec → develop → build
→ test → pr → review → merge → deploy — is the **`ship-task`** flow, the
same stages in the same order as a galt crew's `software` flow. `rasa.core`
(0.4.0+) runs it and enforces its gates: no step before its prerequisites,
none without evidence, and no merge without a person (or the project's
integrator) on the merge record.

| installs to | what it is |
|---|---|
| `.rasa/flows/domain-code/ship-task/FLOW.md` | the flow; run with `/flow ship-task` |
| `.claude/crew/leads/code.md` | the galt crew lead: one request = one task = one `ship-task` run |
| `.claude/crew/members/{auditor,builder,tester,reviewer}.md` | galt's members, reading this Element's project map, ledger and done-gate |

`rasa.core` is a required Element. Install it with this one:
`bin/init --with-core <rasa.core checkout> <project>`. Without it the flow
installs but nothing can run it, and `bin/init` says so.

## Updating an installed project

Re-running this Element's `bin/init` is the update path: it is
manifest-driven, honours `overrides[]` in `.claude/rasa.lock.json`, never
overwrites a seeded file that exists, and restamps the pin. From 0.53.0 it
also **migrates a pre-1.0 task ledger** (`bin/migrate-ledger`, wrapping the
module's `bin/migrate-tasks`): statuses become directories, categories
become types, created / created_by / completed_by are read from git, and the
ROADMAP is normalized. It runs only when `tasks/` has no uncommitted changes,
leaves the result uncommitted, and writes `tasks/MIGRATION-REVIEW.md` with
every judgement it could not make.

> **Not yet for existing installations.** Do not upgrade an installed
> project to 0.53.x or 0.54.0. The ledger shape changed, and tools outside this
> Element that read or write task frontmatter directly (a board, a
> dispatcher) have not been updated for it. Existing installations stay on
> the version they have until a later release opens the upgrade; new
> installations are unaffected. See CHANGELOG v0.53.1 and v0.54.0.

Once it opens, `/sync` does it with a plan first and a decision on every
locally edited file (`/sync-all` for hands-off); a project whose `/sync`
predates the canonical lockfile runs a fresh clone's `bin/init` once.

---

## Original claude-kit README

A portable foundation for Claude Code projects — skills, rules, and
templates that work across any repo, any language, any platform.

> **Why this exists.** Iteration never stops. When a skill or process
> rule gets better in one project, every project should benefit.
> claude-kit is the central source of truth; projects pull from it
> via the `/sync` skill or bootstrap from it via `bin/init`.

---

## What's in the kit

```
claude-kit/
├── kit/                          # synced into target's .claude/ and build/, tests/, etc.
│   ├── skills/                   # slash commands
│   │   ├── audit/                #   universal
│   │   ├── …                     #   (more universal)
│   │   └── ios-release/          #   iOS-specific (prefix marks scope)
│   ├── modes/                    # drives — voice that primes appetite
│   │   ├── README.md
│   │   ├── task.md
│   │   └── cleanup.md
│   ├── task-rules.md             # universal execution rules
│   ├── migration-rules.md        # database migration conventions
│   ├── pipeline-rules.md         # CI/CD pipeline conventions (platform-agnostic)
│   ├── test-rules.md             # test stamp model + suite-as-gate conventions
│   ├── env-rules.md              # env-var stamp model + profile convention + secret discipline
│   ├── build/                    # deploy pipeline scaffolding
│   │   ├── deploy                #   universal entry point (executable)
│   │   ├── stages/               #   ordered stage scripts (10..50)
│   │   ├── gates/                #   reusable checks (git-clean, approval, ...)
│   │   └── environments/example/ #   per-env template (env.sh + deploy.sh)
│   ├── tests/                    # test scaffolding
│   │   ├── suites/               #   named test suites (pre-deploy, etc.)
│   │   ├── stamps/               #   kit-shipped test stamps (e.g. container-greenlight)
│   │   ├── container/            #   container greenlight scripts
│   │   └── scripts/              #   fallback test scripts (no native framework)
│   ├── ios-task-rules.md         # iOS platform extensions
│   ├── web-task-rules.md         # web platform extensions (placeholder)
│   ├── ios-conventions.md        # iOS architectural reference
│   └── task-template.md          # spec template for new tasks
├── bootstrap/                    # one-time files (init only, never synced)
│   ├── CLAUDE.md.template
│   ├── PHASES.md.template
│   ├── ROADMAP.md.template
│   ├── AUDIT.md.template
│   ├── pact.md.template          # working-relationship contract
│   ├── welcome.md.template       # session-start landing file
│   ├── wont-do.md.template       # anti-feature list
│   ├── playlists.md.template     # curated skill chains
│   ├── bookmarks.md.template     # path:line treasure map
│   ├── MIGRATIONS.md.template    # database migrations log template
│   ├── TESTS.md.template         # test stamp registry template
│   ├── ENV.md.template           # env-var rollup template
│   ├── pipeline-config.toml.template  # project pipeline config
│   ├── deploy-log.md.template    # appended-to log of every deploy
│   └── rasa.lock.json.template   # the install's pin + overrides[]
├── bin/
│   └── init                      # bootstrap a target project
├── MANIFEST.json                 # what files this kit ships
└── README.md                     # this file
```

**`kit/`** = synced files. Improvements here propagate to every
project that runs `/sync`.

**`bootstrap/`** = one-time files. Init copies them once if they
don't exist; they belong to the project after that and never get
overwritten. `migrations/MIGRATIONS.md` is created at init as a template
that projects fill with their migration execution log.

**`migrations/`** = folder structure for database migration scripts (SQL,
Python, JavaScript, etc.), managed by the project. See `migration-rules.md`
for conventions on naming, format, idempotency, and logging.

**`build/`** = platform-agnostic deploy pipeline. Universal vocabulary:
**stages** (numbered scripts in `build/stages/`), **gates** (reusable
checks in `build/gates/`), **args** (`--env`, `--tag`, `--skip-tests`,
etc.), and **environments** (one folder per env under `build/environments/`,
each with `env.sh` + `deploy.sh`). The entry point is `./build/deploy
--env=<env>` — `--env` is always required, never defaulted. After
`/setup-deploy` fills in the project-specific commands, deploys are
dumb shell calls — no AI reasoning at run time. See `pipeline-rules.md`.

**`tests/`** = first-class test infrastructure. Tests live where their
native framework wants them (XCTest in Xcode, jest alongside source,
pytest in `tests/`, scripts under `tests/scripts/`); the kit references
them via **stamps** (`tests/stamps/<dated>.md`) with frontmatter declaring
where the test lives and how to run it. **Suites** (`tests/suites/<name>.md`)
group stamps into pipeline gates — `30-test.sh` runs the suite matching
the deploy env. Container projects get a built-in **greenlight** pattern
(validate → run-local → check-logs) under `tests/container/`. See
`test-rules.md` for the stamp model.

**`env/`** = environment-variable registry. One YAML-frontmatter stamp
per env var under `env/stamps/`, recording `var_name`, `group`,
`required`/optional, `purpose` (connection / credential / feature-flag /
config / secret / url / derived), `used_by` (which runtime/cloud stamps),
and `environments` (which profiles set it). **No values** — only
metadata. `env/ENV.md` is a human-readable rollup grouped by domain
(database, auth, external-apis, etc.). Profile files at project root
follow the kit's dotenv convention: `.env-template` (committed
reference), `.env` (local), `.env.test`, `.env.staging`, `.env.production`.
Use `/import-env` to bulk-parse an existing `.env*` into stamps. See
`env-rules.md` for the full model.

### Platform-prefix naming convention

The kit uses **filename prefixes** to mark platform scope:

| Pattern | Scope | Example |
|---|---|---|
| no prefix | Universal — every project | `task-rules.md`, `skills/audit/` |
| `ios-*` | iOS-specific | `ios-task-rules.md`, `skills/ios-release/` |
| `web-*` | Web-specific | `web-task-rules.md`, `web-conventions.md` |
| `python-*` | Python-specific (future) | `python-task-rules.md` |
| `android-*` | Android-specific (future) | `android-task-rules.md` |

**Important:** the prefix is a **discovery hint, not a gate.** Every
project that runs `bin/init` pulls *everything* — universal files
plus all platform-prefix files. The prefix tells Claude which files
are relevant to the current work. So an iOS project where Claude is
working on the HTTP layer can naturally read `python-task-rules.md`
to understand the API conventions on the other end.

This makes multi-platform projects (e.g., a monorepo with iOS + web,
or an iOS app talking to a Python backend) work without `--platform`
flags — every project installs everything; each work session reads
the prefix files that apply.

The universal `task-rules.md` documents this convention at the top
so every Claude session is aware of it.

---

## Skills shipped

Run `/skills` inside any project after init to see the live list.
Current set, grouped by intent:

### Universal — read & assess

Read-only: answer "what is this?" / "what's the state?" / "what's the
surface?" without touching the working tree.

| Skill | Purpose |
|---|---|
| `/audit` | Two-part architectural read; saves to `docs/audits/` |
| `/review` | Senior line-by-line peer review of a given area |
| `/wrangle` | Learn an unfamiliar codebase from a template per area (platform, conventions, architecture, …) into `docs/wrangle/` and `.claude/context/project-map.md`, then fill the project's setup files and prove the dev loop runs |
| `/status` | Quick "where do things stand right now" snapshot |
| `/dashboard` | Live HTML project dashboard — production, git state, tasks, PRs, activity, warnings |
| `/onboard` | Guided onboarding for new contributors |
| `/skills` | List every locally-defined skill |
| `/backlog` | Forward-looking task list, grouped by phase |
| `/roadmap` | Per-phase view including completed work |
| `/build` | BUILD phase — `./build/build` runs the one build stage from a clean tree and records the commit + artifact fingerprint; compile-check fallback when no pipeline |
| `/test` | TEST phase — `./build/test` tests that recorded build: gate suite, then e2e with runtimes started, health-checked, always stopped; `/test add` wires a test into the suite that gates |
| `/run` | Toolchain-detecting launcher |
| `/schema-check` | Cross-platform schema mirror reconciliation |
| `/scope-check` | Reality-check planned-change surface area vs estimate |
| `/blast-radius` | Pre-mortem the surface a destructive change touches |
| `/glossary` | Generate or sync `docs/glossary.md` from code + docs |
| `/export-project` | Single beautifully-formatted project summary doc |

### Universal — plan & scope

| Skill | Purpose |
|---|---|
| `/plan` | Socratic roadmap-planning partner |
| `/mvp` | Define minimum shippable+marketable for a new app/feature |
| `/prototype` | Rapid R&D mode in a `proto/<slug>` branch |
| `/spec-phase` | Expand every stub in a phase to a spec; propose order |
| `/task` | Per-task action skill (file, move, expand) |
| `/instruct` | Convert human instructions into an atomic AI instruction recipe |
| `/brainstorm` | Resume or start a tradeoff session at `.claude/tradeoffs/<topic>.md` |
| `/stuck` | Socratic unblock-the-human partner |
| `/validate` | Re-review a finished plan/spec/recipe, fill every gap, repeat until two consecutive clean passes with varied lenses; short / medium / long tiers |

### Universal — autonomous execution

Hands-off variants — decide everything, ask nothing, flag every
assumption, stop only at hard gates. Shared contract in
`autonomy-rules.md`.

| Skill | Purpose |
|---|---|
| `/auto-task` | Autonomous `/task` — file and fully spec a task without questions |
| `/auto-phase` | Autonomous `/spec-phase` — expand every stub in a phase to a full spec |
| `/auto-develop` | Autonomously implement a task spec — write the code, run the build |
| `/auto-test` | Autonomously write and run the tests for a task or feature |

### Universal — capture & reflect

Durable records — each writes to a typed location under `docs/`.

| Skill | Purpose |
|---|---|
| `/decision` | ADR drafter for real architectural calls |
| `/postmortem` | Incident postmortem drafter |
| `/regret` | Architectural hindsight (distinct from postmortem) |
| `/lessons` | Per-task introspection; writes to `docs/notes/` |
| `/retro` | Longitudinal retrospective over a date window |
| `/handoff` | Snapshot in-flight context; updates `.claude/welcome.md` |
| `/codify` | Capture a session-emerged rule into CLAUDE.md or kit rules |

### Universal — ship

| Skill | Purpose |
|---|---|
| `/release` | End-to-end production release orchestrator (delegates to platform skills) |
| `/setup-deploy` | Interactive walkthrough that fills `build/` and `tests/` with project-specific deploy commands |
| `/environment` | Read and manage the `.claude/environments.json` registry; switch the current environment |
| `/runtime` | Preflight `.claude/runtimes/<name>.md` stamps — env + dependency checks, READY / NOT-READY verdict |
| `/secrets` | Provision secret values into `.env` without the AI ever seeing one |
| `/import-env` | Parse an existing `.env*` file into env-var stamps under `env/stamps/`; one question per new var |
| `/export-env` | Generate `.env-template` (or per-profile / per-runtime variant) from `env/stamps/`; inverse of `/import-env` |

### Universal — coordination & hygiene

| Skill | Purpose |
|---|---|
| `/sync` | Reconcile this project's `.claude/` with claude-kit |
| `/update-docs` | Reconcile core docs against reality |
| `/inbox` | Multi-dev messaging plus personal scratchpad |
| `/contract` | System-contract registry — version, lock, and ledger for schemas, endpoints, and system docs |
| `/push` | Commit and push the working tree in one step — no questions; branches off the trunk |
| `/open-pr` | Hand a task from build to review — branch, commit, push, the §10 PR with its merge manifest (tasks, phase, release, merge method, what runs on merge) filled from the ledger, `task submit`; refuses a PR the spec does not support |
| `/auto-merge` | When enabled, merge opted-in PRs unattended (the `auto-merge` label plus `merge: auto`, CI green, mergeable, dependencies merged) through `/peer-review`, then carry out the manifest's `on_merge` for non-prod targets only; prod and releases are queued for a person. Owns the PR template and `pr-manifest.sh` |
| `/land` | Get a skill's outputs onto the trunk by class, always from the latest trunk: doc outputs (audits, decisions, retros, handoffs, the task ledger) land by themselves through a verified, CI-gated, pinned PR; code, and anything agents load as instructions, goes through a PR the skill never merges. Also `sync`, and the guard that keeps the trunk PR-only for Claude |
| `/reconcile` | Clean the task ledger against reality — merged PRs passed through the done-gate, closed PRs rejected, ready PRs submitted automatically; stale work proposed for park/close in one batch; one ledger PR |
| `/save` | Mid-session state-save for an active thread of work |
| `/load` | Rehydrate context from the most recent `/save` snapshot |
| `/auto-save` | Toggle session-lifecycle auto-save hooks — in-session merges, pre-compaction archive |
| `/git-guard` | Toggle git-hygiene lockdown — auto-capture WIP, surface abandoned work, block trunk commits |
| `/task-guard` | Toggle the change-audit rule — every code/config commit gets a linked task, auto-stubbed if missing, ledgered |
| `/install-hook` | Install, remove, or list Claude Code event hooks in a settings file |

### Universal — kit-level meta

Push improvements back upstream so every project benefits.

| Skill | Purpose |
|---|---|
| `/new-skill` | Scaffold a new skill following the kit's canonical conventions |
| `/contribute` | Package a local kit-file edit as a PR back to claude-kit |
| `/rule-promote` | Find rules duplicated across projects; propose for kit graduation |
| `/lint-kit` | Lint the kit for platform-specific drift in universal files |

### Universal — drive

Modes shape Claude's *appetite* for the work — what to want, what
feels wrong when off-track. Drives, not filters. See
[kit/modes/README.md](kit/modes/README.md) for the concept.

| Skill | Purpose |
|---|---|
| `/mode` | Switch, end, or report the current work mode (`task` / `cleanup` / `normal`). Stats persist across sessions in `.claude/mode-stats.md`. |

### Platform-specific

| Skill | Scope | Purpose |
|---|---|---|
| `/ios-release` | iOS | Archive + export + validate + upload to TestFlight via xcodebuild + altool |

---

## Bootstrapping a new project

### Greenfield (new repo)

```sh
git clone https://github.com/ChazzCoin/claude-kit /tmp/claude-kit
/tmp/claude-kit/bin/init /path/to/your/new/project
cd /path/to/your/new/project
```

The init script reads `MANIFEST.json` and installs everything it
declares — there is no hardcoded file list in the script itself. Each
entry is applied by its policy:

1. **Kit-managed files** — skills, modes, agents, the rule files, the
   `build/` pipeline scaffold, and kit test scripts are mirrored into
   `.claude/`, `build/`, and `tests/`. `/sync` updates these later.
2. **One-time bootstrap files** — created **only if they don't already
   exist**, never overwritten by `/sync`: `CLAUDE.md`,
   `tasks/{PHASES,ROADMAP,AUDIT}.md`, the primitive layer
   (`.claude/pact.md`, `welcome.md`, `wont-do.md`, `playlists.md`,
   `bookmarks.md`), the stamp templates under `.claude/clouds/`,
   `.claude/runtimes/`, `.claude/tests/`, plus `settings.json`,
   `env/ENV.md`, `build/pipeline-config.toml`, and more.
3. **`.claude/rasa.lock.json`** — stamped with the Element's commit SHA so
   `/sync` knows what to compare against, plus `overrides[]` — the
   files this project has deliberately diverged on.
4. **Scaffold directories** — empty output destinations the kit's
   skills write to (`tasks/`, `docs/`, `env/`, …), each with a
   `.gitkeep`.
5. Prints next steps (fill in the `CLAUDE.md` placeholders, declare the
   project's `## Platform`).

`MANIFEST.json` is the single source of truth: adding a kit file is a
one-line manifest edit, picked up by both `bin/init` and `/sync`.
`bin/check-manifest` guards the manifest against drifting from the tree.

### Existing project

Same command — `bin/init` is safe on existing projects because it
preserves any file that already exists. After running, run `/sync` to
diff your local `.claude/` against the kit and pull the parts you want.

```sh
/tmp/claude-kit/bin/init .
# review what changed
git diff
# fill in CLAUDE.md placeholders
# commit
```

---

## Integrating into an existing project (agent-friendly)

If you're a Claude agent already working in a project that has its
own `.claude/`, `tasks/`, and `CLAUDE.md` — and you want to bring
the kit in without losing project-specific work — follow this exact
flow. Designed to be runnable on a single read of this section, no
prior kit knowledge required.

### What `bin/init` will do to an existing project

The table below shows the **policy classes** — `MANIFEST.json` is the
authoritative, complete list, and every kit file falls into one of
these policies. `bin/init` never overwrites a project-content file that
already exists.

| File / dir | Policy | What you should know |
|---|---|---|
| `.claude/skills/` | additive — overlays kit skills, doesn't delete project-only ones | If a kit skill name collides with a project-only skill, the kit wins. **Rename project-only skills with a `local-` prefix BEFORE init** if they share a name with a kit skill. |
| `.claude/modes/` | additive — overlays kit modes | Mode definitions (drive prose) sync from `kit/modes/`. Local edits to `.claude/modes/<name>.md` are preserved across `/sync` if listed in `overrides[]` of `.claude/rasa.lock.json` (`sync.sh keep <path>`). |
| `.claude/mode.md` | **never touched** by init or sync | Project-owned activation record (created by `/mode <name>`, removed by `/mode normal`). |
| `.claude/mode-stats.md` | **never touched** by init or sync | Project-owned cross-activation accumulator. |
| `.claude/task-rules.md` | **OVERWRITE** with the Element's version | The vendored `rasa.module.tasks` spine. Project-specific content (gated files, verification commands) belongs in `CLAUDE.md` and `.claude/done-gate.md` — **back it up first** if you elaborated it; see "Save your work" below. |
| `.claude/task-templates/`, `.claude/bin/`, `.claude/code-task-rules.md` | **OVERWRITE** with the Element's version | The task templates, the two task programs, and the engineering extension. |
| `.claude/done-gate.md` | `skip-if-exists` | What *done* means in this project. Edit its commands to match `CLAUDE.md`. |
| `.claude/<platform>-*.md` (e.g. `ios-task-rules.md`) | added | New file — won't collide unless you happen to already have one with a matching name. |
| `.claude/rasa.lock.json` | created if missing; re-stamped on re-run | The pin is refreshed to the Element being installed; your `overrides[]` and any keys you added are kept. |
| `.claude/pact.md`, `welcome.md`, `wont-do.md`, `playlists.md`, `bookmarks.md` | `skip-if-exists` | Primitive-layer files. Existing versions stay; user owns them after init. |
| `tasks/{triage,backlog,active,review,blocked,completed,closed}/` | scaffolded if missing | A pre-1.0 ledger is **migrated** first (see "Updating an installed project"). |
| `tasks/PHASES.md`, `tasks/ROADMAP.md`, `tasks/AUDIT.md` | `skip-if-exists` | Existing project-specific versions stay. |
| `CLAUDE.md` | `skip-if-exists` | Existing CLAUDE.md stays. **You'll edit it after init** to add the new `## Platform` section and migrate any project-specific content from the old task-rules.md. |
| `docs/{decisions,postmortems,notes,audits,handoff,regrets,retros,blast-radius,scope,exports,proto,mvp}/` | scaffolded if missing | Empty `.gitkeep` only. Skill output destinations. |
| `.claude/{tradeoffs,inbox}/` | scaffolded if missing | Empty `.gitkeep` only. `/brainstorm` and `/inbox` write here. |

### Save your work BEFORE running init

If your project has elaborated `.claude/task-rules.md` or
`.claude/task-template.md` beyond the kit's defaults, save them
first:

```sh
cp .claude/task-rules.md /tmp/_pre-kit-task-rules.bak
cp .claude/task-template.md /tmp/_pre-kit-task-template.bak
```

These will be overwritten by `bin/init`. After init, you'll diff
the backups to identify project-specific content and move it to
`CLAUDE.md` (where the kit's design says project-specifics belong).

### The integration sequence

```sh
# 1. Branch off main (or your equivalent default).
git checkout main && git pull
git checkout -b chore/integrate-claude-kit

# 2. Save your project-elaborated kit files.
cp .claude/task-rules.md /tmp/_pre-kit-task-rules.bak 2>/dev/null || true
cp .claude/task-template.md /tmp/_pre-kit-task-template.bak 2>/dev/null || true

# 3. Clone the kit.
git clone https://github.com/ChazzCoin/claude-kit /tmp/claude-kit

# 4. Run init.
/tmp/claude-kit/bin/init .

# 5. Inspect what changed.
git status
git diff .claude/

# 6. Reconcile. Diff the backup against the new kit version.
diff /tmp/_pre-kit-task-rules.bak .claude/task-rules.md

# Identify content that's:
#   - Project-specific (move to CLAUDE.md)
#   - Generic improvement (consider PR'ing back to claude-kit)
#   - Already covered by the kit (drop)

# 7. Edit CLAUDE.md:
#    - Add the new "## Platform" section (right after "## What this is")
#      and declare your project's platform.
#    - Move project-specific gated files from old task-rules.md into
#      the "Gated files" section.
#    - Move project-specific verification baselines (e.g. warning count)
#      into the "Commands" section or a verification subsection.
#    - Move project trust modes (e.g. "approval gate", "stabilization
#      mode") into a "Phase" section in CLAUDE.md.

# 8. Verify nothing important was lost.
diff /tmp/_pre-kit-task-rules.bak .claude/task-rules.md | grep "^<"
# Anything starting with "<" was in your original but not in the kit.
# It either landed in CLAUDE.md (good), is now redundant (good), or
# was lost (fix).

# 9. Run the project's verification gate (build/test).
# 10. Open an integration PR.
```

### What goes where (the kit's design)

The kit's principle: **`task-rules.md` and prefix files are generic;
project-specifics live in `CLAUDE.md`.**

| Project-specific content | Goes in |
|---|---|
| This project's actual scheme name, baseline warning count | `CLAUDE.md` "Commands" |
| Specific Realm models / data classes that exist in this app | `CLAUDE.md` "Schema ownership" |
| Bundle ID, team ID, version | `CLAUDE.md` (top metadata or "Tech stack") |
| This project's phase state (stabilization, alpha, etc.) | `CLAUDE.md` "Phase" |
| Trust modes specific to this project (e.g. "every change requires per-change approval") | `CLAUDE.md` "Phase" or a dedicated section |
| Project-specific gated files beyond the kit defaults | `CLAUDE.md` "Gated files" |

| Generic platform content | Goes in |
|---|---|
| iOS verification gate command shape (`xcodebuild …`) | `kit/ios-task-rules.md` (already there) |
| iOS protected files (`*.xcodeproj/`, etc.) | `kit/ios-task-rules.md` (already there) |
| Apple build-number monotonic constraint | `kit/ios-task-rules.md` (already there) |
| Universal build/test/release patterns | `kit/task-rules.md` (already there) |

If during reconciliation you find your project had a generic
improvement that the kit lacks (e.g. a workflow pattern that would
help every project), open a PR against `claude-kit` to push it
upstream. That's how the kit gets better.

### What to do if you're unsure

Use `/sync` after init. The skill reads `.claude/rasa.lock.json`
and shows a diff of every kit-managed file vs the local version.
You can accept changes file-by-file or mark a file as a "local
override" so future syncs respect it.

### Rollback

`bin/init` is non-destructive of bootstrap files (CLAUDE.md, etc.),
but it does overwrite `task-rules.md` and `task-template.md`. If
something went wrong, the integration branch can be deleted and the
project reverts to its pre-init state (you didn't merge the
branch yet — you were on `chore/integrate-claude-kit`, right?).

---

## Iterating

### "I improved a skill in project A — get it into the kit"

1. In project A, edit the skill in `.claude/skills/<name>/SKILL.md`.
2. When ready, copy that change into the claude-kit repo's
   `kit/skills/<name>/SKILL.md`.
3. Commit + push to claude-kit.
4. In project B (and every other project), run `/sync` and accept the
   skill update.

The `/sync` skill is the one-way valve. It reads from the kit, never
writes back. Pushing improvements back to the kit is a manual git
operation — that's intentional, so changes are reviewed.

### "I want to override a kit file in one project only"

Just edit the file locally. `/sync` will detect the divergence as a
"local override" and **not** overwrite it without your approval. The
override is recorded in `.claude/rasa.lock.json`'s `overrides[]` so future syncs
respect it.

### "The kit shipped a bad change — I want to roll back"

```sh
# In claude-kit:
git revert <bad-commit>
git push
# Then in each project:
/sync   # picks up the revert
```

Or pin to an older commit by editing `.claude/rasa.lock.json`'s
`pinned_sha` field manually.

---

## Design principles

- **Generic where possible, specific where it matters.** Skills detect
  toolchains; rules reference `CLAUDE.md` for project-specific commands;
  templates use `{{PLACEHOLDER}}` markers.
- **Honest reporting both ways.** Same ethos as [Anthropic's CLAUDE.md
  conventions]. Skills report failures plainly; sync surfaces conflicts
  rather than silently merging.
- **Nothing lost, nothing straight in.** A skill's outputs never stay
  stranded in a working tree, and `main` only moves through a merged
  PR built on the latest `main`. Doc outputs (audits, decisions, plans,
  the task ledger) land by themselves once CI passes; code, and
  anything agents load as instructions, goes up in a PR the skill
  never merges (`/land`).
- **Solo-dev-friendly first.** No team-mode features (codeowners,
  required reviewers, multi-author workflows) until they're actually
  needed.

---

## License

Apache-2.0 — see `LICENSE`. Copy, fork, hack on it. If you make it
better, send a PR.
