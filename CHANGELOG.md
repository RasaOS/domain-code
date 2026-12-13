# `rasa.domain.code` changelog

Versioning is `MAJOR.MINOR.PATCH`. Bumps:

- **Major** — breaking changes to file layout, sync policy, or skill
  contracts that require projects to re-init or migrate.
- **Minor** — additive changes (new files, new skills, new policies)
  that existing projects can pull via `/sync` without breakage.
- **Patch** — bugfixes, doc edits, no behavior change.

Tags: `vX.Y.Z`, annotated. Projects pin to a tag in their
`.claude/rasa.lock.json` (`pinned_sha`, or a tag — tags are preferred for
human-readable rollback).

Entry headings are `## v<semver> — YYYY-MM-DD`, newest first. The `v` is
load-bearing: `/sync` parses these headings to render the upgrade delta for
a consumer, and an entry without it is invisible in that report.

---

## Unreleased

**First flow: `ship-task`** (`content/flows/ship-task/FLOW.md` →
`.rasa/flows/domain-code/`). audit → plan (`/task`) → develop → build → test
→ pr (`/open-pr`) → review (`/peer-review`, a person approves) → merge →
deploy (`/deploy`, optional). This is the order galt crews enforce, written as
data. It runs with `/flow ship-task` and is enforced by `rasa flow` from
`rasa.core` 0.4.0+. Without `rasa.core` installed, the file sits inert.

---

## v0.62.0 — 2026-10-03

**Deploys never go backwards.** Two rules, now enforced by the pipeline
and written into every skill that ships (TASK-078):

1. **Sync with the trunk first.** The trunk is fetched right before the
   deploy. Production ships exactly the trunk tip; dev and staging ship a
   commit that contains it.
2. **Never drop what another session shipped.** The commit live in the
   environment now must be an ancestor of the commit being deployed. If
   nobody can say what is live, or it is a commit you do not have, the
   deploy stops until someone finds out.

**Why.** Two sessions, one site. Session A deployed its own merge commit a
few minutes after session B had merged a newer PR and deployed it. A's tree
did not contain B's merge. A deploy replaces the whole target, so B's live
feature disappeared, and nothing failed. Neither rule existed anywhere.

**What ships.**

- `build/gates/trunk-sync.sh` runs in `build/deploy` right after
  class-guard, for every intent. It reaches `--dry-run`, `--skip-*` and
  `env.sh`. The trunk is `DEPLOY_TRUNK`, else `[git] trunk` in
  `build/pipeline-config.toml`, else the remote's HEAD, else `main`. A
  failed fetch refuses at prod and warns below prod. A refusal lists the
  missing trunk commits and gives the fix.
- `build/gates/live-contained.sh` runs under the deploy lock, just before
  the ship log opens. It looks for the live commit in this order: the
  `LIVE_SHA` variable, then a `live_sha` function or `LIVE_SHA_CMD` in
  `build/environments/<env>/env.sh`, then the newest successful ship-log
  record (this checkout's, plus any committed on the trunk). It refuses
  in three cases, and each refusal lists the live commits the deploy
  would drop:
  - HEAD does not contain the live commit.
  - The live commit is unknown even after a fetch.
  - At prod, nothing can say what is live at all.
- `.claude/skills/deploy/deploy-check.sh` is the same pair of checks for
  a raw deploy command (`firebase deploy`, a project's own script). It
  prints `PASS` and exits 0, or prints `REFUSED` and exits 1; usage
  errors exit 2. It works from any directory and from a monorepo
  sub-directory install. All three share
  `build/gates/deploy-sync-lib.sh`.
- Overrides are loud, and the ship log records each one in a new
  `overrides:` field:
  - `ALLOW_BEHIND_TRUNK=1`
  - `ALLOW_DROP_LIVE=1` (a deliberate rollback)
  - `LIVE_SHA_UNKNOWN_OK=1` (the first prod deploy)
  - `RELEASE_PR=<n>`: `/release`'s integration path. The release
    commit contains the trunk tip, and PR #n merges exactly that commit.

  The record's new `replaces:` field names the commit that was live
  before the deploy.
- Rule text: `pipeline-rules.md` "Deploys never go backwards" is the
  canonical section. `release-rules.md` and `git-flow-rules.md` Rule 5
  point to it. `/deploy`, `/release` and `/ios-release` now open with a
  mandatory sync-and-containment check and end by confirming the live
  commit. `/setup-deploy` asks how to read what is live. `/mission` and
  `/auto-merge` report a refusal and never override it.

To migrate:

1. `/sync` (or re-run `bin/init`).
2. **Add a `live_sha` hook to every environment that more than one
   session deploys to**, and to every prod-class environment. Have the
   deploy write `git rev-parse HEAD` somewhere it ships, then read it
   back (see `build/environments/example/env.sh`). Without a hook, the
   gate can only see deploys from this checkout, plus records committed
   to the trunk.
3. The first production release after upgrading, with no hook and no prod
   ship-log record, is refused. Set `LIVE_SHA_UNKNOWN_OK=1` once, after
   checking what production runs.
4. If you call `build/deploy --intent=release` from a branch that is not
   the trunk tip, that call is refused. `/release` passes `RELEASE_PR`
   for you. Anything else should deploy from `origin/main`.

Tests: `bin/test-deploy-sync` (new, 57 cases), and 92 cases in
`bin/test-pipeline` (+10). Both are wired into CI on Linux and stock
macOS bash 3.2.

---

## v0.61.0 — 2026-09-29

**Nothing lost, nothing straight in: `/land`.** A skill's doc outputs
(audits, decisions, plans, the task ledger) now reach `main` by themselves,
through a PR built on the latest `main`. Code, and anything agents load as
instructions, goes through a PR the skill never merges. ⚠ After `/sync`,
Claude can no longer push to `main` from a session: the new guard refuses it.

To migrate:
1. Re-run the Element's `bin/init` (or `/sync`). It installs `/land`, seeds
   `.claude/landing.json` (skip-if-exists) and runs `land.sh hooks`, which
   arms a git `pre-push` hook and adds three PreToolUse hooks to
   `.claude/settings.json`. The hook is re-armed at every session start, so
   fresh cloud clones have it too.
2. Commit `.claude/` through a PR, as usual.
3. Recommended: add a server-side ruleset that requires a PR on the trunk.
   `land.sh status` reports whether one exists; `land/SKILL.md` has the
   command. The hooks see what a command says, not what it means; the
   ruleset is the real guard.

**Why.** An audit, a decision or a plan used to be left uncommitted in the
session's working tree ("never auto-commit"). In a cloud container that tree
is gone when the session ends, and the record with it. And nothing stopped an
agent from pushing code to `main` directly.

**The two classes.** `land.py` decides, and nothing else does.
`.claude/landing.json` can make docs wait for a person (`"docs": "pr"`, or
per skill); it can never widen the class.

| Class | Paths | How it lands |
|---|---|---|
| **docs** | `docs/{audits,decisions,postmortems,retros,notes,handoff,blast-radius,scope,exports,regrets,mvp,wrangle,refinement}/**/*.md`, `docs/glossary.md`, `tasks/**/*.md`, `tasks/history.tsv` | `land.sh docs`: merges itself after CI |
| **code** | everything else, and always: `CLAUDE.md` / `CLAUDE.local.md` / `AGENTS.md` at any depth, whatever any `CLAUDE.md` in the repository `@`-imports (checkout or trunk, transitively), a `.claude/` or `.github/` folder at any depth, `tasks/tasks.config.yml`, `tasks/proto/**`, `docs/proto/**`, symlinks, submodules, executable files | `land.sh pr`: a PR the skill never merges |

**`land.sh docs`** — the flow, in order:
1. Fetch the trunk with an explicit refspec.
2. Classify every file and scan it for credentials.
3. Build the commit with plumbing, without touching the checkout, from
   what the files hold against the point where the checkout left the trunk
   (so a doc committed on a branch or a `wip/` autosave lands too), and
   replay it onto the fresh trunk in a hook-less scratch worktree. Ledger
   files carrying a work branch's own transitions are refused: planning
   moves land from a planning worktree, a detached checkout of the trunk
   that `sync` moves on.
   - `tasks/history.tsv`, `ROADMAP.md` and `AUDIT.md` merge line by line, and
     the history stays in date order.
   - A change that adds a `check-tasks` error to the ledger's shape (a task
     id the trunk already used) stops here, as does a conflict (exit 5).
     Nothing is pushed.
4. Push `land/<skill>-<utc>-<hex>` and open a PR (`kind: chore`, label
   `docs-land`).
5. Verify the PR by git alone:
   - its head is exactly what was pushed and its base is the trunk;
   - every file (both sides of a rename) is docs class;
   - no symlinks, submodules or executable files;
   - it contains the latest trunk.
6. Wait for CI, without holding the landing lock. Only results for the
   verified head count. While a trunk workflow will report on the PR
   (`pull_request`, or a `push` its branch filters let through), a pass
   needs its check runs; otherwise "no checks" passes only once the head is
   old enough for any CI to have registered.
7. If the trunk moved, merge it in (never a rebase or force-push) and
   repeat.
8. Merge with `--squash --match-head-commit <verified sha>`, never `--admin`.
   Failing CI or a branch-protection refusal leaves the PR open (exit 6), and
   `land.sh merge` finishes it later.
9. Settle the checkout: fast-forward on the trunk, merge on a branch. A file
   changed since it landed is kept and reported.

**Holds.** `.claude/landing.json` is read from the fetched trunk as well as
the checkout (a hold either declares applies), and `land.sh merge` tells the
skill from the PR's own `land/<skill>-…` branch, so a stale checkout or a
fresh clone cannot merge a held landing.

**Without `gh`** (cloud sessions), exit 4 hands off exactly: open the PR
with the session's GitHub tooling, then run
`land.sh merge --pr N --sha S --pr-json P --checks-json F` (every gate above
still runs by git; the PR read must be of that PR at that head), merge with
`expectedHeadSha`, then run `land.sh settle --pr N`.

**`land.sh pr`** commits only the named files. On the trunk it builds the
branch aside from the latest trunk, with a stable name (`task/<ID>-<slug>`
or `chore/<skill>-<slug>`, hashed when the title does not survive as a
slug), so a re-run updates the same PR and the checkout is not touched.
Each file is resolved on its own: the checkout's change, against the copy
it started from (recorded per worktree), is merged into the branch's copy,
so a revert is a revert and a reviewer's or another session's change is
kept. Once that PR has merged or been closed, the next run starts again
from the trunk (a change that already went up on it is reported, not
proposed again; a new `--title` proposes it again); without `gh`,
`--pr-state` says which. `--switch` moves the checkout onto the branch
instead, and carries a local trunk's own commits there. `--branch` never
names the trunk. On a branch it takes commits others pushed to it
(`sync-pr`), then merges the trunk in. It pushes and opens or reuses the
PR (a draft for autonomous skills). It never merges.
`land.sh auto` splits a mixed list by class.

**Rolling PRs** for the side files a skill rewrites on every run
(`/handoff`'s `.claude/welcome.md`, `/lessons`' `docs/notes/INDEX.md`,
`/inbox`, `/brainstorm`'s `.claude/tradeoffs/`): `land.sh pending` brings
the open PR's copy in before the edit (`land.sh show` prints it without
touching the checkout); `land.sh pr --rolling` builds the PR aside from any
branch, merges what other sessions pushed there (line by line; where
both sides added lines at the same place, both additions are kept whole,
and an edit there, or one record in two versions such as an inbox status
flip, stops instead of doubling a line), and puts
the checkout's copy back, so the tree stays clean for `./build/build` and
`/release`. A re-run with no edit changes nothing. When `pending` meets
overlapping uncommitted edits, it keeps them aside and brings the PR's copy
in.

**`land.sh sync`** fast-forwards on the trunk and merges on a branch; it
never rebases or forces. Local trunk commits origin lacks go to a pushed
`rescue/<trunk>-<utc>` branch (or are dropped when origin already has their
content, after a squash-merge), and the trunk moves to origin; a failed
sync leaves the checkout as it was, staged work included. `push.sh` and
`open-pr.sh` move the trunk back too once they have carried its commits
onto a branch. `fresh` and `sync-pr` give merge gates the same rule.

**The guard.** It keeps the trunk PR-only for Claude (`CLAUDECODE=1`); people
at their own terminal are not constrained.
- A git `pre-push` hook refuses a push that would move the trunk on origin.
  It lives in a managed block, always first in the hook, that keeps any
  existing hook and chains `pre-push.land-chained*` (a symlinked hook is
  chained, never written through). It fails closed if `land.sh` or python3
  is missing.
- A PreToolUse Bash hook refuses whatever would switch the guard off or go
  around it:
  - `--no-verify`, `commit -n`, `core.hooksPath`, `--config-env` and
    `GIT_CONFIG_*`, and git aliases defined to skip hooks;
  - writes to `.git/hooks` or the land state;
  - re-pointing `refs/remotes/*/HEAD`, `send-pack`, `push --all/--mirror`;
  - `gh api` repository writes;
  - plain trunk pushes, including through wrappers, `bash -c`, `eval` and
    git aliases.

  Tags, branches and PR merges pass.
- A PreToolUse Edit/Write hook refuses writes under `.git/`.
- A PreToolUse GitHub-tools hook refuses `push_files`,
  `create_or_update_file` and `delete_file` on the trunk.

**Wired skills.**
- **Docs, landing by themselves:** `/audit`, `/decision`, `/postmortem`,
  `/retro`, `/lessons` (the note), `/blast-radius`, `/scope-check`,
  `/regret`, `/export-project`, `/handoff` (the dated doc), `/plan`,
  `/spec-phase`, `/release-plan`, `/release-add`, `/reconcile`,
  `/auto-task`, `/auto-phase`, `/auto-bug`, `/auto-hotfix`, `/ios-release`,
  `/prototype graduate`, and the project-manager mode's `docs/refinement/`
  log.
- **Split by class:** `/glossary`, `/mvp`, `/wrangle`, `/update-docs`.
- **By PR, never merged by the skill:**
  - `/auto-develop` and `/auto-test` (drafts on the task branch);
  - `/test` and `/setup-deploy` (`--switch`, so verification runs on the
    committed change), `/pin-behavior`, `/new-skill`, `/contract`,
    `/codify`, `/import-env`, `/export-env`, `/secrets`, `/install-hook`,
    `/lint-kit`, `/contribute` (the lockfile), and `/sync`'s result;
  - rolling PRs: `/handoff`'s `.claude/welcome.md`, `/lessons`'
    `docs/notes/INDEX.md`, `/inbox` writes and `/brainstorm`'s
    `.claude/tradeoffs/` file.
- **Still left to the user:** `/rule-promote` (its Element edit goes up as
  `/contribute`'s PR; per-project cleanups are in other repositories) and
  `/mode` (`.claude/mode.md` is this checkout's drive, not worth a PR).
  Every session start keeps it, `mode-stats.md` and `inbox/_me.md` out of
  git through the clone's `.git/info/exclude`, and the pipeline's
  clean-tree checks ignore them.
- **Syncing with the latest trunk before they push or merge:**
  - `push.sh` cuts from `origin/<trunk>` and merges the trunk in;
  - `open-pr.sh branch` cuts from `origin/<trunk>`, and `open` refuses a
    branch that lacks it;
  - `/peer-review` (and `batch-handoff`) merge only a head that is still
    fresh after the CI wait, pinned to the `head_sha=` it checked;
  - `/auto-merge` marks a PR behind the trunk as `behind` and syncs it;
  - `/mission`, `/self-heal`, `/self-improve` and `/git-guard`.
- **`/release`:**
  1. Sync the integration branch and open the release PR.
  2. Once its CI has finished, check that the PR can merge.
  3. Tag and deploy the synced head.
  4. Merge the PR pinned to it with `--merge`, and check the merge
     commit's first parent is the trunk `fresh` saw.
  5. Push only the tag.
  6. Land AUDIT/RELEASES through `land.sh docs`.

**Rules.**
- `autonomy-rules.md`: Exception 2 is now "Docs landing", classified by
  program; the old `spec-gate` / `spec-only` flow is superseded. The new
  Exception 5 lets `/auto-develop` and `/auto-test` open draft PRs.
- `git-flow-rules.md`: Rule 2 gains the docs-landing carve-out, and every
  branch is cut from the freshly fetched trunk.
- `release-rules.md`: now describes the tag on the release commit.
- `code-task-rules.md`: §10 and §16 updated.

**Fix (TASK-077):** `git-guard`'s `autosave` no longer switches a checkout
off trunk when there is nothing to save. `PreCompact` fires on every context
compaction, whether or not anything changed. The trunk-rescue checkout ran
before the check for anything staged, so every clean checkpoint on trunk was
silently stranded on a fresh, empty `wip/` branch. The rescue now runs only
once something is staged to carry there. A `checkout -b` failure resets the
index instead of leaving it half-staged. New: `bin/test-git-guard`, wired
into both CI jobs.

New: `bin/test-land` (both CI jobs). The other suites unset `CLAUDECODE` so
the guard does not refuse their fixture pushes.

---

## v0.60.1 — 2026-09-27

**`release.sh` finds a release that is there: the tracker's readers open the
file themselves.**

- **`release.sh` said "no release" for a release that was there.** `bundle`,
  `target` and `create` asked `ledger_text | grep -q "^## $version "` under
  `pipefail`: `grep -q` leaves at the first match, `tr` is killed writing the
  rest of the tracker, and 141 became the answer — a race `tr` usually loses
  on macOS from ~20 KB, deterministic past one pipe buffer. `create` then
  wrote a duplicate heading. `section_body` piped into `subsection`'s awk had
  the same shape one level down, so on a large tracker bundle's "already
  bundled" and single-**Approved.** checks read false too, and `check`'s
  legacy-tracker detection likewise. Now the heading check asks the file
  (`ledger_has_release`), the two section readers are single awks over the
  file — nothing feeds them, so their early `exit` hurts nobody — and what
  reads their output reads it to the end (`grep >/dev/null`). A first cut
  that had the readers read on instead spun bash 3.2's next process
  substitution once `check` had leaked a few hundred of them (from ~250
  headings); the shipped shape keeps `check` at 6 s / 23 s for 300 / 800
  headings, as before. `bin/test-release` case 5 drives the verbs over a
  130 KB tracker; the 0.60.0 script fails it. (#18)

---

## v0.60.0 — 2026-09-26

**Every PR says what it is and what happens once it merges, and opted-in PRs
merge themselves: `/auto-merge` and the merge manifest.** ⚠ After `/sync`, a
new CI check (`pr-manifest`) fails any ready PR whose body has no complete
merge manifest.

To migrate:
1. Re-run the Element's `bin/init` (or `/sync`). It seeds `.github/pull_request_template.md`, `.github/workflows/pr-manifest.yml` and `.claude/auto-merge.json`. The two `.github/` files are skipped if the project already has them; to get the manifest in that case, merge the template's manifest block into your own template by hand.
2. Commit `.claude/`, which the `pr-manifest` check runs from.
3. Add a manifest to any open PR you want to stay green. `.claude/skills/auto-merge/pr-manifest.sh block` prints one.
4. `/auto-merge` is off until you run `auto-merge.sh on`, land that change through a PR, and schedule it.

**The PR template.** A reviewer or merger could not tell from a PR what it was
part of, how it should merge, or what to do once it was in. Every PR body now
starts with a machine-read **merge manifest**:

| Key | Values |
|---|---|
| `kind` | `task` · `chore` · `release` · `hotfix` |
| `tasks` | the ledger ids the PR carries |
| `phase` | the roadmap phase, or `none` |
| `release` | the release it is targeted at, or `none` |
| `merge` | `auto` · `manual` |
| `method` | `squash` · `merge` · `rebase` |
| `after` | PRs that must merge first |
| `on_merge` | `hold` · `deploy:<env>` · `release:<version>` |
| `migrations` | `none`, or what runs and whether it reverses |
| `rollback` | how to undo it |

The human sections follow: **What & why**, **Part of**, **How I verified**,
**Risk & rollback** and **After merge**.

**New: `pr-manifest.sh`** (`content/skills/auto-merge/`) is the one parser,
used by CI, `/open-pr`, `/peer-review` and `/auto-merge`. `check` refuses:
- a missing, unfilled (`<…>`), unknown or duplicated key;
- a missing or empty section;
- two manifest blocks;
- `on_merge: release:<v>` without a matching `release`;
- migrations with `rollback: revert`.

`block` prints a valid manifest for skills that open non-task PRs.

**`/open-pr` fills it from the ledger.** `body` writes the manifest and the
sections in the template's shape:
- the task, its phase (via `bin/task`) and its target release (via
  `release.sh find`);
- `hotfix` for a `priority: now` defect;
- placeholders for migrations when `migrations/` changed;
- "After merge" written from `on_merge`.

New flags: `--merge`, `--on-merge`, `--after` and `--release`. `check` now
also runs `pr-manifest.sh check` and refuses a manifest that does not list the
task. `open` adds the `auto-merge` label when the manifest says `merge: auto`.
"What changed" is now "What & why".

**New: `/auto-merge`.** When enabled, a scheduled run (`/loop 30m /auto-merge
run` or an hourly Claude routine) merges every eligible open PR through
`/peer-review`.

- **Eligibility is decided by program.** `auto-merge.sh plan` applies the rules
  in order and names the first rule a PR fails:
  1. the opt-in label is present;
  2. no hold label;
  3. not a draft;
  4. targets the trunk;
  5. valid manifest;
  6. `merge: auto`;
  7. every `after` PR has merged;
  8. mergeable;
  9. CI green.

  Enabling is per project: `.claude/auto-merge.json` `enabled`, off by
  default and committed through a PR. Opting in is per PR, and takes both the
  label and `merge: auto`.
- **Every merge is a `/peer-review`.** It uses the manifest's method and
  `--match-head-commit`, so a push after the review blocks the merge.
- **Post-merge stays out of production.** `auto-merge.sh after <N> --execute`
  runs `on_merge: deploy:<env>` (build → test → deploy on the trunk, after
  checking the merge commit is in) only for a dev- or staging-class
  environment. Prod, unclassified and unknown environments, and every
  `release:<version>`, are queued for a person. The outcome is commented on
  the PR.
- **One run at a time.** A run lock, taken over after two hours, and a run log
  in the git directory. `max_per_run` caps merges per run, default 5.

**Rules.** `git-flow-rules.md` Rule 2 gains the `/auto-merge` carve-out, and
its `/peer-review` carve-out now merges with the manifest's method.
`autonomy-rules.md` gains Exception 4. `/peer-review` checks the manifest
during scope, merges with its method, and reports the `on_merge` next action.
`/mission`, `/auto-task` and `/reconcile` put a manifest in the PRs they open.

**Also**
- `peer-review.sh classify` is the CI classifier on stdin. `/auto-merge`'s
  plan and the merge gate therefore cannot disagree about what "green" means.
- **`bin/test-auto-merge`** runs 81 cases in a real install with a stand-in
  `gh`: every manifest rule, every eligibility rule, the switch and the lock,
  and each post-merge action. A mutation that lets a prod deploy through fails
  it. `bin/test-open-pr` gains 18 manifest cases and `bin/test-peer-review` 2
  classify cases. All run in CI on Linux and on macOS bash 3.2.
- **`bin/check-bash32` rule 7:** no `case` inside a one-line `$( )`. bash 3.2
  ends the substitution at the pattern's `)`, so the line fails at runtime on
  stock macOS while parsing cleanly on bash 4 and later. The first macOS run of
  `bin/test-auto-merge` hit exactly this.

---

## v0.59.0 — 2026-09-26

**The task ledger stays true: `/reconcile`, and task enforcement that
actually runs.** ⚠ **BREAKING** for day-to-day work. `task start` is now
refused while you hold stale active work, are at the WIP limit, or merged work
is waiting to be passed. `/release` refuses while merged work sits unpassed.

To migrate:
1. Run `/reconcile` once to clear what is already stale; it opens one ledger PR.
2. Review `.claude/task-hygiene.json` (seeded on sync). It holds the thresholds and the `block_start` / `release_gate` switches, and turning those off should be a deliberate choice.
3. Re-run the Element's `bin/init` (or `/sync`) so the hooks are installed and the broken one is removed.

**Task enforcement never ran.** Two separate bugs caused it:
- `task-enforce on` passed the matcher where install-hook expects the command.
  The hook it installed was `command: "Edit|Write|MultiEdit|NotebookEdit"`
  with no matcher. It ran on every tool call, failed with "command not found"
  (which does not block), and the guard never executed.
- `bin/init` set `enabled: true` for every new project and installed no hook
  at all.

So "no code change without a task" was enforced nowhere. The new
`task-enforce.sh hooks` fixes this. It is idempotent, `bin/init` runs it on
every install and sync, and it removes the broken entry. It installs three
hooks into the committed `.claude/settings.json`:
- the edit guard, for Edit, Write, MultiEdit and NotebookEdit;
- the new `task start` guard, on Bash;
- a SessionStart staleness report.

Each hook checks its own switch.

**Why tasks went stale.** A transition is a separate act from the work, and
nothing owned the acts that went missing. `pass` was run only by
`/release-add`, and the trunk changes only through a merged PR, so a pass made
after a merge had nowhere to land. This repository's own TASK-065 to TASK-071
sat in `review/` after PR #14 merged. Nothing ever looked at `active/`.

**New: `/reconcile`** (`content/skills/reconcile/`). `reconcile.sh scan`
gathers evidence for every open task: its days in stage (from `history.tsv`),
its branches and last commit, and its PR (via `gh`, or the trunk's commit
subjects without it). It then classifies the task.

- **Certain moves are made automatically:**
  - a merged PR → run the done-gate once on the trunk, then `pass` (or
    `reject`);
  - a PR closed unmerged → `reject`;
  - an open, ready PR → `submit`.
- **Judgment calls are proposed in one batch:** stale active work, an idle
  review, a review with no PR, long-blocked tasks, old triage items, and old
  stubs.
- **All moves land through one ledger PR.**

**Enforcement**

| Where | What it does |
|---|---|
| Session start | Reports stale tasks. |
| `task start` guard (PreToolUse, Bash) | Refuses while the actor holds stale active work, is at the WIP limit (default 3), or merged work is waiting. Other commands pass in about 10ms. |
| `/release` pre-flight | Runs `reconcile.sh check --release`. |
| `/peer-review` | **Passes the task on the PR branch before merging.** It writes the completion report and runs `task pass`, pushes, waits for the re-run CI with the new `peer-review.sh checks <N> --wait`, and then merges. The move to `completed/` lands inside the merge. |
| CI | `reconcile.sh check --ci`. |

Thresholds live in `.claude/task-hygiene.json`: active 7 days, idle review
14, blocked 14, triage 14, backlog stubs 90, and a merged PR in review at
once. `code-task-rules.md` §16 names who makes every move.

**Also**
- **`tasks/history.tsv merge=union`.** `bin/init` adds it to `.gitattributes`,
  because PR branches append to the log concurrently.
- **This repository's ledger is reconciled.** TASK-065 to TASK-071 are
  passed, on PR #14's proven merge and a green gate. The 11 triage items open
  since May are flagged for a decision.
- **`bin/test-reconcile`** runs 33 cases in a real install. `bin/test-peer-review`
  gains 3 `--wait` cases. Both run in CI on Linux and macOS bash 3.2.

---

## v0.58.0 — 2026-09-26

**Hardening the build → test → deploy chain.** Three independent audits, run
against real installs, found the failures below: an adversarial one, a
production-practice one, and a new-consumer one. Two of them bypassed every
gate. Every finding was reproduced before it was fixed, and each fix has a
regression case. ⚠ **BREAKING** for staging and prod deploys.

To migrate:
1. Run `/build` and `/test` again. Records from v0.57.0 carry no source fingerprint, so the gate no longer accepts them.
2. Before your next prod release, deploy that build to a staging-class environment. If you declare no staging environment, you get a warning instead.
3. If `20-build.sh` declares no outputs, add `echo <output> >> "$BUILD_ARTIFACTS"`, or `echo source=commit >> "$BUILD_ARTIFACTS"` if your deploy builds from source. Staging now refuses a build that declares nothing.
4. Tag images with `$BUILD_TAG` in `20-build` and push the same tag in `40-publish`.
5. Deploy only to environment names listed in `.claude/environments.json`.
6. Add `builds/**` and `tests/runs/**` to `exempt_meta` in `.claude/task-enforcement.json`. The file is project-owned, so the new default only reaches new installs.

**Critical: two ways around every gate**
- **`--env=./prod`.** The path resolved to `environments/prod/`, but the
  registry lookup and the name heuristic both missed it. The environment
  counted as `unclassified`, so class-guard, verified-build, approval and the
  smoke requirement all passed or only warned, and an untested dirty change
  reached prod. Now:
  - An environment name must match `[A-Za-z0-9][A-Za-z0-9._-]*`. This is
    checked in the driver, in `class-guard`, and in `build --env`.
  - A name the registry does not list is refused.
- **An unreadable registry.** One trailing comma in `environments.json`, and
  every lookup fell back to the name heuristic. An environment named `eu` with
  `class: prod` became unclassified, and prod shipped with zero staging
  deploys. Now an unreadable registry is refused everywhere; the pipeline
  never guesses a class.

**The chain keys on the source, not the commit.**
- Every record carries `source:`, a fingerprint of HEAD's committed tree
  with the bookkeeping directories left out.
- Before this, committing the records, or `/release`'s merge commit, moved
  HEAD, and the next deploy was refused. Now both leave the fingerprint
  unchanged, and any change to shipped source still invalidates it.

**What the gates now enforce**
- **Newest test run wins.** An earlier pass never outvotes a later failure. A
  run killed part-way writes an `aborted` record, which counts as not passed.
- **Record ordering.** Ids always carry a two-digit sequence (`-01`, `-02`).
  An unsuffixed first id sorted after its own `-2`, so "newest" picked the
  oldest record.
- **Staging before prod.** The new `gates/promoted-build.sh` gives prod only
  a build that has a successful, non-dry-run deploy to a staging-class
  environment. `/release` now stages the release commit before promoting it,
  and deploy records name `build`, `test` and `artifacts_digest`.
- **Artifacts re-checked after every stage.** They were checked once at the
  gate, so a later stage or a background process could rewrite them and ship
  untested files. A deploy of a verified build also holds `builds/.lock`.
- **Declared outputs are required.** A build that declares none is refused
  at staging and prod, unless it declares `source=commit` on purpose.
- **Fingerprint hardening.**
  - A symlink inside an artifact must point inside that artifact; one to
    `../vendor` let untested code ship.
  - FIFOs and devices are refused; they used to hang every phase.
  - Unreadable directories fail loudly, and file modes and empty directories
    now count.
  - A path containing `=` is a path; only `label=value` shapes are labels.
- **Dirty checks cover the whole repository.** This includes shared folders
  in a monorepo, and edits hidden with `--skip-worktree` or
  `--assume-unchanged`. `git-clean.sh` also anchors its bookkeeping
  exclusions to the install's path; before this, a subfolder install failed
  its own gate.
- **Exact stage routing.** `--skip-tests` skips exactly `NN-test`; it used to
  skip `55-attest`. A verified build skips exactly `NN-build`.
- **`BUILD_TAG` is unique per build**, so two builds of one commit can't
  share an image tag. `build --env` sources that environment's `env.sh`, as a
  deploy does.

**Running things**
- **Per-test timeouts.** The stamp's `timeout_seconds` applies, default 900.
  An overrunning test is killed with its whole process group. This is polled,
  because stock macOS has no `timeout`.
- **Locks.** One build, one test run, and one deploy per environment at a
  time. A lock left by a process that is gone is taken over atomically.
- **e2e safeguards.**
  - `depends_on` checks run before a runtime starts.
  - A runtime whose health check already passes is refused; a stale server
    on the port used to pass the whole e2e suite.
  - A runtime that dies during the suite fails it.
  - `commands.stop` runs at teardown (for `docker compose up -d`).
  - Runtime names are validated.
- **Post-deploy.** `60-verify` retries smoke while the service warms up
  (`VERIFY_ATTEMPTS`, `VERIFY_DELAY`). If smoke still fails, it runs the
  environment's `rollback.sh` with the last verified deploy's build and tag,
  excluding dry-runs and the failing build.
- **Migrations.** The new `stages/45-migrate.sh` runs
  `environments/<env>/migrate.sh` after publish and before the code deploys.
- **The ship log fails closed at prod.** A production deploy that cannot be
  recorded is refused instead of shipped unrecorded.
- **Approval kind is recorded truthfully**: `invocation`, `tty`, `forced`,
  `ci`, `token`, or `none`. It used to record `invocation` for everything.
- **Stale output is cleared.** `./build/build` removes the previous build's
  declared outputs (git-ignored paths only) before building.
- **Empty stage list.** An empty `stages/` is refused rather than crashing
  bash 3.2.

**Consumers and docs**
- **`/release` reaches prod.** It uses `FORCE_APPROVAL=1
  DEPLOY_APPROVAL=invocation`, because invocation is its consent and agents
  have no terminal. It also stages first, checks cleanliness with
  `git-clean`, and no longer describes the one-shot flow.
- **Templates reach existing installs.** The `_template-*` test and runtime
  templates are now `file-replace`, so `/sync` delivers them. `bin/init`
  honours `overrides[]` for seed files.
- **Migration steps at the point of decision.** `sync.sh plan` prints a
  breaking release's "To migrate" steps.
- **`20-build.sh` and `40-publish.sh` stubs** document `$BUILD_ARTIFACTS` and
  `$BUILD_TAG`.
- **Task enforcement.** The template exempts `builds/**` and `tests/runs/**`,
  and audits `migrate.sh` and `rollback.sh` alongside `deploy.sh`.
- **Stale statements fixed**, including:
  - `--intent` being "derived until v0.45";
  - pipeline run order and folder tree;
  - `pipeline-config.toml` keys nothing reads (now marked advisory);
  - the AKS example's double approval prompt;
  - `/setup-deploy`'s commit and approval contradictions;
  - `/mission`'s preview deploy, which now builds and tests first and picks
    environments by class;
  - stamp filenames;
  - the `smoke.md` shape;
  - the git-clean descriptions;
  - `/auto-test`, `/auto-develop`, `/runtime`, and README `web-deploy`.

**Known and not in this release**
- **CI.** There is no CI workflow template or `./build/ci` entry point. Until
  there is, run the three phases in one CI job or carry the records with the
  artifacts.
- **Lockfile and toolchain enforcement.**
- **Test results.** Per-test results, JUnit output, flaky-test retry, and
  parallel tests.
- **Image tags.** Nothing re-resolves an image tag to its digest at the gate.
- **`pipeline-config.toml` hooks** (TASK-030).
- **Canary or progressive rollout.** This belongs to the platform.
- **TASK-027** (60-verify) is implemented but still sits in `tasks/backlog/`.

`bin/test-pipeline` now runs 82 cases in real installs, on Linux and on
macOS bash 3.2 in CI.

---

## v0.57.0 — 2026-09-26

**Build → test → deploy: three phases, each recorded, each checked by the
next.** ⚠ **BREAKING for staging and prod deploys.** After `/sync`, a staging
or production deploy is refused until `/build` then `/test` have passed for
the commit being shipped, and a production release also needs
`tests/suites/smoke.md`. Dev deploys only warn and keep working as before.

To migrate:
1. Add `echo <output> >> "$BUILD_ARTIFACTS"` to `build/stages/20-build.sh`.
2. Gitignore the build output.
3. Write `tests/suites/smoke.md`.
4. Run `/build`, then `/test`.

**Why.** `./build/deploy` built, tested and deployed in one run, so the three
steps could not happen separately. That caused five problems:
- A deploy rebuilt the artifact instead of shipping the one that was tested.
- `/build` detected its own compile command, which said nothing about what
  `20-build.sh` would ship.
- Nothing linked a deploy to a tested build.
- End-to-end tests could not run at all:
  - The shipped e2e template (`kind: e2e`, `verification.script`) used a
    format `30-test.sh` never read, so every stamp made from it was
    unrunnable.
  - Nothing started the built app, waited until it was healthy, and stopped
    it afterwards.
- "Deploy succeeded" meant only that a shell process exited 0.

**The chain**

| Phase | Entry point | Skill | Writes | Refuses |
|---|---|---|---|---|
| Build | `./build/build` | `/build` | `builds/records/BLD-*.md` | no commits; a dirty tree; a build that dirties the tree; a declared artifact that is missing |
| Test | `./build/test` | `/test` | `tests/runs/TST-*.md` | no build of HEAD; a dirty tree; artifacts changed since the build |
| Deploy | `./build/deploy` | `/deploy`, `/release` | `deploys/records/DEP-*.md` | (staging and prod) no passing test of HEAD; artifacts changed since the test; a build made for another environment; (prod) no `smoke.md` |

**Build.**
- `./build/build` runs `20-build.sh`, the one build definition.
- It fingerprints every artifact the stage declares through `$BUILD_ARTIFACTS`.
  An artifact is a file, a directory, or a `label=value` entry such as a
  container image id.
- `--env` records an environment-specific build, and the deploy gate will not
  ship it anywhere else.

**Test.**
- The gate suite runs strict: a suite that runs nothing fails at every class.
- Then `tests/suites/e2e.md` runs. For each name in its `runtimes:` list,
  `./build/test`:
  1. starts `commands.start` from the runtime stamp in its own process group;
  2. polls `health_check` (`url` + `expect_status`, or `command`) until it is
     healthy or `timeout_seconds` passes;
  3. runs the suite;
  4. stops every runtime and any test still running. This happens on pass,
     fail, error, Ctrl-C and kill. A kill mid-test now stops the runtimes in
     under 5s rather than when the hung test finally exits: bash was deferring
     the trap until its foreground child finished.
- An e2e test that declares a runtime the suite does not start is named before
  anything starts.

**Deploy.**
- `gates/verified-build.sh` sits beside `class-guard` and `tests-required`, so
  `--dry-run`, `--skip-gates`, `--skip-tests` and `env.sh` all still reach it.
  It has no bypass variable.
- On a pass the pipeline skips `20-build` and ships the tested artifacts.
  `30-test` still runs.

**Verify.**
- The new `stages/60-verify.sh` runs `tests/suites/smoke.md` against the
  environment that was just deployed.
- If it fails, the deploy is recorded as `failed at 60-verify`, and the output
  says plainly that the new build is live.

**Other changes**
- **One test format.** `test_kind: e2e` and `runtimes_required` are added to
  the stamp schema. The four seeded test templates (e2e, flow, endpoint,
  smoke) are rewritten onto the format `30-test.sh` reads, and each names the
  suite it belongs in.
- **Runtime templates** gain `commands.start` (serve the *built* app). The
  worker template gains a `health_check.command`.
- **`30-test.sh`** accepts `TEST_SUITE` (an explicit suite; a missing one is an
  error, never a fallback) and `TEST_STRICT`. Both can only narrow or tighten
  the stage.
- **`suite-lib.sh`** gains `suite_list <file> <key>`, and `suite_tests` now
  uses it.
- **`git-clean.sh`** never counts `builds/` or `tests/runs/` as dirt. Without
  this, a build record would fail the deploy it authorises.
- **`./build/deploy`** always exports `$BUILD_ARTIFACTS`. Without it, a dev
  deploy that rebuilds in place crashed under `set -u` on a `20-build.sh`
  following the convention. `bin/test-pipeline` found this.
- **Skills.**
  - `/build` now means the pipeline build (convergence design issue 1). Its
    old compile check remains as a clearly labelled fallback that nothing
    downstream accepts.
  - New `/test` runs the test phase. `/test add` keeps the promise two shipped
    files had carried since v0.18.
  - `/deploy`, `/release` and `/setup-deploy` walk the chain.
  - `pipeline-rules.md` and `test-rules.md` document it; the stale
    `./build/run-suite` reference is removed.
- **`rasa.json` convergence.** This work hardens the inline pipeline because
  it is the only copy consumers can receive. It is built as three record kinds
  and one gate, so it moves to `rasa.module.{pipelines,tests}` without a
  format change.
- **`bin/test-pipeline`** (repo tooling, CI on Linux and macOS bash 3.2) runs
  40 cases in a real install. They cover a web app built to `dist/`, a real
  HTTP runtime, a real e2e test, and every refusal above.

---

## v0.56.0 — 2026-09-26

**New skill: `/open-pr` — hand one task from build to review.** Nothing
carried a task from "code written" to "PR open". `/auto-develop` and
`/auto-test` end with uncommitted work, and `/push` deliberately opens no
PR. `code-task-rules.md` §10 specifies the branch, the PR title and body,
and `task submit` when the PR opens, but no skill carried any of it out. As
a result, finished work sat in `active/` with no PR.

- **`content/skills/open-pr/`** is a SKILL.md plus `open-pr.sh`:
  - **Verbs:** `plan`, `branch`, `body`, `check`, `open`, `submit`.
  - **The script owns:** reading the task through `bin/task`; the §10
    branch (`task/TASK-NNN-slug`, or `hotfix/…` for a `priority: now`
    defect); a body skeleton with criteria ☑/☐ carried from the task file
    and files checked against the spec's expected list; the title
    `TASK-NNN: <title>`; an idempotent `gh pr create`; and `task submit`.
  - **The model owns** the commit message and the PR prose. Commit and push
    go through `/push`'s `push.sh` unchanged.
  - **Fail-closed.** A ready PR is refused while any criterion other than
    the done-gate one is unticked, while a placeholder is unfilled, while
    "How I verified" is empty, or while "Deviations: none" sits over a
    flagged deviation. A draft opens but stays in `active/`, per §2.
  - **The submit rides on the PR.** The `active/` → `review/` move is
    committed onto the PR branch and pushed. Left uncommitted, the next
    branch switch put the task in both `active/` and `review/`, and the
    ledger refused every transition over the duplicate id.
  - **The body file is drafted outside the repository**, and one inside
    it is refused, because `push.sh` stages untracked files.
  - **`/validate` short** runs on the body before opening.
  - **Without `gh`** it exits 4 with the exact base, head and title so the
    session's GitHub tooling can open the PR, then `submit`.
  - **Not chained from autonomous skills.** Opening a PR from an autonomous
    run is not an `autonomy-rules.md` exception.
- `bin/test-open-pr` (repo tooling, CI on Linux and macOS bash 3.2) runs
  36 cases inside a real `bin/init` install with a bare remote and a
  stand-in `gh`.
- Pointers from `/push`, `/auto-test`, `/validate`'s host table, and the
  README.

---

## v0.55.1 — 2026-09-26

**Two fail-open bugs: a merge over a red build, and a dead contribution path.**

- **`/peer-review` could merge over a failing, running or absent build.**
  `peer-review.sh` counted a check as passing whenever its `conclusion` was
  not a known failure, and a blank conclusion was on the pass list. GitHub's
  rollup has two shapes: a CheckRun has a blank conclusion while it runs, and
  a legacy StatusContext (many external CIs) has `state` and no `conclusion`
  key at all. So a still-running check, a **failed** status context, and a
  PR with no checks all read as green. The skill also never gated on
  `failing_checks`; it relied on branch protection to refuse.
  - Classification is now fail-closed. Only an explicit success passes,
    anything running is `pending`, an unrecognised entry is failing, and an
    empty rollup is `none`, never `pass`. `scope` emits `checks_state`,
    `failing_checks` and `pending_checks`.
  - New `peer-review.sh checks <N>` re-reads CI at the moment of merging.
    Exit codes: 0 pass, 4 failing, 5 pending, 6 none. `/peer-review` merges
    only on 0. Failing rejects, pending holds, and none posts the findings
    as a comment and leaves the merge to the user.
  - `bin/test-peer-review` (repo tooling, wired into CI on Linux and stock
    macOS bash 3.2) runs 14 cases. The pre-fix script fails all 14.
- **`/contribute` stopped on every install.** It required
  `.claude/foundation.json`, which `bin/init` has not written since the
  canon lock. It also recorded overrides there, where nothing reads them, so
  the next `/sync` overwrote the file the override was meant to protect.
  - It now reads `.claude/rasa.lock.json`, with `foundation.json` as a
    read-only fallback the way `/sync` reads it.
  - It detects drift through `/sync`'s own `sync.sh fetch` and `sync.sh
    plan` instead of a second hand-rolled comparison, and it records
    overrides with `sync.sh keep`.
  - Legacy vocabulary is fixed throughout the file. The README's seven
    `foundation.json` references now name the real lockfile, and the
    re-install row now says the pin is restamped, not kept.

---

## v0.55.0 — 2026-09-25

**New skill: `/validate` — find the gaps, fill them, prove it twice.**
`/self-heal` holds up over long runs because three mechanisms stack: a
stopping rule (two consecutive clean passes; any gap resets the count),
varied passes, and the harness `/goal` loop for duration. Only the first
and last were written down. `/mission` Step 6 told Pass 2 to "repeat the
full re-walk against the same criteria", so how independent the second
pass was came down to luck. This release extracts the stopping rule into
one reusable skill, writes the variation rule down, and adds a dial for
how long it runs.

- **`content/skills/validate/`** — re-reviews a finished artifact against
  the *original ask*. Consecutive passes must use different lenses
  (forward walk, backward from done, requirements trace, reality,
  pre-mortem, edges, fresh-eyes subagent, stakeholder swap). Executing
  passes must also vary their mechanics (build state, test order, entry
  point, data, who checks). Three tiers: **short** (in-turn, 2 resets,
  then report residual), **medium** (one fresh-eyes pass, 4 resets),
  **long** (unbounded, run under `/goal`, stops on convergence or a
  non-convergence blocker). Ends in a validation block that records each
  pass as evidence.
- **Appended to hosts:** `/instruct` (short, new Step 8; render is now
  Step 9), `/user-story` (short), `/plan` (medium, before any hand-off;
  fills are *proposed*, so `/plan` still edits no files), `/spec-phase`
  (medium, cross-spec gaps before the working order), `/mvp` (medium,
  cross-file gaps in the bundle).
- **`/mission` Step 6** is now `/validate` at the long tier. Pass 2 must
  use a different lens and different mechanics from Pass 1. `/self-heal`
  and `/self-improve` inherit this. Also fixed two stale `kit/skills/`
  paths.
- Users can override the tier inline ("validate long", "skip
  validation"). No manifest change: `content/skills/` is a
  directory-mirror.

---

## v0.54.0 — 2026-09-24

**Preventive: no data migration, and no damaged record.** Every record this
Element writes is a markdown file that opens with a `---` block: deploy and
env-transfer records, run records, task files, contract, env-var and test
stamps, the release tracker. Until now each script carried its own awk for
that block, and they disagreed. This release gives them one reader and one
writer. Three defect classes are closed before they could damage a record;
none had, in any ledger this release was checked against.

- **W1:** a trailing space on the closing fence made writers rewrite body
  lines that looked like `key:` lines, rc 0.
- **W2:** a BOM or CRLF made line 1 never exactly `---`. A deploy close then
  did nothing, so the record stayed in-flight, rc 0.
- **W3:** a newline in a value forged keys, through a raw `echo "k: $v"` or
  `awk -v` (which also turns a literal `\n` into a real one).

### Still not for existing installations

The v0.53.1 notice stands. Do not upgrade an installed project to 0.54.0
yet. Tools outside this Element that read or write the task ledger directly
have not been updated for the 0.53 ledger shape, and nothing in this release
changes them. The upgrade opens for each installation once its readers have
been checked against this release. New installations are unaffected.

### One reader and writer for every record (TASK-065)

- `.claude/lib/domain-code/frontmatter.sh` (new), with its Python twin
  `frontmatter.py`, sourced by skills relative to their own path.
- **Reading:** a BOM and CRLF are ignored. A fence is `---` plus blanks, and
  the opening fence is line 1. The first occurrence of a key wins. Values are
  returned verbatim.
- **Writing:**
  - A newline, a control character or a blank-edged value is refused (rc 2).
  - Values are written verbatim, never quoted.
  - A missing key is inserted and a duplicated one refused.
  - Untouched bytes and the file mode are kept.
  - A same-directory temp file is renamed into place, then read back.
- One actor lookup, `rasa_actor`.
- `bin/check-frontmatter` is the proof:
  - a 74-row corpus run through both twins;
  - the writer contract;
  - a YAML round-trip;
  - a grep gate over shipped code, now a hard CI step;
  - a mutation that must fail the corpus.

### The install root never leaves the repository (TASK-066)

- `rasa_root` finds the project an install serves:
  1. an explicit root or `RASA_ROOT`;
  2. else the install that owns the calling script;
  3. else a walk up from the current directory.
- It never crosses the enclosing repository's top. So a per-package install
  in a monorepo resolves to its package, and a repository nested inside
  another never resolves to the parent. `git rev-parse --show-toplevel`,
  which 16 scripts used, did neither.
- A script run inside the Element's own checkout now needs `RASA_ROOT=.`.

### The writers (TASK-067, TASK-068, TASK-070)

On clean input every converted writer produces the bytes 0.53.1 did.
`test/writers/` holds goldens written by 0.53.1's own scripts. What
changes is what they refuse or survive:

- **Identity.** An actor (`RASA_ACTOR`, else git `user.name`, else the OS
  user) that carries a control character or is longer than 128 characters is
  refused before anything is written. Before, `RASA_ACTOR=$'bot\nstatus:
  success'` made an in-flight deploy read as a success.
  - This applies in deploys, runs, env-sync, contract, `build/deploy` and the
    approval gate.
  - task-guard records the identity as refused and never blocks a commit.
  - `contract.sh` now honours `RASA_ACTOR`.
- **Reservation.** A record's values are checked before its id is reserved,
  so a refusal leaves no empty record behind.
- **Closing.** A path-shaped id is refused.
  - `deploys.sh close` refuses a duration that is not whole seconds.
  - `runs.sh close` passes `started_epoch` to shell arithmetic only when it is
    digits. **0.53.1 ran a command planted there** (`BASH_VERSINFO[$(cmd)]`,
    stock macOS bash).
- **Bytes.** Writes keep a BOM, CRLF, the body and the file mode. The
  writers that renamed a temp from `$TMPDIR` over a record left it 0600:
  deploys, runs, the release tracker, `DEPLOYS.md` and `CHANGES.md`.
  task-enforce's `stamp` rewrote a CRLF task as LF. A duplicated key is
  refused with the file byte-identical.
- **`import-env add`.** A stamp is committed, so:
  - a `--default` for a secret that is not required is refused (exit 3);
  - a URL default carrying a password is refused (exit 3);
  - with `--purpose` omitted, the classifier's purpose is used;
  - an explicit `--purpose` wins, with a warning when it disagrees;
  - every flag goes through the writer, the key must be a variable name, and
    array items must be `[A-Za-z0-9._/-]`.
- **`import-env add-profile`.** It rewrites the frontmatter value, not the
  whole file, and matches whole items (`prod` was never added beside
  `prod-eu`).
- **env-sync.** It checks the actor, the names and a writable ledger before
  anything is sent. It no longer returns 0 when a transfer could not be
  recorded.
- **`git-guard off`.** It keeps a shared pre-commit hook executable. Before,
  it disabled every other hook in the file.

### The readers (TASK-069)

- `rasa_actor` exists once, in the library.
- These now read through the library: the test gate (`suite-lib.sh`),
  export-env, import-env, secrets, status, the dashboard, environment and
  runtime.
  - A test suite with a BOM no longer reads as zero tests.
  - A suite block that never closes fails the gate (rc 3) rather than
    counting zero tests.
  - `environment validate` names a stamp it cannot parse instead of silently
    skipping it.
- task-enforce reads a quoted value unquoted, as YAML does. 0.53.1 kept the
  quotes.
- `bin/check-reader-parity` compares 0.53.1's readers with the library's,
  key by key. There are 0 differences on this repository's ledger. Across
  6,828 comparisons in seven RasaOS ledgers, the only differences are that
  unquoting.

### `task-enforce.sh doctor [<root>]` (TASK-071)

- A read-only check of every record kind. It has no `--fix` and writes
  nothing, so it can be pointed at any project before it takes a release.
- It fails on a BOM, a CR, a bad fence, a duplicated key, an escaped value, a
  forged run actor, a blank index row or a second approval line.
- It warns on drift.
- It never prints a value.

### Tests and CI

- New suites: `bin/test-writers` (88 cases, 51 fail against 0.53.1),
  `bin/test-readers` (31), `bin/test-root` (21), `bin/test-release` (16).
- `bin/test-contract` now has 40 cases.
- The ubuntu job installs PyYAML through `actions/setup-python`, because the
  runner's system Python refuses `pip install` (PEP 668).

### Filed, not worked

- TASK-072: the shipped outcome.
- TASK-073: `bin/init --plan`.
- TASK-074: "via invocation" approvals.
- TASK-075: main changes only through a merged pull request.

All four belong to the deploy and release work that follows this release.

---

## v0.53.1 — 2026-09-23

### 0.53.x is not for existing installations yet (TASK-063)

v0.53.0's notes gave an upgrade command for installed projects. **It is
withdrawn.** 0.53.0 changes the shape of the task ledger, and tools outside
this Element that read or write task frontmatter directly — a board, a
dispatcher — have not been updated for it. Upgrading an installation whose
ledger such a tool touches would leave that tool writing `status:` and the
old bare keys into files the new validator rejects.

- **Existing installations stay on the version they have** until a later
  release says otherwise. Nothing upgrades on its own: installs are pinned,
  and the `/sync` they carry cannot run.
- **New installations are unaffected** — a fresh `bin/init` gets the
  v1.0.0 lifecycle with nothing else writing to it.
- The v0.53.0 upgrade section and README now say this. The migration
  tooling stays: it is exercised by this repository's own ledger and is
  what the later release will use.
- The migration was also only tried against local copies of installed
  ledgers, some behind their remotes, and not against every install layout.

### `pass` and `reject` notes are not prefixed by hand (TASK-064)

`.claude/bin/task pass` records its note as `gate: <note>` and `reject` as
`gate not passed: <note>`; five places this Element ships told agents to
pass `--note "gate: …"` as well, so every history line read `gate: gate: …`.
`/auto-hotfix`, `/mission`, `/release-add` and the seeded done-gate now pass
the evidence alone and say the tool adds the prefix.

### TASK-062 closed

`bin/task pass` refused at first, correctly: this repository had never
declared what *done* means for its own tasks, and the module will not pass a
task against a gate that does not exist. `.claude/done-gate.md` now declares
it — the gates `CLAUDE.md` ("Verify before you finish") and CI already hold
every change to. It is not the gate the Element ships
(`seed/done-gate.md.template`).

---

## v0.53.0 — 2026-09-23

### The task system is `rasa.module.tasks` v1.0.0 — BREAKING ledger shape; not yet for existing installations

`rasa.module.tasks` was distilled from this Element in June, then rebuilt
for v1.0.0 against 558 real task files. That survey is the case for this
release: `status:` disagreed with its own directory in 301 of 536 files,
the spine declared ~15 invariants and checked none, and the state machine
had no operation at all for start, block, unblock or completion. This
Element kept shipping the shape the module replaced. From 0.53.0 it ships
the module.

**⚠️ BREAKING.** A 0.52-shaped ledger — `status:`, `category:`, five
stages, `HOTFIX-` ids — does not validate under the new
`.claude/bin/check-tasks`, and is not meant to. The update path converts it.
This is a minor bump by this repository's own precedent (v0.36.0, the last
task-status overhaul, and v0.49.0 were both breaking minors), though the
rule at the top of this file would call it major.

#### Upgrading an installed project — not yet

**Do not upgrade an existing installation to 0.53.x.** See v0.53.1: the
upgrade instructions first published here are withdrawn. New installations
are unaffected. What follows describes the migration for when a later
release opens it.

`bin/init` migrates the ledger **before** it seeds anything under `tasks/`
— `tasks/tasks.config.yml` carries the schema marker the converter reads as
"already migrated", so seeding it first would hide an old ledger for good.
If `tasks/` has uncommitted changes the migration is refused and every
`tasks/` seed is held back, with the command to finish printed. The result
is left uncommitted: read `tasks/MIGRATION-REVIEW.md`, fix what
`check-tasks` reports, commit the ledger on its own.

Tried against copies of five installed ledgers of up to 350 tasks: all
converted, with dates and authors read from git; the only errors left were
dangling ROADMAP lines — a line naming a task file that does not exist,
which the module never auto-fixes because only a person knows whether the
task was lost or the line is stale. Each is listed in the review file.

#### What ships

- **Vendored from the module, byte-identical to its `v1.0.0` tag
  (`f0ce5e1`):** `.claude/task-rules.md` (the spine), `.claude/bin/task`
  (twelve verbs — each one atomic write of frontmatter, `tasks/history.tsv`
  line and move), `.claude/bin/check-tasks` (every invariant the spine
  states, by id), `.claude/task-templates/`, `/task` `/backlog` `/roadmap`,
  and the `tasks/` seeds. `vendored.json` records every file's sha256;
  `bin/check-manifest` now fails on a vendored file edited in place, and
  `--vendor-from <checkout>` lists what moved upstream when re-vendoring.
- **The engineering half the module leaves to its parent domain:**
  `.claude/code-task-rules.md` (one task per PR; `review/` = an open PR,
  `completed/` = gate passed + merged; hotfixes as `priority: now`; gated
  files; the change ledger; postmortems; the parade) and a seeded
  `.claude/done-gate.md` (build, headless suite, paired test, run check,
  merged).
- **Retired:** `task-template{,-bug,-hotfix,-stub}.md` and
  `intake-template.md` (replaced by `task-templates/` and `tasks/intake.md`),
  and the `HOTFIX-` id space (a hotfix is a `defect` with `priority: now`).
  `/sync` archives and removes them from a project that never edited them.

#### Everything that files or moves a task now goes through `bin/task`

- **`/task-enforce`** files into `triage/` through `bin/task new` with
  `x-origin: auto-fallback`. It used to mint the file itself with seven
  keys the new validator rejects, and its allocator released the id lock
  before the file existed — the window duplicate ids in real ledgers came
  through. `stamp` writes only this domain's `x-` keys plus
  `priority`, bumps `updated` and re-records the task's digest (so its own
  write never reads as an unrecorded edit, I-34), and refuses the keys the
  lifecycle owns with the command to use instead.
- **`/task-guard`** files through `bin/task new` too (it used to file into
  `active/` with no phase, which v1.0.0 forbids); it links to the current
  task first, then to anything in `active/` or `review/`.
- **The spec-only fast-path** allowlist admits `tasks/history.tsv`, which
  every filing appends to; `tasks/tasks.config.yml` stays out.
- **~45 skills, modes and rules** that described `git mv` + `status:`
  moves, categories or the retired templates now name the verbs.

#### `/sync` works again

Rewritten around `sync.sh`: `fetch` (fresh clone; corrects lockfiles that
still point at the pre-rename `github.com/rasa-os/` URL), `plan` (releases
since the pin with ⚠ BREAKING flags; per-file update / new / **local edit**
/ kept / retired; the ledger's state), `keep`, and `apply` — which archives
every local edit it would overwrite (or `--hold`s them for the run),
archives and removes retired files, then runs the Element's `bin/init`.
`/sync-all` is the same with every local edit held. TASK-041 (the full
port with `/promote`) is unchanged.

#### Also

- `bin/init`: an `init-only-with-sha` seed that is not JSON
  (`tasks/tasks.config.yml`) is skipped on a re-run instead of being parsed
  as a lockfile and reported "unmergeable — fix or delete the file".
- `tasks/.gitignore` is seeded: the module ships none, so every install
  left the validator's `tasks/.state/` cache untracked.
- This repository's own ledger is migrated (61 tasks, zero errors), and this
  work is `TASK-062`.

---

## v0.52.1 — 2026-09-23

### A locked contract now stays locked, whatever bytes its stamp holds

`/contract`'s lock is the one mechanism that freezes a load-bearing
definition. On v0.52.0 it failed **open**: a UTF-8 BOM, CRLF line endings, a
deleted `is_locked` line or a value like `yes` all read as *unlocked*, so
`update` overwrote a frozen contract and exited 0. The rest of the same code
was no safer:

- an unlocked `update` on a CRLF stamp, or one with a trailing space on the
  closing fence, **appended** the new body instead of replacing it;
- a CRLF `bump` ledgered a version change that never reached the stamp;
- a duplicate `version:` key had both lines rewritten;
- `lock` on a stamp with no `is_locked` key ledgered "locked" and wrote
  nothing;
- a newline in `--owner` forged frontmatter keys, and a newline in `--why`
  forged an entry in the append-only ledger;
- **the edit guard failed open**: a locked stamp that was not valid UTF-8,
  or a Write larger than the command-line limit (the payload was passed to
  python as an argument), made the `PreToolUse` hook exit without printing a
  decision, so the edit went through;
- `update`, `bump`, `lock` and `unlock` accepted a path-shaped name such as
  `../../x` and rewrote files outside `contracts/`;
- an `update` racing a `lock` could land the pre-lock frontmatter over the
  locked stamp, leaving the ledger saying "locked" and the stamp unlocked;
- every rewrite left the stamp at mode 600, and `lock` streamed the body
  through awk, which drops text after a NUL byte on macOS.

**Now** readers tolerate a BOM, CRLF and blanks after a fence and take the
first occurrence of a key; the writer is an upsert that rewrites only the
frontmatter, copies the body byte for byte, preserves mode (read-only
included), refuses control characters (C0 and C1), the Unicode line and paragraph
separators and duplicate keys, renames atomically and reads the value back. **Only an
explicit `is_locked: false` is unlocked** — missing, invalid, duplicated or
unreadable is treated as locked, and `status` says so. `lock` and `unlock`
repair a missing or invalid key and ledger the repair; a duplicated key or a
stamp with no readable frontmatter is refused with hand-repair steps (see
`contract-rules.md`). Every name is validated; mutating commands take a
per-project mutex; the guard reads its payload from stdin and denies on
any failure once a path is under `contracts/`. PR #7 was the
specification; its code was not reused. A new exit code, 4, means a key
appears more than once.

`bin/test-contract` (37 cases) now runs in CI on ubuntu (mawk) and on stock
macOS bash 3.2. The same test fails 30 of 37 against v0.52.0.

#### Also in this release

- **The release record is complete.** Eight shipped changes that the
  v0.50.0 and v0.52.0 entries below never mentioned are listed there now,
  and v0.51.0 carries a known-issue note. The v0.51.0 and v0.52.0 tags are
  to be pushed alongside this release.
- **CI validates `rasa.json` against `RasaOS/schema`.** The job named
  "manifest + schema" never ran the validator; it does now, as a hard gate.

#### Upgrading

Nothing to migrate. No installed copy holds a contract stamp today, and
stamps written by v0.52.0 read correctly. A stamp whose lock was already
unreadable now shows `UNREADABLE (treated as LOCKED)`; repair it with
`/contract unlock <name> --why "…"`. `bin/test-contract` is repo tooling and
is not installed, so this is a patch.

---

## v0.52.0 — 2026-09-21

### The spec fast-path's allowlist is now checked by a program

`autonomy-rules.md` Exception 2 lets `/auto-task` and `/auto-phase` merge
spec-only PRs to `main` unattended. Its whole safety argument is one sentence:
*"The moment any non-allowlist file is in the change set, the fast-path is off
— no exceptions."*

**Nothing checked that.** There was no script behind either skill and no
`git diff --name-only` anywhere near them, so the sole autonomous path to
`main` rested on the authoring model correctly applying a glob list, from
prose, to its own change.

Every other gate here is a program — `class-guard.sh`, `tests-required.sh`,
`approval.sh`, `git-clean.sh`, `task-enforce.sh`'s PreToolUse deny. This one was
a paragraph. And a prose allowlist can be wrong for a long time unnoticed: this
one was silently corrupted from v0.48.0 to v0.49.0, a duplicated line that left
it not parsing as a list.

**`task-enforce.sh spec-gate`**, with no bypass variable:

```bash
task-enforce.sh spec-gate            # pre-push: the dirty tree
task-enforce.sh spec-gate --pr <N>   # pre-merge: the PUSHED artifact
```

The `--pr` form is load-bearing — the merge acts on the PR, not the working
tree, so what gets verified is what was actually pushed. The allowlist is now
data in one place, so prose and enforcement cannot drift apart again.

Fails closed wherever it cannot be sure: an empty change set, an unreadable PR
and a missing `gh` are all refusals. "Cannot check" is never "nothing to find."

#### What this does not change

Exception 2's reasoning stands and was not relitigated. Spec files do not
execute, the merge is reversible and leaves a PR record, and a mandatory
reviewer on every spec filing would be the expensive step that cries wolf. The
carve-out was sound; its precondition was unenforced.

#### Honest ceiling

A script cannot stop a model from typing `gh pr merge` regardless. This is a
mechanical answer that fails closed plus a contract requiring it — a hardened
convention, not enforcement. Real enforcement is branch protection on the
remote: the consumer's repo setting, outside this Element.

#### Also in this release (listed 2026-09-23; omitted when 0.52.0 shipped)

- **TASK-056** (`65ce6d7`) — a `$(cmd || echo unknown)` fallback wrote a
  stray `unknown` line into two ledgers in a commit-less repo.
- **TASK-025** (`a6bc272`) — a brownfield carve-out in `test-rules.md`
  sanctioning characterization tests, plus the `/pin-behavior` skill.
- **TASK-057** (`a6252fd`) — `/wrangle` files its remediation plan into
  `tasks/` instead of only rendering it.
- **TASK-023** (`5744521`) — re-scoped: the report template gains an
  Evidence section, so the `/goal` evaluator has something falsifiable to
  read. The evaluator is still not independent; it runs no tools.
- `773d89b` — `bin/init` writes a valid lockfile in a commit-less repo.
- `aea240e` — one `rev-parse` idiom across the Element.

---

## v0.51.0 — 2026-09-20

> **Known issue (noted 2026-09-23).** Like every version from v0.42.1
> (`93803ad`) on, v0.51.0 predates `773d89b`: `bin/init` run from a source
> checkout with no commits writes an invalid `.claude/rasa.lock.json`. Fixed
> in v0.52.0.

### /peer-review reads the PR again, and no longer forms its own verdict

Half of this is a regression repair. **v0.48.0 (`72f1149`) deleted
`/peer-review`'s entire `## Process` section** — 34 lines, including the only
instruction that fetched the PR from the remote:

```
gh pr diff <N>
gh pr view <N> --json files,title,body,headRefName,baseRefName,statusCheckRollup
```

After that, `gh pr diff` and `gh pr view` appeared **nowhere in the Element**,
and the skill's instruction to "read the diff" was satisfied — in the session
that wrote the change — by memory of having written it. The same commit botched
the spec-file allowlist repaired in v0.49.0.

**What changed.** `/peer-review` now fetches the artifact
(`peer-review.sh scope <N>`), runs the project's own checks, and hands the diff
to a context-isolated `auditor` subagent that never saw the change being
written. A `CRITICAL` finding **rejects** the PR. Approve and merge are no
longer adjacent, and approving before the auditor returns is called out as the
failure the contract exists to prevent.

`CRITICAL` blocks; `HIGH` does not. The auditor defines HIGH as "action this
batch" — a backlog horizon, not a merge verdict — and blocking on it across many
repos produces chronic false rejects on debt a diff merely brushes. A mandatory
step that cries wolf is the step that gets disabled. HIGH is named in the
approval body instead.

A reject is a **verdict, never a question**. Rule 2's "invocation is consent"
forbids asking, not stopping, so `/peer-review` never asks "merge anyway?".
It hands the PR back to its author rather than to a human.

**Rule 2 is amended for disclosure, not power.** The refusal needed no new
authorization — the grant is "for an accepted PR", and declining to accept falls
back to the rule's own default. Still exactly three carve-out bullets; this
narrows `/peer-review`'s authority rather than widening it.

#### What this buys, stated plainly

Re-deriving the verdict from the pushed artifact is the largest win and needed
no subagent at all. Context isolation is second: the reviewer never sees the
author's reasoning trace. Read-only tools are tamper-resistance — the reviewer
cannot quietly fix a defect and then bless it.

It is the **same model, same session, same credentials**. This is *decorrelated
error, not an independent party*, and nothing on the PR claims otherwise.
**Model diversity was considered and declined**: a weaker reviewer misses more,
and there is no second provider here.

No `independent` boolean is emitted anywhere. `rasa_actor()` and a GitHub login
are different namespaces with no mapping, so comparing them would report an
independence that was never verified. The record carries the *mechanism*
(`review_mode: delegated-subagent`) and the PR number.

#### Not closed by this

`/auto-task` and `/auto-phase` auto-merge their own spec PRs under
autonomy-rules Exception 2, ungraded by anyone, and never call `/peer-review`.
That is the door an autonomous fleet actually walks through. Filed separately.

---

## v0.50.0 — 2026-09-20

### Tasks and runs become records (the first half of the run record)

The Element could not answer "did that work?" about its own output. Tasks
terminated at merge with no outcome field, and three of the four writers that
create task files emitted no frontmatter at all. This ships the *shape* — the
task half is live, the run half is the model the writer lands against.

**`stamps.md` gains two adopted models.** `Stamp: task` — `id`, `category`,
`status`, `phase`, `owner`, `blocked_by`, `outcome`, `filed`, `origin`,
`severity`. `Stamp: run` — `run_id`, `kind`, `actor`, `actor_kind`, `status`,
`outcome`, `gate`, `task_refs`, `started`, `finished`, `duration_s`, `sha`,
`branch`. The `### task (proposed)` block is gone.

**Run identity is deliberately not on the task.** They are many-to-many: one
`/mission` run spans several tasks and renders one report, and one task is
re-attempted across runs via the `active ⇄ blocked` cycle — so a single-valued
`run_id` on the task is overwritten by attempt 2, destroying the history it
exists to record. Run records live at `tasks/runs/`, one file per run, opened
*before* the work (a record written only at the end cannot represent a run that
died, and dead runs are the escape rate). `attempts` is derived by counting
run records, never stored.

**`task-enforce.sh stamp <id> <key> <value>`** — a real upsert. `contract.sh`'s
`fm_set` has no insert branch: setting a missing key returns exit 0 with the
file byte-identical. `stamp` inserts, rewrites, refuses an unknown key (exit 2)
and fails loudly on a file with no frontmatter (exit 1).

**Three minters now emit frontmatter.** `task-guard.sh` wrote bold-markdown
body lines, so its stubs were uncountable by the two shipped stub-counters and
`release.sh` rendered them as `<title from spec — fill in later>` in
RELEASES.md. `/mvp` and `/prototype` specified frontmatter-free stubs — and
`/mvp` is the first skill a greenfield repo runs, which made *untracked* the
default starting state of every new project.

**Three title parsers now skip frontmatter.** `status.sh` and `dashboard.py`
read the first `# ` line, so a YAML comment inside frontmatter was displayed as
the task's name. `release.sh` additionally returned empty for task-guard's
em-dash H1.

**`task-enforce.sh status` gains an adoption metric** — a count of tasks whose
outcome is absent or `unrecorded`. Both counters now read frontmatter rather
than grepping the whole file, which had been matching body text.

**Two corrections to shipped rules.** `task-rules.md` claimed phase membership
lives in ROADMAP "nowhere else. Tasks don't declare their phase in their own
spec file" — untrue for some time, since the canonical frontmatter, all four
templates and both auto-minters emit one. ROADMAP stays authoritative; the
field is documented as a cache that ROADMAP wins over. And the proposed stamp
had no `category` row, so adopting it literally would have dropped the
discriminator ~20 skills hard-code.

#### Upgrading

Nothing to do. **Every new field is optional** with a declared default —
`category`→`spec`, `status`→the directory, `outcome`→`unrecorded`, and so on;
the full table is in `task-rules.md` "Backwards compatibility". No existing
task file becomes invalid and none needs re-filing, which is why this is a
MINOR. Required fields would have been a MAJOR under this Element's own rule.

#### Also in this tag (listed 2026-09-23; omitted when 0.50.0 shipped)

- **TASK-019** (`a4747c9`) — one actor identity at six provenance sites:
  `RASA_ACTOR`, then `git config user.name`, then the OS user. Nothing sets
  `RASA_ACTOR` yet, so agent runs still record the git name.
- **TASK-020** (`d3a055a`, partial) — `runs.sh`, the run ledger: the
  autonomy report can be recorded, not only rendered. No skill calls it yet,
  so the task stays open.

---

## v0.49.0 — 2026-09-20

### The production test gate could pass having run nothing (BREAKING for prod releases)

**⚠️ BREAKING for production releases**, despite the minor bump: a prod-class
deploy whose suite would run no tests now FAILS. Below prod class nothing
changes — it warns and passes.

A fresh `bin/init` install could complete a full production release having
executed zero tests and exit 0. Measured end to end: `FORCE_APPROVAL=1
./build/deploy --env=prod --intent=release` printed `Suite 'pre-deploy' has no
tests listed. Skipping.`, then `SHIPPING to prod`, then `✓ release complete`.

There were **three** ways to report green having run nothing, all reproduced:

| Input | Was |
|---|---|
| `tests: []` — the seeded default | `Skipping.` → exit 0 |
| `tests: [alpha]` — inline-flow YAML | parsed as **zero** tests → exit 0 |
| suite lists `alpha`, stamps hold `alpha` + `alpha-extended` | ran the **wrong** stamp, printed `✓ pass` |

The third is the worst. A *correctly spelled* entry produced a false PASS: the
lookup was `grep -lE "^name:...${NAME}\b" | head -1`, and `\b` treats a hyphen
as a word boundary. If you have ever read a green gate whose stamp names share
a prefix, it may not have run what you think.

#### What changed

- **`build/gates/tests-required.sh`** (new) — refuses a prod-class deploy whose
  suite would run nothing. **No bypass environment variable**, same precedent as
  `class-guard.sh`. Placed beside class-guard in `build/deploy`, the only
  placement that `--skip-tests`, `--skip-gates`, `--dry-run` and env-var
  equivalents all fail to reach.
- **`build/gates/suite-lib.sh`** (new) — one parser shared by the gate and
  `30-test.sh`, so they cannot disagree about what "empty" means. Accepts block
  and inline-flow YAML at any indent; refuses forms it will not guess at.
- **`--skip-tests` is REFUSED at prod class** (exit 2). It previously shipped a
  failing test to production at exit 0 and filed a plain ✓ in the deploys ledger.
- **`30-test.sh` rewritten** — exact stamp lookup, ambiguity reported rather than
  silently resolved, failing test output printed instead of sent to `/dev/null`,
  and the stamp-not-found branch revived (it was dead code under `set -euo
  pipefail` and exited with no diagnostic at all).
- **Quarantine is honored for the first time.** `test-rules.md` has promised
  skip-and-warn since before the stage could parse `status:`. A quarantined
  member does not count as having run, so an all-quarantined suite is an empty
  suite. `status: retired` on a listed member now fails rather than being
  skipped — otherwise it was a permanent silent bypass.
- **`ENV_CLASS` reconciled.** `build/deploy` used a substring test while
  `class-guard.sh` used tokens, so `--env=preprod` printed
  `(class: unclassified)` and bannered `(class: prod)` one line later.
  `preprod`, `nonprod`, `myprod`, `alive-service` and `reproduction-test` were
  being mis-escalated to production by the driver. Now token-matched, which only
  relaxes the driver and never un-guards anything class-guard calls prod.
- **`env.sh` can no longer hijack the gates.** It is sourced into the driver's
  shell, so `BUILD_DIR=/tmp/evil` redirected every gate — verified to make a
  stub class-guard allow a deploy into production. Both paths are now re-derived
  after the source.

#### Consumer-visible: your suite file is now yours

`tests/suites/pre-deploy.md` moves from `directory-mirror` to `seed` +
`skip-if-exists`. **Re-running `bin/init` previously reverted a populated
`tests:` array to `tests: []`, silently.** It no longer does. This had to land
in the same release, or the update delivering the gate would have manufactured
the empty suite the gate then treats as fatal.

No `prod-gate.md` is shipped, deliberately — selection is first-match-on-
existence, so an empty one would win over your populated `pre-deploy.md` and
*remove* production coverage.

#### If this blocks your release

The gate's own refusal message is the migration guide: it names the suite file,
gives the one-line fix, and lists every active stamp you already have that is
wired into no suite. No deprecation window and no opt-out flag — an
`allow_empty:` escape was considered and rejected as re-creating the vacuous
pass. The escape hatch is "write one test"; `test-rules.md` sanctions a single
bash script in `tests/scripts/` for a repo that has none.

---

## v0.48.1 — 2026-09-19

### The Element's own source URL was dead, and `bin/init` handed it to every consumer

`source.repo` in `rasa.json` read `https://github.com/rasa-os/domain-code`.
The org is **`RasaOS`** — no hyphen. That URL returns **404**.

This was not cosmetic. `bin/init` reads `source.repo` and writes it into two
places in every install:

- the consumer's `.claude/rasa.lock.json` (`element.repo`), and
- the `kit/<element>/` stash's `origin` remote, via
  `git -C "$KIT_DIR" remote set-url origin "$ELEMENT_REPO"`.

The kit stash exists *specifically* to power `/sync` and `/promote`, both of
which fetch and push against that remote. So every consumer installed since the
`/kit`-aware `bin/init` landed in v0.42.1 got a stash wired to a non-existent
repo, and neither skill could ever have worked. Reproduced by hand:
`git ls-remote origin` in a freshly-installed stash fails; after the fix it
succeeds.

`seed/rasa.lock.json.template` carried the same dead URL independently, so a
lockfile written from the template — rather than stamped by `bin/init` — was
wrong too. Both are fixed.

The Element's own `README.md:10` has said `github.com/RasaOS/domain-code`
throughout; the manifest simply disagreed with it. Across the sibling Element
library, 45 manifests use `RasaOS` and 3 use `rasa-os` — this is a typo, not a
convention.

#### Existing installs are NOT repaired by upgrading

`element` is not in `CONSUMER_OWNED` (which is `('overrides',)`), so
`merge_stamp` takes the **new** manifest's value on every re-init. Re-running
`bin/init` against this version therefore *does* repair the lockfile — but note
the inverse was also true: any consumer that hand-fixed its lockfile had the
broken value restamped on the next re-init.

The `kit/` stash is **not** repaired automatically: `bin/init` skips a stash
that already exists (`kit: … already present (left as-is)`). Existing consumers
must fix that remote by hand:

```sh
git -C kit/domain-code remote set-url origin https://github.com/RasaOS/domain-code
```

Known affected: `vsi-ios` (fixed at install time), `vsi-web` (pinned v0.42.1,
still carries the dead URL).

#### Not fixed here

`$schema` points at `https://rasa-os.github.io/schema/rasa.schema.v1.json`,
which also 404s — as does the `rasaos.github.io` spelling, so the schema is
simply not published anywhere. Nothing fetches it at install time (it is an
identifier, not a dependency), and the same string appears across the whole
Element library, so correcting it is an ecosystem-wide change and not this
patch's business. `rasa.domain.legal` and `rasa.orchestrator.workspace` carry
the same `rasa-os` repo typo in their own manifests and need the same fix in
their own repos.

## v0.48.0 — 2026-09-19

### Release planning and bundling — and the tracker was broken on install

`tasks/RELEASES.md` has never worked in a fresh project. Two shipped
files described it and they contradicted each other:

- **`seed/RELEASES.md.template`** — the file that actually lands on disk —
  described a forward-looking plan: *"Each entry declares a release's
  scope … before it ships,"* with 📋 Planned / 🚧 In progress / ✅ Shipped.
- **`content/release-rules.md`** — the file the skills read — said *"The
  📋 Planned state from earlier kit versions is gone"* and specified a
  single 🚧 Next accumulator that tasks append to **after** they land.

The seed produced **zero** 🚧 entries. `/release-add` requires exactly one
and stops otherwise, so it hard-stopped on its first invocation in every
fresh install. `/release` had no manifest to read.

Nobody saw an error, because **`/peer-review` shipped the workaround** —
it caught that failure and downgraded it to "a non-blocking note." So
every merged PR in every fresh project emitted that note and nothing was
ever tracked.

Two more, found while fixing it:

- **`{{NEXT}}` was never substituted.** The seed is `skip-if-exists`,
  which never reaches substitution, and `bin/init` defines seven keys
  that do not include it. Every install has the literal string
  `## v{{NEXT}} — 📋 Planned` sitting on disk.
- **`/roadmap` was a third model.** It resolves a task's shipped version
  from phases in the seed's `**Scope.**` block, which the rules model
  never produces — so its "Shipped in" column has resolved to
  `(pre-versioning)` for everything, always.

The ask and the bug were the same work. The revoking sentence is deleted;
the forward-looking model wins.

#### Targeted vs Bundled — two layers, two sections

| | |
|---|---|
| **`### Targeted`** | Fluid. Any task status. Moved freely between releases. **Never read by `/release`.** |
| **`### Bundled`** | Committed. Requires `tasks/completed/<ID>-*.md`. This is the manifest. |

Separate **sections**, not two labels on one list — that is what makes
the ship-time logic structurally unable to touch the fluid layer. A plan
can be wrong all week at no risk.

Bundling is harder to undo than targeting by construction: targeting is
ungated while bundling requires completed work; bundling writes an
approval line; targeted work is not in the manifest and cannot ship by
accident; and shipping is terminal, with the manifest simultaneously
frozen inside the annotated tag's message body.

#### New — `/release-plan` and `release.sh`

`/release-plan` creates a release **before anything is in it** and aims
work at it. `release.sh` owns the mechanics: `check` `manifest` `list`
`state` `find` `create` `target` `untarget` `bundle` `ship`.

Targeting is idempotent and exclusive — targeting an id that is targeted
elsewhere *moves* it in one edit, so an id is never in two releases.
🚧 is **derived, not declared**: it means "has bundled work," and the
first successful bundle flips 📋 → 🚧. Multiple open releases are legal
and expected; the old "exactly one 🚧" invariant is gone, because it was
the thing that hard-stopped.

#### Invocation is approval

Running `/release-add` **is** the approval act. Recorded once per release
as `**Approved.** <user> via invocation` — the same `invocation` token
the deploy ledger writes, so `grep -r invocation` joins a release to the
run that shipped it. No prompt: `/release` has published
invocation-is-consent since v0.33.0, a prompt cannot be answered from a
shell with no controlling terminal, and recording an approver for a
prompt that never fired would put a lie in an audit trail.

#### `/release-add` now moves the spec when git proves the merge

Nothing in the mainline flow owned the `active/` → `completed/`
transition — `/peer-review` merges without moving the spec — so
spec-in-`active/` plus merged-in-git is the *normal* post-merge state,
and it is exactly what the completion gate refuses. `/release-add` is the
only skill that runs at the moment the transition becomes true, so it
does the `git mv` on conclusive evidence (the id named in a commit
subject since the last tag) and says what it did. Nothing weaker moves a
spec, and `/peer-review` was deliberately left alone.

#### Neither new surface commits

`git-clean.sh` counts `tasks/` as dirty for production. So a release that
auto-committed the tracker, or exempted it from the clean-tree check,
would pass its own preflight and then **fail the prod pipeline on the
file it just exempted** — the exact class v0.47.1 was cut to kill. This
refuted the mechanism all three candidate designs shared. Planning edits
are ordinary doc edits; both skills print the commit command and run
nothing.

`/release` Step 1 also stops writing. It previously *silently added*
missed ids during preflight — a write during the step that just asserted
the tree was clean. It is now two read-only reports, and the ship-time
prune that **deleted** unmerged ids outright is gone.

#### Corrected: the tag example was never real

`release-rules.md` documented `tag v0.37.0`. The pipeline has never
produced a bare-version tag — `environment.sh` emits
`v<semver>-<sha>-<env>`, and `git rev-parse v0.37.0` does not resolve.
Shipped entries now record the stamped tag, which is also the join key to
`deploys/records/`.

#### Existing installs

`seed/RELEASES.md.template` is `skip-if-exists`, so **nobody's file is
touched**. `check` detects a pre-v0.48.0 tracker and prints the remedy:
rename to `tasks/RELEASES.legacy.md` and start fresh. **Nothing is
rewritten automatically.** Of the nine sibling installs, eight are
untouched placeholders with nothing to lose; one — `kernel` — holds 410
lines of real hand-written history in a third shape that a migrator would
mangle. That is why no `migrate` verb exists.

#### Deliberately not built

A per-release record store and generated index (~750 lines; the
frontmatter parser silently returns empty on CRLF, a BOM, or a trailing
space after `---`). A `migrate` verb. A `/releases` renderer —
`/release-plan` with no args renders, and `cat tasks/RELEASES.md` is the
whole archive. `ios-release` is untouched: it never tags, never advances
the tracker, and hard-requires a typed confirmation that inverts
`/release`'s stated contract — all of which predates this work and is a
genuine product decision, filed as the first follow-up.

---

## v0.47.2 — 2026-09-19

### The rest of the pre-push audit — four silent-success failures

Every one of these reported success while doing the wrong thing. That is
the class v0.43.1 exists to eliminate, and four more of them were living
in code written this same week.

#### The ship log silently discarded 75% of its entries

`open` reserved a separate `.$id.lock`, and `close` deleted it. So a
second `open` in the same second found no lock, reused the id, and
**overwrote the completed record**. Measured: **8 back-to-back deploys
left 2 record files** — only `v8` and `v4` survived — and `check` still
reported `✓ ledger consistent`.

An audit trail that discards entries while claiming health is worse than
no audit trail, because you would trust it.

The **record file itself** is now the reservation, claimed with
noclobber. It is never removed, so the name can never be reused. Verified:
8 rapid open/close cycles leave 8 records with all 8 tags, plus 6
concurrent opens all distinct.

#### Every ledger view was empty under a path containing a space

`for f in $(ls …)` word-splits. In a repo at `~/code/my project/`, `list`
printed nothing, the index had zero rows, and `check` exited 3 reporting
drift it could not fix — while the records sat on disk. Now a
`while IFS= read -r` fed by process substitution (**not** a pipe — the
loop must stay in-shell so counters survive). Fixed in `deploys.sh` ×2
and `task-enforce.sh` ×1.

#### `bin/init` destroyed the files `overrides[]` exists to protect

v0.43.1 made `bin/init` *preserve* `overrides[]` across a re-run. It never
**read** it. So the copy loop overwrote every overridden file anyway —
including `build/stages/20-build.sh`, which `/setup-deploy` writes the
project's real build command into and which reverts to a `TODO: configure`
stub that `exit 1`s.

With `/sync` dead, re-running `bin/init` *is* the update path. So the
update path was destroying the project it updated, in the release that
told people the re-run was safe.

`shutil.copytree` cannot skip per-file, so `directory-mirror` now walks
and honours overrides, and `file-replace` checks too. A protected file
prints `· keep (overridden): <path>`.

#### `preprod` and `nonprod` were production

The name heuristic was a substring test, and far too greedy. `preprod`,
`pre-prod`, `nonprod`, `non-prod` all escalated to production and
**hard-locked `/deploy` with no config escape** — and so did
`reproduction-test` (re**prod**uction) and `alive-service` (a**live**),
which are not even close.

Now a TOKEN test: split on `- _ .`, escalate when a token *starts with*
`prod` or `live`, with an explicit negative list checked first because
`pre-prod` tokenizes to a bare `prod`. Escalation still only goes up.
Verified across 16 names: `production-us`, `us-prod`, `us-live`, `PROD`
and a `prod-eu` declaring `dev` all still escalate; the six false
positives are free.

#### Swept `--intent` into 13 shipped call sites, and added a gate

v0.45.0 made `--intent` mandatory and left twelve shipped invocations
exiting 2 — including `/setup-deploy`'s own verification step, so the
skill that sets up the pipeline told you to run a command that fails.

New **`bin/check-invocations`**, wired into CI as a hard gate: a command
in shipped documentation is a command a consumer will paste. Hand
enumeration missed half of these on the first pass, which is the argument
for a gate rather than a sweep. It also reports dangling `/slash`
references — advisory, with Claude Code built-ins allowlisted, because a
gate that fails CI on `/help` is a gate someone disables. 14 remain; that
is a content decision.

#### One note on process

The first version of `bin/check-invocations` was written with a heredoc
that contained its own `EOF` markers, so it was silently truncated at 44
lines mid-loop — and then printed `clean` because it never ran the checks.
The invocation checker's first act was to be a silent-success failure.
Caught by reading the file rather than trusting its output.

---

## v0.47.1 — 2026-09-19

### Two defects found by a pre-push audit, before any of this reached anyone

Both were in code written earlier in this same sequence. Both were found
by adversarial review and reproduced by hand, not by reading.

#### `/env-sync fingerprint` printed private key material

`env-sync.sh` claimed, in its own header, that it "NEVER prints file
contents" and that its stdout is safe to put in a model's context.
**That claim was false**, and the failure landed on the exact command
`SKILL.md` tells the agent to use *instead of* `cat`.

A multi-line value — a PEM key in a `.env`, which is entirely ordinary:

```
PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"
```

…was parsed with `awk -F=`, so every continuation line became its own
"assignment" and the key body was printed as a key NAME.

`key_map` now tracks quote continuation and skips the body. Note that a
line-shape guard alone is **not** sufficient — base64 padding means a
line like `MIIEowIBAAKCAQEA==` matches `IDENT=` and would still print a
prefix of the key. The state machine is what actually closes it.

The header claim is now scoped and honest: it emits key names and
`set`/`empty`, and says plainly that it is a parser, not a substitute for
not pointing an agent at a credential file.

Verified against double-quoted and single-quoted multi-line values,
base64 padding, `export `-prefixed keys, and empty values: no value
material in output, all seven keys still reported correctly.

#### Every pipeline release failed its own preflight

`build/deploy` opens a ship-log record **before** the stages run
(`content/build/deploy:185`). `git-clean.sh` then ran unfiltered for
`ENV_CLASS=prod`. So a release from a **perfectly clean tree** failed
stage 10 on the record it had just written — **100% of pipeline releases,
including every `/release` rerouted through the pipeline in v0.45.0.**

The v0.47.0 fix excluded bookkeeping for non-prod only, which left
production — the half that matters — broken.

Now two tiers:

- **Always excluded:** `deploys/`, `build/deploy-log.md`. Written *by
  this pipeline, during the run being gated*. Counting them is
  self-referential.
- **Excluded for non-prod only:** `tasks/`. A different system's
  bookkeeping, representing work in progress; a production release
  legitimately should not carry uncommitted task churn.
- `BOOKKEEPING_STRICT=1` excludes nothing, anywhere.

Also fixed while in there: the gate now anchors at the repo root, so it
no longer reports a clean tree when invoked from a subdirectory while the
rest of the repo is dirty. (`:/` as a pathspec base does **not** combine
with `:(exclude)` — verified; `cd` to the toplevel is what works.)

Verified: release on a clean tree passes; a second release with the first
one's records present passes; prod still blocks task churn and any real
code change; staging still passes with task churn; a dirty file outside
the cwd is now detected from a subdirectory.

#### Still open from the audit, deliberately not in this patch

Ranked, for the next patch: ledger records can overwrite each other when
two land in the same second (the `.lock` is released before the `.md` is
written, so the `.md` itself should be the reservation); `for f in $(ls
…)` breaks every ledger view in a repo path containing a space;
`bin/init` re-run still overwrites `build/stages/*` because `overrides[]`
is preserved but never *read*; `preprod`/`nonprod` classify as production
via substring match with no escape; ~12 shipped call sites still invoke
`./build/deploy` without the now-mandatory `--intent`.

---

## v0.47.0 — 2026-09-19

### Task enforcement — no code change without a task, at CHANGE time

`task-rules.md` has said since early on that every code and running-config
change is task-linked and that a stub is acceptable but nothing is not.
Nothing enforced it. `/task-guard` looks like the enforcement and is not:
it is a git `pre-commit` hook, so it fires after N edits have already
landed, and its own SKILL.md sells **"never blocks a commit"**. That is a
reconciler, not a gate.

#### New — `/task-enforce`, a `PreToolUse` guard that denies

On `Edit|Write|MultiEdit|NotebookEdit`, keyed on a **committed** config so
the setting binds every contributor rather than living in one machine's
`.git/hooks`:

1. Classify the path — `code`, `docs`, or `meta`.
2. `docs` and `meta` → **recorded, allowed**. Touching a README is not a
   task.
3. `code` with a linked task → recorded, allowed.
4. `code` with nothing linked → **DENIED**. A stub is filed, linked, and
   the retry proceeds.

**One deny per task, not per edit.** The deny sets the current-task
pointer, so the immediate retry succeeds and everything after it is
linked. The cost of the audit trail is a single interrupted tool call.

The deny reason names the filed task and says to retry — and says the
title came from a filename, not from intent, so go fix it. `status` counts
stubs still carrying `origin: auto-fallback` so they cannot quietly
accumulate.

#### `audit_anyway` ships NON-EMPTY — this is the point of the release

```
.claude/environments.json
.claude/env-transport.md
build/environments/*/env.sh
build/environments/*/deploy.sh
```

The `.claude/**` exemption exists so a README touch is not a task. It does
**not** exist so the files that define what production *is* can be edited
untracked.

`.claude/environments.json` carries each environment's `class`, which
v0.44.0 made the thing that decides whether `/deploy` may proceed. Without
this override, an agent flipping `"class": "prod"` to `"staging"` would
trigger no guard, mint no task, write no ledger row, and be invisible to
the commit-time reconciler — and the next `/deploy` would reach production
**legitimately, through a gate working exactly as designed**. Same hole
covered `.claude/env-transport.md`, which names where production
credentials get shipped.

Removing these four is a decision to accept that hole.

#### Ledger — per-day-per-task, regenerated

Changes append to `tasks/changes/<date>-<TASK>.md`; `tasks/CHANGES.md` is
regenerated from them. **Not one appended table**: a single append-only
file conflicts on every PR the moment two long-lived branches exist, and a
ledger that conflicts on every PR gets deleted. Same discipline as
`deploys/`.

#### IDs use a real mutex

`mkdir` is atomic; `set -C` on a filename is not enough here. Two sessions
both compute `TASK-012`, write `TASK-012-<different-slug>.md`, and **both
succeed because the paths differ**. Verified: six concurrent mints produce
six distinct ids.

#### `git-clean.sh` — bookkeeping is not dirtiness, and the pipeline was deadlocking itself

Found by running a staging deploy **twice**, which nothing had done
before: `build/deploy` writes `deploys/records/<id>.md` and appends to
`build/deploy-log.md`, so the first deploy succeeded, wrote its own
record, and **the second failed this gate on the evidence of the first.**
A deploy pipeline deadlocked by its own audit trail. It reads fine; it
only shows up when you run it twice.

`tasks/`, `deploys/` and `build/deploy-log.md` are now excluded for
non-production classes. A real code change still blocks everywhere.

Enforcement writes into `tasks/` as you work and does not stage it.
Counting that as a dirty tree makes the inner loop *edit → deploy to
staging → look* demand a commit on every iteration; the second time that
bites, someone aliases `FORCE_DIRTY=1` — which is blanket, so the
**production** clean-tree check goes with it.

`ENV_CLASS=prod` stays unfiltered; `BOOKKEEPING_STRICT=1` is unfiltered
everywhere (`TASK_CHURN_STRICT` still honoured). The audit system must
never be the reason a deploy gate fires — operators disable the gate that
costs them, not the one that protects them.

#### Honest limits, stated in the shipped rules

Not buried:

- **Raw `Bash` writes bypass the guard entirely** — `cat >`, `sed -i`,
  `git apply`, codemods are not `Edit`/`Write` tool calls, so no
  `PreToolUse` hook sees them. `/contract` concedes the identical hole.
  `/task-guard` catches those at commit time, which is exactly why it was
  retargeted as the reconciler rather than replaced.
- `--no-verify` bypasses the reconciler; merge commits never run
  `pre-commit`.
- The config is class `meta`, so enforcement can be switched **off**
  without filing a task. Deliberate — the alternative is not being able to
  turn it off without its own permission.

The claim that holds, and the only one made: *no Claude Code `Edit`/`Write`
to a code path happens without a linked task, and every classified change
lands in the ledger.*

#### Fails closed on a broken interpreter

If `python3` is unavailable the guard **denies** with an explanation
rather than allowing. The contract is "no code change without an audit
trail"; allowing on a broken interpreter would quietly void it. `bin/init`
already hard-requires `python3`.

#### Smaller

- `task-rules.md` gains an enforcement pointer at the top; `/task-guard`'s
  SKILL.md now says where it sits relative to the gate, so the two read as
  layers rather than rivals. `/task-guard`'s "never blocks" promise is
  still true **of it**.
- Auto-filed stubs carry real frontmatter (`id`, `category`, `phase`,
  `status`, `filed`, `origin`) and the literal `STATUS: STUB` marker that
  `/backlog` greps for. `/task-guard`'s stub had no frontmatter at all, so
  auto-stubs rendered as `Spec` and were invisible to any frontmatter
  query.
- Ships `enabled: false`. This Element installs into existing projects and
  a gate that switches itself on mid-stream is a gate people delete.

#### A bug worth naming, found by testing rather than reading

The classifier expanded its glob lists unquoted so the shell would
word-split them — and without `set -f` the shell **pathname-expanded them
against the cwd first**. `*.md` became whatever `.md` files happened to be
sitting there and `tasks/**` became the real subdirectories, so `README.md`
classified as `code` and every documentation edit would have filed a task.
It read correctly and behaved wrongly.

#### Verified

Deny-then-allow lifecycle; `docs`/`meta` never gated; classification
correct across 13 paths including all four `audit_anyway` overrides; the
unlinked `.claude/environments.json` edit now denies; ledger written and
index regenerated; stub frontmatter correct; six concurrent mints give six
ids; `git-clean` passes on task churn for non-prod and blocks it for prod
and under `TASK_CHURN_STRICT=1`, while a real code change still blocks
everywhere; deny payload is valid JSON with `permissionDecision: deny`.
37/37 scripts clean under `bin/check-bash32`.

---

## v0.46.0 — 2026-09-19

### Config transport — getting env files onto your other machine, safely

Credentials live in gitignored per-env dotfiles. Simple, and it works
right up to the second machine, where the file does not exist and nothing
in the repo can tell you what was in it. `/import-env` and `/export-env`
move variable **names** and stamps; they never move values, by
construction. This moves the values.

#### New — `/env-sync`

`protect` · `status` · `fingerprint` · `command` · `push` · `pull` · `parity`

Transport is over **ssh/scp to a host the user names**. Nothing else.

#### The safety properties are structural, not promises

1. **The script never prints file contents.** Not on status, not on
   parity, not on error. Its stdout is safe to put in a model's context —
   the AI orchestrates a byte-mover it cannot see through. Verified by a
   leak audit that greps every output, every ledger record, the generated
   index and `.gitignore` for the actual secret values.
2. **The destination is an argument.** Never inferred from a git remote,
   ssh config, `known_hosts`, shell history, or a `deploy_to` in the
   registry. No argument, no transfer.
3. **It refuses a path `git check-ignore` does not claim.** You cannot
   transport a committable secret — that is the check that stops one
   becoming a commit.
4. **No per-key value digest, deliberately.** Secrets are low-entropy
   enough that a per-key hash is brute-forceable, so a "helpful" per-key
   fingerprint would be a value oracle. Fingerprints are a whole-file
   digest plus a key-name/`set`-or-`empty` map. Key names are already in
   the committed `.env-template`; values never leave the file. The cost,
   stated rather than hidden: parity can tell you **that** two files
   differ, not **where**.

#### Two things found by reading the existing code, not assumed

- **`/secrets` makes `.env` a symlink** to an out-of-repo store
  (`secrets.sh:209-223`). A digest or an `rsync` that does not follow
  symlinks silently reports on the link instead of the credentials. Every
  read here follows the link; `scp` follows by default. Verified: pushing
  a symlinked `.env` sends the store's contents, not the link.
- **`secrets.sh:225-229` adds only the literal `.env` to `.gitignore`.**
  So `.env.staging` and `.env.production` are unignored by default — their
  bytes sitting in the repo tree waiting to be committed. `protect`
  idempotently adds `.env`, `.env.*` and `!.env-template`, and runs before
  any verb that touches a file.

#### Refusals that give the right advice

A **tracked** env file and a merely **unignored** one are different
problems, and `protect` only fixes the second. Transporting a tracked file
is refused with: the credentials are already in history on every clone and
fork, moving the file does not undo that, adding it to `.gitignore` does
not either — rotate them, `git rm --cached`, then protect, then transport
the new values.

A `pull` **refuses to overwrite a symlink**, which would orphan the
`/secrets` store, and backs up an existing real file before writing.

#### `command` is a first-class outcome

`env-sync.sh command push staging user@host:/path` **prints the command
and runs nothing**. When the destination needs a passphrase, a hardware
key, a jump host or a VPN this session cannot reach, handing the operator
the exact line is the answer — not a consolation prize. You asked for
"helping the user send those configs"; this is that path.

#### One ledger, not two

A transfer writes `deploys/records/ENV-<ts>-<env>.md` alongside the deploy
and release records, so `/deploys` reads everything that went out. The
record holds **that** it happened, to which **named host**, when, and the
digest — never contents, never the remote path (a path leaks deployment
structure and buys nothing for parity).

The ledger glob widened from `DEP-*` to `???-*`; `deploys.sh check` counts
any `[A-Z]{3}-` row. "What went out and where" is one question, not two.

#### New — `seed/env-transport.md.template` → `.claude/env-transport.md`

Project-owned map of which machines hold which env profiles. **Names and
paths only.** It is a convenience lookup, explicitly *not* an
authorization: `/env-sync` still only sends where the user names.

#### Deliberately not done

- **No per-environment secret stores.** `/secrets` keeps one store behind
  a symlinked `.env`; a per-env store plus a transport leg collide on
  every receiving machine, because `scp` deposits a real file and the
  store expects a link. The `dev`-vs-higher asymmetry stands, and
  `env-rules.md` should say so.
- **No third-party routes.** If ssh cannot reach the host, the answer is
  the printed command, not a bucket.

#### Verified

Leak audit clean across all outputs, records, index and `.gitignore`.
Tracked-file refusal (rc 3) and unignored refusal (rc 3) give distinct
advice; destination without a host rejected (rc 2); symlink digest matches
the store byte-for-byte; push through a symlink sends contents; pull over a
symlink refused (rc 1); `command` runs nothing. Deploy + release + transfer
all land in one ledger, `check` consistent. 36/36 scripts clean under
`bin/check-bash32`.

---

## v0.45.0 — 2026-09-19

### The ship log — what went out, where, and whether it worked

v0.44.0 made direction enforceable. This makes it **answerable**.

Before now there were two half-ledgers that could not be joined:
`build/deploy` appended a row to `build/deploy-log.md` but never tagged,
and `/release` tagged but ran its own discovered deploy command and wrote
nothing at all. So "what went to staging on the 14th, and who sent it"
had no answer, and a production release left no trace in either.

#### New — `deploys/`, a real ledger

```
deploys/records/<id>.md     one file per execution, YAML frontmatter
deploys/DEPLOYS.md          regenerated view; never hand-edited
```

**Records are the truth; the index is derived.** One file per execution
means two concurrent branches touch different files. A single append-only
markdown table conflicts on every PR the moment there is a second
long-lived branch, and a ledger that conflicts on every PR gets deleted.

Each record carries `kind` (deploy or release), `environment`, `class`,
`tag`, `sha`, `branch`, `user`, `host`, `started`/`finished`, `status`,
`duration_s`, `error_stage`, `approval`, and `task_refs` — the last left
empty until task enforcement lands in v0.47.0 and can populate it.

IDs are `DEP-YYYYMMDD-HHMMSS-<env>` with a collision suffix, reserved
with `noclobber` on the **id** rather than on a filename. A counter races:
two worktrees both read `12`, both write `TASK-012-<different-slug>.md`,
and both succeed because the slugs differ. Verified with five concurrent
opens inside the same second — five distinct ids, no collision.

**No secrets, ever.** Not values, not env-file contents, not command
output that might carry either. A record holds what shipped, where, when,
and by whom.

#### New — `/deploys`

Read-only reader over the ledger. `list`, `list --env staging`, `show
<id>`, `check`. It never runs a deploy.

`deploys.sh check` exits 3 when the index disagrees with the records, and
warns about runs stuck `in-flight` — a process that died without closing.
An empty ledger is reported as "nothing has shipped through the pipeline
yet" rather than as an empty history, which are different facts.

#### `/release` now routes through the pipeline

Step 5 previously ran a deploy command discovered from CLAUDE.md, which
meant a **production release bypassed the class guard, the approval gate
and every log**. It now prefers `./build/deploy --env=<prod-env>
--intent=release`, resolving the production environment from the registry
via `environment.sh prod-env` rather than guessing — and stopping with an
explanation when the project has declared no production class, instead of
letting the guard produce the error later.

The no-pipeline fallback remains, but now has to **say so** in the release
report: that the deploy did not go through the pipeline, and therefore has
no record, no class guard and no approval gate.

#### Consent: invocation is the gate of record

`/release` has published invocation-is-consent since v0.33.0. The pipeline
now records that honestly as `approval: invocation`. It does **not** stack
a confirmation prompt on top, which would contradict the contract the
skill states five times over — and, more to the point, a prompt cannot be
answered from a tool-driven shell, which has no controlling terminal.
Recording an approver for a prompt that never fired would put a lie in an
audit trail.

`gates/approval.sh` is unchanged and still runs for a human driving
`./build/deploy` from a terminal, where a prompt can actually be answered.
That is the split: **invocation is consent through the skill; the prompt
is for the CLI.**

#### `--intent` is now REQUIRED

The v0.44.0 deprecation window is closed. An absent `--intent` exits 2
with the target's class in the message. Deriving direction silently is how
"I thought I was deploying to staging" happens.

#### Smaller

- A run refused by `class-guard.sh` leaves **no record** — a refusal is
  not a deploy. The ledger opens only after the guard passes.
- `build/deploy` reports the record id on both success and failure.
- `seed/deploy-log.md.template` marked **superseded**. The one-line append
  still happens when the file exists, so existing history does not stop
  mid-stream, but the header now says which ledger is authoritative.
- Fixed three `set -o pipefail` bugs in `deploys.sh` found by testing: a
  `grep`/`ls` that correctly finds nothing exits 1 and takes the script
  with it. `check` on an empty ledger, `list` on an empty ledger, and the
  in-flight scan all hit this.
- `open` regenerates the index, not just `close` — otherwise every
  in-flight deploy reported false drift for the duration of its own run.

#### Verified

`--intent` required (exit 2); deploy and release both recorded with the
right `kind`/`class`/`approval`; a refused prod deploy adds no record;
`check` returns 0 clean, 3 on a deleted index row, 0 after regenerate, and
warns on in-flight; five concurrent opens produce five ids. 35/35 scripts
clean under `bin/check-bash32`.

#### Scope note

The decision document bundled **transport** (`/env-sync`, config parity
across machines) into this release. It is split out to v0.46.0. Transport
moves **secrets between machines**; it deserves its own release and its
own verification rather than being rushed at the tail of a large one.

---

## v0.44.0 — 2026-09-19

### The direction spine — `/deploy` structurally cannot reach production

`deploy` and `release` are the same pipeline pointed in opposite
directions. Until now nothing enforced that, and the thing that was
supposed to — an exact-match `case "$ENV" in prod|production)` in
`10-preflight.sh` with **no default arm** — let `production-us`,
`prod-eu`, `live` and `PROD` through with no gate at all.

Direction is now a property of the **environment**, declared once, not a
property of how someone spelled it on the command line.

#### `class` — the new registry field

`.claude/environments.json` environments gain `"class": "dev" | "staging"
| "prod"`. It decides what may ship where:

| Class | `/deploy` | `/release` |
|---|---|---|
| `dev`, `staging` | yes | no |
| `prod` | **never** | yes |
| `unclassified` | yes, with a warning | no |

Resolution is **escalate-only**, in order:

1. A declared `class` wins — *except* that a name containing
   `prod`/`production`/`live` is treated as production even when it
   declares otherwise. `"class": "dev"` on an env called `prod-eu` is far
   more likely a mistake than an intention, and guessing wrong in that
   direction puts a deploy into production.
2. No class + prod-looking name → `prod`.
3. No class + ordinary name → `unclassified`.

A false positive blocks a deploy — loud and safe. A false negative is
what shipped before.

`unclassified` is deliberately **not** fatal for a deploy: every project
upgrading into this version starts with a registry that declares no
classes, and failing every deploy closed on upgrade is how a gate gets
deleted. It **is** fatal for a release — declaring `prod` is the only way
to make a release target legal.

Honest residual risk: a production environment whose name contains no
prod-ish token and declares no class resolves to `unclassified`, and
`/deploy` will ship to it. `environment.sh classes` makes that one command
to check rather than an audit.

#### New — `build/gates/class-guard.sh`

Enforces the pairing before any stage runs. **No bypass.**
`git-clean.sh` has `FORCE_DIRTY` and `approval.sh` has `FORCE_APPROVAL`;
this gate has nothing, because an escape hatch on the one thing a gate
exists to prevent is decoration. Verified: `FORCE_APPROVAL`, `FORCE_DIRTY`,
`SKIP_GATES`, `FORCE_CLASS` and `CLASS_GUARD_ALLOW` all fail to move it.

It works with no registry at all, falling back to the same escalate-only
name heuristic, so a project that never set up the environment skill still
cannot `/deploy` to something called `production-us`.

#### New — `environment.sh class` / `prod-env` / `classes`

```
environment.sh classes      # every env, its resolved class, and WHY
environment.sh class <env>  # one env; exit 0 classified, 3 unclassified, 2 unknown
environment.sh prod-env     # which environments are production
```

`classes` prints the derivation (`declared`, `name-escalated (no class
declared)`, `name-escalated over declared 'dev'`, `invalid class 'banana'`),
so a surprising answer explains itself.

#### New — the `/deploy` skill

69 skills and none of them was `deploy`; `pipeline-rules.md` had specified
one since the file was written. It resolves the target from the registry,
refuses a production target *before* running anything rather than letting
the gate produce the error, and passes `--intent=deploy` explicitly.

It will not reach around the guard — no calling `environments/<env>/deploy.sh`
directly, no editing a class, no renaming an environment. If the user says
"deploy to production", the skill says that means `/release` rather than
silently translating.

#### `build/deploy` — `--intent`, and `--skip-gates` stops lying

- `--intent=<deploy|release>` declares direction. Absent, it is derived
  from the class with a loud `DEPRECATED` warning and **becomes required
  in v0.45.0**. Deriving can only reproduce the admissible pairing, so it
  never invents a direction the guard would refuse.
- `ENV_CLASS` and `INTENT` are resolved **once** and exported. Stages route
  on the class and must never re-match the name — two independent name
  matches is exactly how a production environment got both no approval gate
  and the wrong test suite.
- `--skip-gates` was theatre: parsed, printed as `Gates: SKIPPED`, and read
  by nothing. It now really skips the optional gates (clean tree, tag
  match), and only on non-production classes. It never skips the class
  guard or the production approval, and the banner says so.

#### Stage fixes

- `10-preflight.sh` — production approval now fires on `ENV_CLASS == prod`
  instead of an exact name match. A production deploy never skips the
  optional gates whatever was passed: "the tree was dirty" is not something
  you wave through on the way to prod.
- `30-test.sh` — the production test suite (`prod-gate.md`) is selected by
  class. `production-us` previously got the ordinary `pre-deploy` suite.

#### `REQUIRES_APPROVAL` is vestigial, and now says so

`build/environments/example/env.sh` shipped
`export REQUIRES_APPROVAL=false  # set true for prod (10-preflight checks)`.
**Zero code has ever read it** — the comment was false the day it was
written. Approval is decided by class. The variable is kept so existing
`env.sh` files that set it do not look broken, with a comment that tells
the truth.

#### Verified

Full matrix across `local`/`staging`/`prod`/`production-us`/`live-eu`/`qa`/
`prod-eu`, with a registry and without one; end-to-end through
`./build/deploy` in a real git project. `deploy → prod` refused,
`deploy → production-us` refused (the old hole), `release → staging`
refused, `deploy → staging` passes, `deploy → qa` passes with the
unclassified warning. 34/34 scripts clean under `bin/check-bash32`.

#### Not done here

`/release` still discovers its own deploy command and does not route
through `./build/deploy`, so a production release currently bypasses the
class guard, the approval gate and the deploy log. Rerouting it is the
largest behavioural change in this theme and lands in v0.45.0 against a
spine that is by then proven. The deploy/release **ledger** — per-execution
records of what went where — is also v0.45.0.

`.claude/environments.json` is itself unaudited: nothing yet records a
change to a `class` field. That is closed by the task-enforcement work in
v0.47.0, and it is the single highest-value item in that release.

---

## v0.43.1 — 2026-09-19

### Foundation patch — fix the gates that reported success while doing nothing

Four things in this Element passed, printed a green result, and were not
checking anything. None of it was visible from CI, because CI had the same
blind spots.

#### `content/build/gates/approval.sh` — the production approval gate could not be passed

- It tested `[[ ! -t 0 ]]` and aborted, conflating "stdin is a pipe" with
  "nobody is there". A pipeline stage runs with stdin redirected while the
  operator is still at the terminal, so the gate failed closed on exactly
  the caller it exists to protect. It now probes and prompts on the
  controlling terminal (`/dev/tty`), and fails closed only when there is
  genuinely no terminal.
- `${REPLY,,}` is bash 4 syntax. `/bin/bash` on stock macOS is 3.2.57,
  where it is a `bad substitution` — so even with a terminal, typing `yes`
  exited 1. **The only route through this gate was `FORCE_APPROVAL=1`, its
  own bypass.** Lowercasing now goes through `tr`.
- New `APPROVAL_TIMEOUT` (default 120s, integer, `0` waits forever). A
  detached process can inherit a terminal nobody is watching; without a
  bound that hangs a deploy indefinitely. **Timing out aborts** — the gate
  never approves by default.
- Whitespace is stripped as well as lowercased, so a terminal's trailing
  `\r` and a fat-fingered `" yes"` both still approve.

#### `bin/lint` — enumerated zero files and exited 0 on every run since v0.42.0

It globbed `kit/`, `kit/skills/` and `bootstrap/`; v0.42.0 renamed those to
`content/`, `content/skills/` and `seed/` without updating the globs. The
gate `CLAUDE.md` mandates before tagging had silently stopped reading, and
CI's `continue-on-error: true` has been redundant ever since. Repointed.

First honest run: 198 findings across 120 files, 9 HIGH. Six of the nine
were linter false positives rather than content drift, three of them
exposing a gap in its own classification — the `runtime-*.md.template`
family and `pipeline-rules.md` are multi-platform *by subject*. Added to
the existing `CROSS_CUTTING_BASENAMES` floor, which surfaces them at MEDIUM
rather than silencing them. 9 HIGH -> 5.

#### `bin/init` — a re-run destroyed consumer state, and a broken manifest installed nothing silently

- `init-only-with-sha` had no exists-check despite the policy name, so
  re-running `bin/init` reset `.claude/rasa.lock.json#overrides[]` to `[]`
  — and the next sync then overwrote every file the consumer had
  deliberately protected. A re-run now **merges**: Element-owned fields are
  refreshed, `overrides[]` and `installed_at` and any consumer-added keys
  are preserved, and a `last_synced` stamp is added. An unparseable
  lockfile is left untouched with a warning rather than clobbered.
- The `element.files[]` / `seed.files[]` counts came from a `python3`
  one-liner whose failure produced a non-numeric value, which
  `[[ "$x" -eq 0 ]]` evaluates as zero — so a manifest read error reported
  "empty — nothing to copy" and exited 0 having installed nothing. Both
  counts now hard-fail on a non-numeric value.

This matters more than it looks: `/sync` is dead (it gates on
`.claude/foundation.json`, which has not existed since the v1.0.0 canon
lock), so **`bin/init` is the update path**. It had to become safe to
re-run before it could be one.

#### `bin/check-bash32` — new hard gate for the bash 3.2 floor

`bash -n` is not a portability check: it parses with whatever bash is
running, so on a bash-5 CI runner every bash-4-ism is clean. All 40 shipped
scripts passed `bash -n` while the production approval gate aborted at
runtime. Six patterns are now rejected — case-modifying expansions,
`mapfile`/`readarray`, associative arrays, `&>>`, `case` fall-through, and
`globstar`. Full-line comments are stripped before matching; a deliberate
exception carries a trailing `# bash32-ok`. Verified against the pre-fix
`approval.sh`: it catches it.

#### CI

`.github/workflows/kit-checks.yml` -> `.github/workflows/checks.yml`, four
jobs. **New `macos-latest` job actually executes the gates** on the bash
3.2.57 every macOS consumer has, rather than syntax-checking them on bash
5: the approval gate must honour `FORCE_APPROVAL` and must fail closed with
no terminal, and `bin/init` must survive a re-run with `overrides[]`
intact. Every step was run locally on bash 3.2.57 before shipping.

> **Note for repo settings:** the workflow's check name changed from
> `kit checks` to `checks`. If branch protection requires the old name, it
> needs updating.

#### Vocabulary + manifest hygiene

- `rasa.json`: `manifest contract` -> `Connection Contract`; three `kit/`
  path references -> `content/`; `MANIFEST.json` -> `rasa.json`. The
  agents note advertised a `code-reviewer` agent this Element does not ship
  — corrected to `auditor`, which is what it ships and what `/audit` calls.
- **Removed the dead `scaffold.directories` block** (30 entries). `bin/init`
  has never read it, 20 of the 30 directories do not exist after an install,
  and the list still named `tasks/done`, renamed to `tasks/completed` back
  at v0.36.0. Deleted rather than extended: 30 lines of configuration that
  lies are worse than an honest absence. Creating these directories for real
  is tracked as separate work.
- `CHANGELOG.md`: retitled from `claude-kit changelog`; the pin instruction
  named `.claude/foundation.json`, which does not exist — now
  `.claude/rasa.lock.json`; `## Unreleased` was stranded between 0.42.1 and
  v0.42.0 and moved above the newest release; documented that the `v` in
  `## v<semver> — DATE` is load-bearing, since `/sync` parses it.
- `README.md`: the license section claimed **MIT** while `LICENSE` is
  **Apache-2.0** — on a public repo. Also corrected the repo URL (no longer
  "planned") and a `~/rAI/rasaos-canon/` source-of-truth path that does not
  exist. The body remains the pre-canon `claude-kit` README; a full rewrite
  is its own work.

#### Checked and found NOT broken

`audit.sh validate` was reported as passing by accident. It does not: it
returns 0 on a complete report and 3 on both a placeholder-bearing and a
truncated one. The zero-placeholder path did rely on a `"00"` string
coincidence, so the expression was made explicit — but no behaviour
changed and no bug was fixed.

#### Not done here

`bin/lint` is **still advisory**, not a hard gate. The 5 remaining HIGH
findings are content judgement calls rather than bugs — two of them
(`pip install pyyaml` in `runtime/SKILL.md`) are this Element's own tooling
dependency, which the linter cannot distinguish from platform drift.
Promoting it to a hard gate requires triaging those, and that is a content
decision, not a patch.

---

## v0.43.0 — 2026-09-19

_Authored 2026-06-25; held uncommitted and cut on 2026-09-19 against
`v0.42.2`. The convergence scoping it records was done on the authoring
date._

### Declare the five canonical engineering modules as standards (`requires.elements[]`)

**Additive / non-breaking.** Populates `requires.elements[]` (previously
`{}`) with the five `module`-kind Elements distilled out of this toolkit:

```json
"requires": {
  "elements": [
    { "name": "rasa.module.tasks",     "version": ">=0.1.0" },
    { "name": "rasa.module.releases",  "version": ">=0.1.0" },
    { "name": "rasa.module.pipelines", "version": ">=0.1.0" },
    { "name": "rasa.module.tests",     "version": ">=0.1.0" },
    { "name": "rasa.module.jobs",      "version": ">=0.1.0" }
  ]
}
```

This is the **standards declaration**: `rasa.domain.code` now names these
modules as its standard composition. It is intentionally additive — the
inline content is **retained and unchanged** — so existing consumers that
`/sync` or `bin/init` see no behavior change.

### Why the inline content is NOT yet removed (deprecated-pending-resolver)

The eventual end-state is single-source: the modules own
task/release/pipeline/test, and this toolkit drops its inline copies. That
strip is **deferred, with evidence**:

- **No resolver exists yet.** `bin/init` installs only this Element's own
  `element.files[]`; nothing pulls `requires.elements[]` in (the kernel
  dependency-resolver is Phase 6/7; kernel is Phase 0). Deleting the inline
  content today would leave consumers with *nothing* in its place.
- **The inline content is connective tissue.** A convergence-mapping
  workflow (2026-06-25, 5 mappers + 3 adversarial reference-verifiers)
  found **80 dangling references across 57 kept files** if the inline
  task/release/pipeline/test content were deleted now — `task-rules.md`
  alone is referenced by 35+ skills.
- **Three design issues block a clean strip**, flagged for the future
  removal pass:
  1. **`/build` semantic collision** — this toolkit's `/build` (compile /
     type-check, don't run) vs `rasa.module.pipelines`' `/build` (run the
     CI/CD pipeline for an env). Same install path, different concept.
     Must be resolved (e.g. rename the compile skill to `/compile`) before
     either can own `.claude/skills/build/`.
  2. **Prod-approval gate** — `build/gates/approval.sh` is not re-supplied
     by `module.pipelines`; the strip would regress prod-deploy approval.
  3. **`tasks/PHASES.md` + `tasks/AUDIT.md`** — `module.tasks` does not
     seed these targets; they must be reconciled (folded into ROADMAP /
     added to the module) before `task-rules.md` is removed.

The deprecated inline set + the gating conditions are recorded in
`rasa.json#rasa.convergence`. The removal lands in a future
**breaking** release once the resolver exists and the three issues are
resolved.

---

## 0.42.2 — 2026-07-09

### Element identity layer (canon SA-025)

- Added `rasa.identity` ("the RasaOS domain for software engineering"); `bin/init` generates `.claude/rasa-identity.md` from it every install + stamps project-owned `.claude/rasa-deployment.md`; ships `/whoami`; CLAUDE.md "Who you are" header.

## 0.42.1 — 2026-07-09

### Added `/kit`-aware `bin/init` (canon SA-024)

- `bin/init` now clones the Element source into `<project>/kit/<element>/` for `/sync` + `/promote`. (This Element keeps its own richer `/sync` + `/contribute`; a `/kit` adaptation of those is a follow-up.)


## v0.42.0 — 2026-05-24

### Conform to `rasa.domain.core` v1.0.0 unified shape

`rasa.domain.core v1.0.0` (canon v1.3.0 Phase 2) locked down the
unified shape every domain Element follows. This bump brings
`rasa.domain.code` into conformance with the universal canon-required
files (§4) it was missing.

### Added — canon §4 required files

- **`CLAUDE.md`** at repo root (the missing required file that
  surfaced as drift during the domain-core Phase 2 analysis). Per-repo
  working contract for sessions opened in this Element's own folder
  (distinct from `seed/CLAUDE.md.template` which seeds install
  targets). Explains: the two-level distinction (kit vs install
  target), source-of-truth chain, toolkit shape pattern declaration,
  rasa.json discipline, verify gates (check-manifest + lint), the
  v1.3 vocabulary lock + install-vs-pull terms, don'ts, version-bump
  rules, what success looks like.
- **`VERSION`** file (0.42.0). Workspace convention per
  ELEMENT_CONTRACT §4. Mirrors `rasa.json#version`.
- **`LICENSE`** — Apache-2.0 full text. Matches claude-kit historical
  lineage (the pre-RasaOS upstream this Element was renamed from) +
  `rasa.domain.legal` + `rasa.domain.core v1.0.0` decision.

### Changed

- **`rasa.json#contract_version`**: 1.2.0 → 1.3.0. Tracks canon
  v1.3.0 SA-018 (tenant as 8th Element kind). Backwards-compatible —
  domain Elements at contract_version 1.2.0 + 1.1.0 + 1.0.0 remain
  valid; this Element bumps to declare current conformance.
- **`rasa.json#version`**: 0.41.1 → 0.42.0 (minor — three new
  canon-required files).
- **`VERSION`**: was missing; now 0.42.0.

### Not changed (deliberate)

Per role-split + scope, this conformance bump touches ONLY the
missing required-files + version bump. The actual toolkit content
under `content/`, `seed/`, and `bin/` is untouched. That's the
domain-code team's seat (and represents over a month of careful
authoring).

The existing `bin/check-manifest` is bash+python; canonical form
per `rasa.domain.core v1.0.0` is pure-python (cross-platform). Not
switched here — current implementation works; switching is a
non-required upgrade for a future session if/when Windows support
becomes relevant for engineering-toolkit users.

### Smoke-tested

- `bin/check-manifest` → OK (167 tracked files under content/+seed/,
  all registered; CLAUDE.md/VERSION/LICENSE are root-level, not
  tracked by check-manifest's content+seed scope).
- `python3 -c "import json; json.load(open('rasa.json'))"` → valid.

### Drift caught + fixed

Domain-core v1.0.0's Phase 2 analysis flagged that `rasa.domain.code`
was missing CLAUDE.md at root (canon ELEMENT_CONTRACT §4 violation).
Logged in canon `AUDIT.md` 2026-05-24 entry as "for the domain-code
team to fix next time the repo's touched." Workspace orchestrator
was directed by user this session to do the conformance pass
across all three domains — drift resolved here.

### Backwards compatibility

Existing consumers pinning to `rasa.domain.code v0.41.1` via
`.claude/rasa.lock.json` are unaffected. v0.42.0 adds CLAUDE.md +
VERSION + LICENSE at repo root; none of these install into consumer
projects (root-level files aren't in `element.files[]`). `/sync`
will not push them; this is a kit-repo-only change.

---

## v0.41.1 — 2026-05-23

### Declare conformance to Element Contract v1.2.0

Added `contract_version: "1.2.0"` to `rasa.json` (placed after
`$schema`, before `name`), per Element Contract §5a (two-version
pattern: `version` = project semver, `contract_version` = which
Element-format spec this Element conforms to).

No structural change. `rasa.domain.code` already satisfied every
v1.2.0 rasa.json requirement — this commit just declares the
conformance explicitly so downstream loaders + auditors don't have
to infer it.

Source of contract: `https://raw.githubusercontent.com/RasaOS/element-contract/v1.2.0/ELEMENT_CONTRACT.md`
(canon `~/rAI/rasa-os/canon/v1.2.0/elements/ELEMENT_CONTRACT.md`).

Note: CHANGELOG entries for v0.39.0 / v0.40.0 / v0.41.0 are
missing — the rasa.json `version` was bumped without per-version
notes. Reconstructing those is out of scope for this commit
(separate housekeeping). This entry covers only the v0.41.0 → v0.41.1
contract-conformance bump.

---

## v0.38.0 — 2026-05-20

### Live release tracking — `RELEASES.md` reworked + `/release-add`

`tasks/RELEASES.md` becomes a **live release tracker** that
appends tasks as they merge to `main`, then stamps + opens a
new accumulator entry when `/release` ships. No more
hand-maintained release plans.

#### New format (timeline shape, matching the §23 Activity style)

```markdown
🚧 v0.38.0  ◆  next release — accumulating since v0.37.0

- TASK-042 — fix login bug on iOS
- TASK-043 — add filter UI to the inbox
- HOTFIX-007 — patch RBAC bypass on /admin

---

✅ v0.37.0  ◆  /sync-all — autonomous variant of /sync
              shipped 2026-05-20 · tag v0.37.0 · sha f77a843

- TASK-040 — /sync-all skill
- TASK-041 — /sync When-NOT cross-reference

---

✅ v0.36.0  ◆  status overhaul — blocked added, done → completed (BREAKING)
              shipped 2026-05-20 · tag v0.36.0 · sha 8274f0f

(task list)
```

Conventions: status glyph + version + `◆` + theme summary on
the first line; date / tag / sha on the detail line (shipped
only); one bullet per task or hotfix beneath. The `📋 Planned`
state from earlier kit versions is gone — the live-accumulator
model replaces it.

#### Auto-append on merge

Three paths land tasks in the "🚧 Next" entry:

1. **`/peer-review` merges a PR** → calls `/release-add` for
   every TASK-NNN / HOTFIX-NNN in the merged commits. New Step 6
   in `/peer-review`'s flow.
2. **`/release` merges an integration branch** → pre-flight
   silently fixes up any task missed by a manual merge; Step 1
   now reads the "🚧 Next" entry as the release manifest.
3. **Manual `gh pr merge`** → user invokes `/release-add
   TASK-NNN` or `/release-add --since-last-tag` to catch up.

#### `/release-add` — new skill

Idempotent single-purpose: append a TASK-NNN / HOTFIX-NNN to
the "🚧 Next" entry. Re-running is a no-op. The
`--since-last-tag` mode bulk-catches-up by scanning commits
since the last tag.

Resolves task titles automatically by reading the spec file's
H1 (looks in `tasks/completed/`, then `active/`, then
`backlog/`). Falls back to the merge-commit subject if no spec
is findable.

#### `/release` Step 7 reworked

Three sub-steps now:

1. **Stamp the "🚧 Next" entry**: change `🚧` → `✅`, fill in
   the theme summary, add the `shipped … tag … sha …` detail
   line.
2. **Cross-check task list** against commits since the last
   tag; silently add any missed by manual merges (pre-flight
   already caught the inverse — stale claims).
3. **Create a new "🚧 Next" entry** above the stamped entry,
   with the next expected version and an empty task list.

The AUDIT entry (🚀) still happens — `RELEASES.md` is the
release-shaped record, `AUDIT.md` is the chronological log.

### Files touched

- `kit/release-rules.md` — "Release planning" section
  rewritten as "Release tracking", with the new format, the
  three-lane auto-append paths, and the lifecycle (one "🚧
  Next" + N "✅ Shipped").
- `kit/skills/release-add/SKILL.md` — new.
- `kit/skills/release/SKILL.md` — Step 1 reads the "🚧 Next"
  entry as the manifest; Step 7 stamps + creates new "🚧 Next".
- `kit/skills/peer-review/SKILL.md` — new Step 6 calls
  `/release-add` after merging.

### Why minor

One new skill, one structural change to a kit-managed file
(`RELEASES.md` format) that downstream projects can adopt
incrementally (the existing 📋 Planned / 🚧 In progress /
✅ Shipped entries still parse; only new releases use the new
shape). Additive, no required migration.

---

## v0.37.0 — 2026-05-20

### `/sync-all` — autonomous variant of `/sync`

`/sync`, run with nobody at the keyboard. Same operation,
same drift classifications, same backup discipline — but
applies every safe case automatically and stops only at the
destructive ambiguities.

#### What auto-applies

- **Kit changed, local unchanged** → pull.
- **New file in kit** → install.
- **File removed from kit, local unchanged** → remove (with
  the same `.claude/_archive/` backup discipline `/sync` uses).
- **Local override (kit unchanged, local changed)** → leave
  alone, record awareness.

#### What stops at a hard gate

- **Conflict** — kit and local both changed. Picking either
  side is potential data loss.
- **File removed from kit, local changed.** Removing would
  discard the local edits.
- **Overlap with project file** (Capability B). The four
  resolve options require human judgment.
- **Override on the override list, kit changed.** Per
  `/sync`'s contract, this needs explicit user confirmation.

When any hard gate is hit, the safe cases still apply, but the
`foundation.json` pin is **held** (not bumped) — the project
isn't fully synced until the gates are resolved. The user runs
`/sync` interactively to finish.

#### Naming

`/sync-all` doesn't follow the `/auto-X` convention used by the
rest of the autonomous variants (`/auto-task`, `/auto-bug`,
`/auto-hotfix`, `/auto-phase`, `/auto-develop`, `/auto-test`).
It was named `/sync-all` because "sync everything" communicates
the intent more clearly than `/auto-sync` (which sounds like
"sync on a schedule"). The autonomous-variant contract (per
`autonomy-rules.md`) still applies — decide don't ask, flag
every assumption, run to completion, stop at hard gates, end
with the autonomy report.

#### Files

- `kit/skills/sync-all/SKILL.md` — new.
- `kit/skills/sync/SKILL.md` — "When NOT to use this skill"
  section gains a cross-reference to `/sync-all` so users
  discover the variant.

### Why minor

One new skill, no contract changes, no breaking changes.
Textbook minor.

---

## v0.36.0 — 2026-05-20

### Status field overhaul — `blocked` added, `done` → `completed` (BREAKING)

**⚠️ BREAKING for existing projects.** Two changes to the task
lifecycle status field:

1. **`done` is renamed to `completed`.** The directory
   `tasks/done/` becomes `tasks/completed/`. The status enum
   value `done` becomes `completed`. Same meaning ("PR merged,
   work shipped") — cleaner word.
2. **`blocked` is added.** A new lifecycle state for tasks
   parked due to external dependencies (missing credentials,
   waiting on another team, third-party outage, undecided
   product call). Tasks live in `tasks/blocked/` and carry a
   `## Blocker` section naming what's blocking and what would
   unblock. Returns to `active/` when unblocked.

#### Migration for existing projects

```sh
# In your project root:
git mv tasks/done tasks/completed
mkdir -p tasks/blocked

# Optionally update existing task files' frontmatter:
# - status: done  →  status: completed
# (Tasks without explicit status: done in frontmatter need no edit.)
```

After `/sync`, the kit's references to `tasks/done/` are gone.
Projects that don't run the migration will see their existing
`tasks/done/` keep working as-is, but new tasks filed under the
new contract will go to `tasks/completed/`. Mixing the two is
visible drift — run the migration.

#### State machine, after

```
tasks/intake.md  →  tasks/triage/  →  tasks/backlog/  →  tasks/active/  ⇄  tasks/blocked/  →  tasks/completed/
```

#### The blocked discipline

`blocked` is for *external* dependencies — credentials, decisions,
upstream tasks, third-party outages. The Blocker section is
**mandatory** for any task in `blocked/`; without it the task is
abandoned, not blocked. Reasons that are **not** blocked:

- "I don't know how to do this" — recon problem; read more code.
- "This is hard" — that's just work.
- "I forgot about it" — move back to `backlog/`.

Internal-to-the-task problems get fixed inside the task.

### Files touched

- `kit/task-rules.md` — state machine diagram updated; new
  "Status field" subsection; new "The blocked state" subsection
  with the rules above; the Categories example frontmatter shows
  the full enum.
- `kit/task-template.md`, `kit/task-template-stub.md`,
  `kit/task-template-bug.md`, `kit/task-template-hotfix.md` —
  status enum updated in frontmatter.
- `kit/vocabulary.md` — Active/Blocked/Completed definitions;
  Blocked is new; Completed's note acknowledges the rename.
- `kit/stamps.md` — status enum updated.
- `kit/skills/task/SKILL.md`, `kit/skills/mission/SKILL.md`,
  `kit/skills/self-heal/SKILL.md`,
  `kit/skills/self-improve/SKILL.md`,
  `kit/skills/auto-test/SKILL.md`, `kit/skills/roadmap/SKILL.md`,
  `kit/skills/backlog/SKILL.md`, `kit/skills/prototype/SKILL.md`,
  `kit/skills/mode/SKILL.md`, `kit/skills/onboard/SKILL.md`,
  `kit/skills/retro/SKILL.md`, `kit/skills/lessons/SKILL.md`,
  `kit/skills/spec-phase/SKILL.md`,
  `kit/skills/handoff/SKILL.md`,
  `kit/skills/update-docs/SKILL.md`, `kit/skills/sync/SKILL.md`,
  `kit/release-rules.md`, `kit/modes/task.md`,
  `kit/modes/README.md`, `kit/skills/task-guard/task-guard.sh` —
  references to `tasks/done/` updated to `tasks/completed/`.

### Why minor vs. major

This change is **breaking by the kit's own changelog rules**
(major = "breaking changes to file layout, sync policy, or
skill contracts that require projects to re-init or migrate" —
the directory rename qualifies). Shipping as v0.36.0 rather
than v1.0.0 follows the relaxed pre-1.0 convention common in
the kit's history; a v1.0.0 major bump is the formally-correct
version for this change and is a reasonable alternative if the
user wants to mark the kit's maturity.

The migration is one `git mv` and an optional `mkdir`. The
deprecation cost is contained.

---

## v0.35.0 — 2026-05-20

### Task categories + intake layer

Two related additions to the task system.

#### Task categories — `stub`, `spec`, `bug`, `hotfix`

Every task in `backlog/`, `active/`, or `done/` now declares a
**category** in its frontmatter — the kind of work it represents
and how the kit treats it.

- **`stub`** — track lightly, no full spec expected. The
  category signals: this exists to be visible and counted, not
  to be implemented from a contract.
- **`spec`** — full task with user story, the canonical
  implementation contract (this is the original
  `task-template.md`).
- **`bug`** — full task for fixing broken behavior. Adds
  bug-specific fields: steps to reproduce, expected vs. actual,
  root-cause notes, acceptance criteria for the fix. Belongs to
  the phase whose functionality is broken (not a "bugs" phase).
- **`hotfix`** — urgent prod fix. Uses `HOTFIX-NNN` id space
  (separate from `TASK-NNN`, matching the existing branch
  convention from `git-flow-rules.md` Rule 1). Bypasses
  `ROADMAP.md`, files directly to `tasks/active/`. Comes with
  hotfix-specific fields (urgency justification, smallest fix,
  rollback plan).

Backwards compatibility: tasks without a `category:` frontmatter
field default to `spec`. No re-filing required.

#### Intake layer — `tasks/intake.md`

A new pre-triage capture surface — a single markdown file at
`tasks/intake.md` for raw notes that may or may not become
tasks. The lowest-friction layer in the lifecycle:

```
intake.md  →  tasks/triage/  →  tasks/backlog/  →  active/  →  done/
  (raw)       (TASK-NNN,        (phase +
               no phase/cat)     category)
```

Why a separate file from triage: triage commits real cost (an
ID, a file). For a half-formed thought, that's too much
ceremony. Intake is a one-line append. No ID, no file, no
commitment beyond "I wrote it down."

#### New files

- `kit/task-template-stub.md` — minimal template for Stub
  category.
- `kit/task-template-bug.md` — full Bug-category template with
  reproduction, expected/actual, root cause, rollback notes.
- `kit/task-template-hotfix.md` — full Hotfix-category template
  with urgency justification, smallest-fix discipline, rollback
  plan, post-fix follow-ups.
- `kit/intake-template.md` — recommended starting content for
  a project's `tasks/intake.md`.
- `kit/skills/auto-bug/SKILL.md` — autonomous Bug-category
  filing. Files a `TASK-NNN` bug spec, attempts reproduction,
  captures observable behavior.
- `kit/skills/auto-hotfix/SKILL.md` — autonomous Hotfix-category
  filing. Files a `HOTFIX-NNN` spec directly to `active/`,
  enforces smallest-fix discipline, requires rollback plan.
  Stops at a hard gate if urgency framing is absent (route to
  `/auto-bug`).

#### Updated files

- `kit/task-rules.md` — state machine diagram extended with
  intake; new "Categories" and "The intake layer" sections.
  Existing "Stub vs. full spec" priority rule clarified to
  interact correctly with the new category axis. Process /
  kit-files reference list updated.
- `kit/task-template.md` — gains category frontmatter
  (`category: spec`) for consistency with the new templates.
  Existing references to `task-template.md` still mean "the
  Spec template, the default" — no breaking change.
- `kit/skills/task/SKILL.md` — Operation 1 (File a new task)
  gains a category-selection step. New Operation 8 (file a
  hotfix), Operation 9 (file a note to intake), Operation 10
  (promote intake to triage), Operation 11 (drop intake
  entry). Operation 7 (graduate from triage) gains a category
  assignment step.
- `kit/skills/auto-task/SKILL.md` — clarifies it files only
  Spec-category tasks. Routes Bug to `/auto-bug` and Hotfix to
  `/auto-hotfix`.

### Why minor (additive + backwards-compatible)

Three new skills, three new templates, one new file convention
(intake.md), and additive frontmatter (`category:`) with a
sensible default for existing tasks. No existing task has to be
re-filed. No skill that previously worked stops working. The
contract for existing `/auto-task` users is unchanged — it
still does what it did, just now explicitly named as the
Spec-category variant.

---

## v0.34.0 — 2026-05-20

### Two preset `/mission` variants — `/self-heal` and `/self-improve`

Both are thin specializations of `/mission`: same methodology,
fixed goal recipe, optional scope arg, two-pass clean re-walk
already inherited from `/mission`'s v0.32.0 Step 6.

#### `/self-heal [scope]`

Audit a screen, a functionality area, or the entire system (the
default) for **real, verifiable problems** — failing tests, build
failures, linter errors (not warnings), runtime errors, security
vulnerabilities flagged by the project's tooling, accessibility
violations, broken contracts, dead references. For each issue,
file a fix-task and execute it through the per-task lifecycle.
Iterate until two consecutive verification re-walks find zero
remaining in-scope issues.

Behavior-restoring by contract — fixes restore intended behavior,
not redesign it. A bug that requires a redesign is flagged in
the report, not executed silently. Ends at a draft PR; merge to
main remains the user's call.

#### `/self-improve [scope]`

Same shape as `/self-heal`, different objective: find **obvious
professional improvements** — linter warnings (not errors), dead
code, magic numbers, outdated patterns the codebase has already
moved past elsewhere, naming inconsistencies, missing public-API
docs, long functions over configured limits, test-coverage gaps
in modified files, import-order violations. Apply every one
found.

Behavior-preserving by contract — the test suite's green/red
profile must be unchanged before vs. after. A redesign or
architectural change is out of scope (route to `/brainstorm` or
`/plan`). Subjective taste is out of scope by definition. Ends
at a draft PR.

#### The separation

Both are intentionally distinct so the user picks the right tool:

- **`/self-heal`** — repair. Something is broken; the
  green/red answer is objective. Bias toward "the system isn't
  doing what it should."
- **`/self-improve`** — polish. Nothing is broken; the wins are
  obvious-by-config or obvious-by-convention. Bias toward "the
  system is doing what it should, but the codebase's own rules
  flag improvements."

A test that fails is a heal target. A test that passes but
covers half the file is an improve target. A function whose
behavior is wrong is heal; a function that's 200 lines when
`craft-rules.md` caps at 80 is improve.

#### Files touched

- `kit/skills/self-heal/SKILL.md` — new.
- `kit/skills/self-improve/SKILL.md` — new.
- `kit/skills/mission/SKILL.md` — new "Preset mission templates"
  section cross-references both, so users discover them.

### Why minor (additive — two new skills)

Both skills are pure compositions over `/mission`'s existing
contract — no new policies, no contract changes, no extensions
to autonomy-rules.md or git-flow-rules.md. They inherit
`/mission`'s draft-PR-end pattern; merge to main remains the
user's call.

---

## v0.33.0 — 2026-05-20

### Two new skills + `/auto-test` extension + `/release` contract inversion

#### `/release` — invocation is consent (contract inversion)

The most consequential change. The pre-v0.33.0 `/release` skill
asked for confirmation at six+ soft gates between invocation and
deploy: platform delegation, pre-flight warnings, deploy command
ambiguity, version, "deploy now?", and cleanup-on-failure. This
caused alarm fatigue and missed deploys ("I thought I already
confirmed", "I assumed it would auto-continue").

v0.33.0 inverts the contract: **typing `/release` IS the consent
to ship.** No soft confirmation prompts. The skill stops only on
*real* blockers — failed auth, failed tests, failed build, dirty
tree, missing deploy command, missing release-plan match, branch
protection refusal, or deploy command itself failing.

The flow order also changes: **pre-flight → merge integration →
tag (local) → deploy → push tag → record**. The tag is created
locally on the merge commit *before* deploy so the commit's
identity is locked, then pushed *after* deploy succeeds so a
failed deploy doesn't publish a stale release tag.

Version selection: pass an arg (`/release patch`, `/release
minor`, `/release major`, `/release v1.2.3`) or let the heuristic
pick. Either way: no asking.

The trade-off is named in the SKILL.md and the rule files: you
gain no-missed-deploys and faster ship cycles; you give up the
chance to abort mid-flow without invoking rollback. A typo of
`/release` ships — the cost is mitigated by `/release` not being
a common typo target.

#### `/peer-review` — new skill (reviews a PR and acts)

Takes a PR (number, URL, or "the open PR on this branch"),
runs the focused review checklist (scope sanity, gated files,
tests, quality bars, git hygiene, spec match), and **takes the
action the verdict implies**:

- **Accept** → `gh pr review --approve` + `gh pr merge --squash
  --delete-branch`.
- **Reject** → `gh pr review --request-changes` with a numbered
  body naming each blocking issue, its file:line, and the rule
  it violates.

`/peer-review` is the second user-invoked merge-bearing skill
(alongside `/release`). The merge authorization is static — the
user's invocation of `/peer-review` IS the authorization to
merge an accepted PR. Branch protection still wins: if the
remote refuses the merge, the approval stays and the PR remains
open.

#### `/user-story` — new skill (chat-only output)

Take a short description ("users should be able to filter the
inbox"), return a fully-fleshed-out user story in the format
from `task-template.md` — As-a/I-want/So-that, scope,
acceptance criteria, assumptions. **No file is written.
Nothing lands in the backlog. No `TASK-NNN` is assigned.**

It's a thinking tool, upstream of `/task` and `/auto-task` — use
it to converge on phrasing before deciding to file an actual
task.

#### `/auto-test` — test type selection + bootstrap

`/auto-test` previously assumed test infrastructure existed and
that the task spec named the scenarios. v0.33.0 adds:

- **Test type selection.** Decide unit vs. component vs.
  E2E/UI vs. integration vs. "no new test" from what the diff
  touches and the project's existing conventions. A table in the
  SKILL.md names the defaults.
- **Bootstrap when missing.** If the project has no test
  infrastructure for the type needed, install the smallest
  viable framework, add a minimal config, write the first real
  test for the actual change. If the bootstrap needs a user-only
  call (a paid service account, a device ID, a credential that
  can't be inferred from the repo), stop at a hard gate and
  report exactly what's blocked.
- **Loop pattern documentation.** Multi-pass test work runs
  under `/goal` or under `/mission` (which composes
  `/auto-test`). `/auto-test` itself does not invoke `/goal` or
  `/mission` — slash commands are the user-input layer.

### Contract files touched

- `kit/git-flow-rules.md` — Rule 2 restructured into
  per-invocation confirmation + **named static-authorization
  carve-outs**. The list is closed: `/release`, `/peer-review`,
  `/auto-task`+`/auto-phase` (spec-file fast-path). Adding a new
  merge-bearing user-invoked skill requires adding it here. Rule
  3's "tag and bag" order updated to reflect /release's new
  pre-flight → merge → tag → deploy → push tag sequence. Rule 4
  language updated to match. Rule 5 rewritten — invocation IS
  consent, hard-stop on real blockers.
- `kit/autonomy-rules.md` — hard-gates entry cross-references the
  two additional Rule 2 carve-outs for user-invoked merge-bearing
  skills (/release and /peer-review).
- `kit/release-rules.md` — hotfix-path bullet updated to reflect
  invocation-as-consent.
- `kit/environment-rules.md` — version-string description
  updated: `/release` selects the version (from arg or
  heuristic), not "confirms".

### New + extended skills

- `kit/skills/user-story/SKILL.md` — new, chat-only output.
- `kit/skills/peer-review/SKILL.md` — new, review-and-act.
- `kit/skills/auto-test/SKILL.md` — extended with test type
  selection + bootstrap + loop-pattern docs.
- `kit/skills/release/SKILL.md` — rewritten for the inverted
  contract; preserves the output structure, glyph semantics,
  edge cases, and "when not to use" sections from the prior
  version.

### Why minor (additive policy + new skills)

Per the changelog rules at the top of this file: minor =
"additive changes (new files, new skills, new policies) that
existing projects can pull via `/sync` without breakage". Two
new skills and a contract carve-out extension are textbook
additive. The `/release` overhaul is more debatable — it is a
behavioral inversion of an existing skill — but no project that
*used* the pre-v0.33.0 confirm-heavy `/release` will see it
break; they'll just see the confirmations stop appearing.
Projects that pinned to v0.32.0 keep the old behavior.

---

## v0.32.0 — 2026-05-20

### Autonomy contract — three documented exceptions

The kit's autonomy contract previously had one documented
exception (`/mission` commits and opens a draft PR). v0.32.0
restructures that section into three numbered exceptions, each
opt-in by intent and bounded by precise conditions:

1. **`/mission` commits and opens a draft PR** (unchanged).
2. **`/auto-task` and `/auto-phase` may auto-merge spec-only
   PRs to `main`** (new). Task and phase spec files are
   documentation, not code. When the working tree contains only
   files matching the spec-file allowlist (`tasks/**/*.md`,
   `tasks/PHASES.md`, `tasks/ROADMAP.md`), the skill pushes to a
   short-lived `spec/<id>` branch, opens a `spec-only` PR, and
   merges via `gh pr merge --squash --delete-branch`. Any non-spec
   file in the working tree falls back to the pre-v0.32.0
   "leave uncommitted" behavior.
3. **`/mission` may run an opt-in preview deploy** (new). When
   the goal explicitly asks ("deploy a preview", "have it running
   for me to test"), `/mission` MAY run `./build/deploy
   --env=<non-prod-env>` after opening the PR. Never `prod`.
   Never via `/release`. Best-effort: deploy failure is reported,
   not retried, and never rolls back the PR.

### `/mission` — two-pass verification re-walk

Step 6 of `/mission` previously required one clean re-walk of the
goal before delivering. v0.32.0 requires **two consecutive clean
re-walks**. If any re-walk surfaces a new gap, the counter resets
to zero. The honest enforcement of "done" per the global CLAUDE.md
ethos — a single green re-walk could be the result of asking the
same flawed question twice.

### Contract files touched

- `kit/autonomy-rules.md` — exceptions section restructured into
  three numbered carve-outs; the "Hard gates" entry on
  merging/deploying updated to reference them.
- `kit/git-flow-rules.md` — Rule 2 (no auto-merge to `main`) and
  Rule 5 (deploys route through `/release`) each gain a
  narrowly-scoped carve-out paragraph.
- `kit/skills/mission/SKILL.md` — Step 6 (two-pass), new Step 8
  (opt-in preview deploy), Step 9 (autonomy report), updated
  description and contract bullets.
- `kit/skills/auto-task/SKILL.md` — new Step 5 (spec-file
  fast-path), updated "Never auto-commit" bullet and "What done
  looks like".
- `kit/skills/auto-phase/SKILL.md` — same fast-path pattern,
  whole-phase single-PR variant, plus a phase-collision note.

### Why minor (additive policy + behavioral step changes)

Per the changelog rules at the top of this file: minor =
"additive changes (new files, new skills, new policies) that
existing projects can pull via `/sync` without breakage". Three
new contract carve-outs and a new step in `/mission` are
textbook additive policy. Existing projects that pull v0.32.0
see: the same skills, with two new opt-in behaviors that engage
only when their preconditions hold.

---

## v0.31.0 — 2026-05-19

### `/mission` — autonomous goal execution

A new skill: `/mission`, the orchestrator above the `auto-*`
family. Where each `auto-*` skill runs one operation hands-off,
`/mission` runs a whole **goal** — it clarifies the goal into a
verified instruction recipe, decomposes that into `TASK-NNN`
specs, runs each through `auto-task → auto-develop → auto-test`,
re-walks the goal to verify it actually holds, and opens a draft
PR for the user to validate.

`/mission` composes the family rather than reinventing it: the
per-task work follows the existing `/instruct` and `auto-*`
SKILL.md processes. What it adds is what the family had no home
for — **goal clarification**, **decomposition**, a **verification
re-walk**, **delivery**, and a **completion condition**.

**Clarifies vague goals.** `/mission` folds in the `/instruct`
methodology as its front end: before decomposing, it expands the
goal — however rough — into a verified instruction recipe (atomic
steps, dependency-wired, mock run-through for gaps, every
judgment flagged). A fuzzy goal is clarified in place rather than
punted back to the user.

**The one auto-commit exception.** Every `auto-*` skill leaves its
work uncommitted. `/mission` does not: a pull request is its
deliverable, so it commits each completed task to its `feat/`
branch (durable checkpoints for a run looped under `/goal`) and
opens a draft PR as its terminal step — once the re-walk confirms
the goal is met. The hard gates are untouched: it never merges to
`main`, never deploys. `autonomy-rules.md` documents the exception.

**Built for the `/goal` loop.** A whole goal spans many turns;
`/mission` is the autonomous skill purpose-built to be run under
Claude Code's `/goal` loop. Its on-disk `TASK` specs and per-task
commits are what let a looped run resume after a context
compaction.

`autonomy-rules.md` updated to cover `/mission` alongside the
`auto-*` family. Propagates via `/sync`.

---

## v0.30.0 — 2026-05-19

### `/push` — commit and push, no questions

New skill `push` (`kit/skills/push/`) — the "save my work" button.

`/save` snapshots thread context; `/push` is a step down from it —
it just gets the code into git so nothing is lost. One command, no
prompts:

- **On a side branch** — commits all changes and pushes there.
- **On the trunk** — creates a new branch first, commits there, and
  pushes it PR-ready. It never commits or pushes the trunk directly
  (git-flow Rules 1 & 4), and it does **not** open the PR — it
  surfaces the link and leaves that to the user.
- **Secret-shaped and oversized files are skipped**, not pushed,
  and reported — safe by default, no question asked.
- The commit message (and, on the trunk, the branch name) are
  synthesized by the AI from the diff — never asked.

Script-driven (`push.sh` owns the git plumbing; the AI synthesizes
the message + branch name). `/push` is the deliberate exception to
the kit's "never auto-commit" rule — committing is its whole job.
Distinct from `/git-guard`'s background autosave: `/push` is the
manual button. Propagates via `/sync`.

### `/task-guard` — enforce the change-audit rule

New skill `task-guard` (`kit/skills/task-guard/`) and a new
`task-rules.md` section, "Every change is task-linked".

The policy: **every code change and every running-configuration
change is linked to a task** — planned work and quick hotfixes
alike. The task is the audit trail; a change with no task is a hole
in the long-term record.

`/task-guard on` makes it automatic — a git pre-commit hook that,
on every commit touching code or runtime config:

- checks for an active task; if there is none, **auto-creates a
  minimal stub** (`tasks/active/TASK-NNN-auto-<slug>.md`, flagged
  not-spec'd, with a "why" note) and rides it into the commit;
- appends a row to an append-only **change ledger**
  (`tasks/CHANGES.md`) — task, author, date, files — which rides
  into the same commit, so `git blame` recovers the exact commit
  for any row.

It **never blocks a commit** — enforcement is by auto-creating, not
rejecting, so a thirty-second hotfix still lands with a task and a
ledger row and zero friction. Docs, `tasks/`, and `.claude/` meta
changes are not auditable and pass through untouched.

Scope of "auditable": source code + runtime/user-facing config.
Honest limits (documented in the skill): the git hook is
per-machine-install and `--no-verify` bypasses it — `task-guard`
closes the honest-forgot-a-task gap, not a deliberate bypass.

Built on the kit's git-hook pattern (`/git-guard`); script-driven.
Subcommands `on` / `off` / `status`. Propagates via `/sync`.

---

## v0.29.0 — 2026-05-19

### `auto-*` skills — autonomous execution

A new skill family — `/auto-task`, `/auto-phase`, `/auto-develop`,
`/auto-test` — and a shared contract, `autonomy-rules.md`.

Each `auto-*` skill is a hands-off variant: it makes every decision
itself and runs to completion without returning to the user for
clarification. Where the base skill would ask, the autonomous
variant decides — grounded in the repo and docs — and flags the
decision as an assumption (the `/instruct` discipline). The user
reviews assumptions once, after, instead of being asked N times.

- **`/auto-task`** — autonomous `/task`: file and fully spec a task.
- **`/auto-phase`** — autonomous `/spec-phase`: expand every stub in
  a phase to a full spec.
- **`/auto-develop`** — autonomously implement a task spec (new
  capability — the kit had no `/develop`).
- **`/auto-test`** — autonomously write and run a task's tests (new
  capability — the kit had no `/test`).

**Autonomy has a boundary.** `autonomy-rules.md` defines the hard
gates where an `auto-*` skill stops and surfaces rather than
proceeding: a locked `/contract`, gated files, merging/pushing to
`main`, release tagging, deploys, and destructive or irreversible
operations. Autonomy removes the "what do you prefer?" gate — never
the safety gates. The kit's quality bars (`craft-rules.md`,
`task-rules.md`, `test-rules.md`, `git-flow-rules.md`) and the
"never auto-commit" rule still apply in full.

**Pairs with `/goal`.** `autonomy-rules.md` documents how to run an
`auto-*` skill as a verified multi-turn loop using Claude Code's
built-in `/goal` command (v2.1.139+): `/goal` is the loop engine,
the `auto-*` skill is the methodology. A skill cannot invoke
`/goal` — slash commands are user-input only — so the user runs the
skill under a `/goal` condition. The rule file covers the
transcript-only evaluator and the hard-gate escape clause a goal
condition must carry so the loop terminates at a gate instead of
spinning. (Distinct from the **Goal** section in `CLAUDE.md` from
v0.28.0 — that's a static planning artifact; `/goal` is a loop.)

The contract lives once in `autonomy-rules.md`; the four SKILL.md
files are thin and defer to it. Propagates via `/sync`.

---

## v0.28.0 — 2026-05-19

### Project vision & goal

The kit planned at the phase and task level but had no home for
*why* a project exists or *what it's working toward right now*.
Two new sections in `CLAUDE.md` close that gap — the top of the
planning stack, above phases:

- **Vision** — the long-term direction, the north star. Set
  deliberately, revisited rarely.
- **Goal** — the current objective, narrow and concrete. Rotated
  as it's hit, with an **Achieved** log of past goals.

Both live in `bootstrap/CLAUDE.md.template`, so every newly
bootstrapped project gets them; CLAUDE.md is auto-loaded, so
vision and goal are in context every session.

Wired into two skills:

- **`/plan`** reads Vision + Goal as grounding, weighs proposals
  against them, and gains a conversation pattern (Pattern E) for
  setting/revising the vision and rotating the goal.
- **`/status`** surfaces the current goal as a `🎯 Goal —` line
  above the dashboard (`status.sh`; omitted gracefully when a
  project has no CLAUDE.md or no goal set).

No new skill, no hook — the user picked CLAUDE.md sections +
`/plan` integration + on-demand surfacing. Implements TASK-011.

---

## v0.27.0 — 2026-05-19

### `/task` — sharper spec expansion and priority discipline

Merged a line of `/task` improvements (branch `claude/nifty-banzai`):

- **Two-tier Operation 3** — simple tasks run a short path; complex
  tasks (schema changes, design, perf, breaking changes) add an
  approach-validation step.
- **Task-splitting assessment** (Step 3.1.5) — checks whether a stub
  should be split before it is expanded into a spec.
- **Two-round internal reconnaissance** — Step 3.2a (context +
  conventions) then 3.2b (pattern matching), plus a precedent &
  related-work check (Step 3.2.7).
- **Approach validation** (Step 3.4.5) for complex tasks.
- **Priority signal rule tightened** — a full spec is drafted only on
  an exact signal ("emergency", "urgent", "do it now", "needs to ship
  before X", "this is next up", "top priority"); any other phrasing
  defaults to a stub with an explicit "jump the queue?" ask.

Also extends `task-rules.md` and `task-template.md`. Synced to
projects via `/sync`.

---

## v0.26.0 — 2026-05-18

### `/contract` — system-contract registry with lock + ledger

New skill `contract` (`kit/skills/contract/`), a new rule file
`contract-rules.md`, and a new `contract` stamp model in `stamps.md`.

The problem it solves: a project has a few definitions other code is
bound to — the database schema, an API endpoint shape, a system doc.
When one drifts silently, things break far from the change. There
was no single guarded home for them.

`/contract` gives them one — a repo-root `contracts/` folder:

- **Versioned, date-stamped contracts** — each is a stamp under
  `contracts/stamps/`, kind `schema` / `endpoint` / `doc`, carrying
  `version`, `created`, `last_updated`, and an `is_locked` flag.
- **The lock is a hard block** — a locked contract cannot change.
  `contract.sh update`/`bump` refuse it (exit 3), and a `PreToolUse`
  guard hook denies hand-edits anywhere under `contracts/`. A task
  that needs a locked contract stops until the user unlocks it.
- **Append-only ledger** — `contracts/LEDGER.md` records every
  change: who, what, why, when. `--why` is required on every
  mutating verb.
- **Guard hook is shared** — installs into `.claude/settings.json`
  (committed) so every contributor's session enforces the discipline.

Subcommands: `init`, `status`, `new`, `update`, `bump`, `lock`,
`unlock`, `check`, `off`. Script-driven (`contract.sh` owns all file
mutation so the ledger can't lie); built on `/install-hook`. Opt-in
per project via `/contract init`. Propagates via `/sync`.

This is the single-repo half of the contracts feature. Cross-repo
contract linking and drift detection is a separate, later change.

### `/instruct` — turn human instructions into an AI instruction recipe

New skill `instruct` (`kit/skills/instruct/`).

The problem it solves: humans explain how to do something the way
humans do — prose, brain-dumps, half-formed lists that mix a whole
task with a sub-step. An AI needs the opposite: an ordered set of
atomic, verifiable instructions with no ambiguity.

`/instruct` is the converter. It's a **pre-task** — it produces the
instruction recipe the next session executes against, and never runs
the steps itself:

- **Accepts any input shape** — prose, a paragraph, a rough list.
- **Decomposes to smallest deliverables** — splits every step until
  each produces exactly one verifiable deliverable; refuses to leave
  steps coarse or over-split into keystrokes.
- **Mock run-through** — dry-runs the recipe start to finish to catch
  missing steps, bad ordering, and implicit steps before rendering.
- **Assumptions flagged inline** — judgment calls become a visible
  flagged list, no round-trip questions.
- **Chat-only, read-only** — renders one recipe; writes nothing.

Report-only, no script (decomposition is AI judgment). Propagates to
projects via `/sync`.

---

## v0.25.0 — 2026-05-16

### `/secrets` — provision secrets the AI never touches

New skill `secrets` (`kit/skills/secrets/`) and a new rule file
`secrets-rules.md`, companion to `env-rules.md`.

The problem it solves: getting real secret values into a project's
`.env` without a value ever entering Claude's context — and without
the user having to find, name, or think about a file. `env-rules.md`
and `/import-env` already model *what* secrets a project needs; what
was missing is *provisioning the values*.

`/secrets` closes that gap:

- **Central store outside the repo** — real values live at
  `~/.claude/projects/<project-key>/secrets/env` (mode `0600`), per
  the kit's user-separation convention. `<repo>/.env` is a gitignored
  symlink to it, so the secret's bytes physically cannot sit inside
  the repo. All worktrees of a project share one store.
- **Guided form** — `provision` writes a commented skeleton (per key:
  what it is, required/optional, type, a `Get it:` hint sourced from
  the env-var stamp) and opens it in a GUI editor at the first blank
  field. The user fills a form, not a blank page.
- **Verify loop** — `check` reports `set` / `empty` / `missing` per
  key, never a value, so completeness is confirmed, not assumed.
- **Append-only** — re-running `provision` never clobbers a filled
  value. `migrate` adopts a pre-existing real `.env` into the store.

Two opt-in guard hooks (`/secrets hooks on`, per-machine, built on
`/install-hook`): a `PreToolUse` hook denies the AI reading `.env*`
or the store, and a `UserPromptSubmit` hook blocks secret-shaped chat
pastes before they reach the model (override: prefix `!secret-ok`).

The script may read a value to tell `set` from `empty`, but never
prints one. v1 handles the default `.env`; profiles and non-`.env`
targets are follow-ons.

---

## v0.24.0 — 2026-05-16

### `/git-guard` — git-hygiene lockdown + multi-machine work safety

New skill `git-guard` (`kit/skills/git-guard/`) plus a "Working
across machines" section in `git-flow-rules.md`.

The problem it solves: sessions get abandoned mid-task — a human
walks away, forgets, starts fresh, maybe on a different machine —
and uncommitted work sits stranded and invisible. `/git-guard on`
installs a hook set that closes that gap so nothing has to be
remembered:

- **Claude Code hooks** (`SessionStart` / `Stop` / `PreCompact` /
  `SessionEnd`) — auto-capture work-in-progress as `wip:` commits
  on an isolated branch (rescuing off trunk first), and at session
  start fast-forward the branch and surface abandoned work (dirty
  trees, unpushed branches, `wip/` branches, dirty worktrees).
- **Git hooks** (`pre-commit` / `pre-push`) — block commits and
  pushes that land directly on the trunk branch, and block commits
  containing secret-shaped files.
- Sets `git config pull.ff only`.

Autosave fires on a change threshold (lines / files) with a time
backstop that catches small abandoned changes. Secret-shaped
untracked files are skipped during autosave and rejected at
commit; deliberate overrides via `GIT_GUARD_ALLOW_MAIN` /
`GIT_GUARD_ALLOW_SECRET` (never `--no-verify`).

Per-machine — Claude Code hooks land in `.claude/settings.local.json`,
git hooks in `.git/hooks/`. Built on `/install-hook`. Pull via
`/sync`, then run `/git-guard on` once per machine per project.

---

## v0.23.0 — 2026-05-15

### `bin/init` is MANIFEST-driven — install drift eliminated

`bin/init` previously carried its own hardcoded list of files to copy
and directories to scaffold, maintained by hand and independent of
`MANIFEST.json`. The two had drifted: `MANIFEST.json` declared 26
bootstrap mappings; `bin/init` installed 10. The other 16 templates —
the `cloud` / `runtime` / `test` stamp templates, `settings.json`,
`vocabulary-overrides.md`, `env/ENV.md`, `build/pipeline-config.toml`,
`build/deploy-log.md`, `migrations/MIGRATIONS.md`, `tests/TESTS.md` —
had **no install path at all**, since `/sync` skips bootstrap-policy
files by design. `bin/init` also never installed the `kit/build/`,
`kit/agents/`, or `kit/tests/` trees (those reappeared on first `/sync`).

`bin/init` now reads `MANIFEST.json` and applies every `kit.files`,
`bootstrap.files`, and `scaffold.directories` entry by its policy.
There is no hardcoded file list left in the script. Adding a file to
the kit is now a one-line `MANIFEST.json` edit — `bin/init` and `/sync`
both pick it up with no script change.

#### Added

- **`bin/check-manifest`** — verifies `MANIFEST.json` is a complete,
  accurate inventory of the kit. Fails if a git-tracked file under
  `kit/` or `bootstrap/` is not registered (the kit grew a file, the
  manifest forgot it), or if a manifest `from` points at a path that
  no longer exists. The structural guard against `MANIFEST.json` itself
  drifting from the tree. Run it before a kit release or wire it into
  CI.
- **`opt-in` policy** (`MANIFEST.json`) — for kit content that is
  registered but intentionally not auto-installed. `bin/init` skips it;
  `/sync` already skips any non-`directory-mirror` / `file-replace`
  policy. `kit/dashboard/` now carries this policy, so `MANIFEST.json`
  is a complete inventory of `kit/` while the dashboard stays opt-in.
- **`.github/workflows/kit-checks.yml`** — CI runs `bin/check-manifest`
  and `bin/lint` on every push and pull request: a drifted manifest or
  a platform-specific token in a universal file now fails the build.

#### Changed

- **`bin/init`** — rewritten to be MANIFEST-driven. Now requires
  `python3` to parse `MANIFEST.json` (fails fast with a clear message
  if absent). The 16 previously-orphaned bootstrap templates and the
  `build/` / `agents/` / `tests/` kit trees now install on first init.
- **`MANIFEST.json`** — `kit/dashboard/` registered (`opt-in`); it was
  absent entirely, so the manifest itself was an incomplete inventory.
- **`bootstrap/foundation.json`** — the `branch` field is now a
  `{{KIT_BRANCH}}` placeholder, stamped at init time alongside
  `{{KIT_SHA}}` and `{{TODAY}}` (it was hardcoded to `main`).

### Environment registry — `.claude/environments.json` + the `/environment` skill

First-class environments. The kit had no single definition of "an
environment" — the name was re-derived in `pipeline-config.toml`,
runtime stamps, cloud stamps, and env-var stamps independently, and the
names drifted (`dev`/`local`, `prod`/`production`).
`.claude/environments.json` is now the single source of truth: every
environment name used anywhere in a project must be a key in it.

#### Added

- **`bootstrap/environments.json.template`** → `.claude/environments.json`
  (`skip-if-exists`) — the environment registry. Each environment
  declares a `description`, its `env_file`, and `publish_to` /
  `deploy_to` cloud-stamp targets. Seeded with `local` / `staging` /
  `prod`.
- **`kit/skills/environment/`** — the `/environment` skill.
  `environment.sh` (python3 for JSON parsing) subcommands: `list` /
  `show <env>` (read the registry), `current` / `use <env>` (read and
  set the current working environment), `version [<env>] [--semver
  vX.Y.Z]` (build the canonical version string).
- **Current working environment** — a machine-local pointer at
  `~/.claude/projects/<key>/current-env`, shared across the project's
  worktrees, never committed. Absent ⇒ the registry `default`; `--env`
  always overrides it.
- **`kit/environment-rules.md`** — the environment doctrine: the
  registry schema, the current-env pointer, the
  `v<semver>-<shortsha>-<env>` version-string format, and the rule that
  runtime / cloud / env-var stamps and the deploy pipeline all
  reference registry environment names.

### Versioning consumes the registry — `v<semver>-<sha>-<env>` everywhere

The deploy pipeline and the release flow now build the version string
by calling `environment.sh version` — one builder, not a string
reconstructed independently in each code path.

#### Changed

- **`build/deploy`** — `DEPLOY_TAG` is now `environment.sh version
  <env>` (the `v<semver>-<sha>-<env>` build stamp). An explicit
  `--tag` still wins; `git describe` stays the fallback for projects
  that haven't set up the environment skill.
- **`build/gates/tag-matches.sh`** — the default tag regex accepts the
  `-<shortsha>-<env>` suffix and is anchored end to end:
  `^v[0-9]+\.[0-9]+\.[0-9]+(-[0-9a-f]+-[a-z0-9]+)?$`.
- **`/release`** — Step 5 proposes the *semver*; Step 8 builds the tag
  with `environment.sh version prod --semver vX.Y.Z` instead of
  hand-assembling it. The confirm prompt, AUDIT entry, and closing
  report now show the full `v<semver>-<sha>-<env>` tag.
- **`release-rules.md`, `git-flow-rules.md`** — the deploy-tagging
  doctrine documents `v<semver>-<sha>-<env>` and points at
  `environment-rules.md` for the version model.

### Re-pointed templates + `environment.sh validate` — the naming split is dead

Every environment name in the kit's templates is now a registry key,
and `environment.sh validate` enforces it from here on.

#### Added

- **`environment.sh validate`** — cross-checks the environment names in
  every runtime stamp (`env.environments`), cloud stamp
  (`environments`), env-var stamp (`environments`), and
  `build/pipeline-config.toml` (`[environments] list`) against
  `.claude/environments.json`. Exits 3 on any name that isn't a
  registry key. python3 + PyYAML.

#### Changed

- **The `dev`/`local` and `prod`/`production` naming split is gone** —
  kit templates ship the canonical `local` / `staging` / `prod`:
  `runtime-dev-server.md.template` (`test`→`staging`,
  `production`→`prod`), `runtime-worker.md.template`
  (`production`→`prod`), `pipeline-config.toml.template`
  (`dev`→`local`), and the `cloud.md.template` doc body.
- **`env-rules.md`, `pipeline-rules.md`, `stamps.md`** — env-name
  examples re-pointed to `local`/`staging`/`prod`; the rule that every
  environment name is a key in `.claude/environments.json` is now
  explicit in each.

### Phase 4 — the deploy pipeline consumes the registry

`publish_to` / `deploy_to` were declared in the registry but inert — no
code read them. Now the pipeline does.

#### Added

- **`environment.sh get <env> <field>`** — a machine-readable accessor.
  Prints one field's raw value (`env_file`, `publish_to`, `deploy_to`,
  `description`), empty when unset. The interface stage scripts use to
  read the registry.

#### Changed

- **`build/deploy`** — exports `PUBLISH_TO` and `DEPLOY_TO` (read from
  the registry via `environment.sh get`) for every stage and
  `environments/<env>/deploy.sh`, and shows them in the deploy banner.
  The stage skeletons (`40-publish.sh`, `50-deploy.sh`) and the example
  `deploy.sh` document the vars and how to route on them.
- **`pipeline-rules.md`** — documents the pipeline-wide variables.

### Task triage — a holding area for untriaged tasks

`tasks/backlog/` requires a phase to enter it ("no orphans"), so there
was nowhere to park a task you want tracked long-term but haven't
triaged. `tasks/triage/` is that holding area.

#### Added

- **`tasks/triage/`** — a fourth task directory, scaffolded by
  `bin/init`. A triage task is real — a `TASK-NNN` id and a stub spec
  — but has no phase and no priority, and is deliberately *not* in
  `ROADMAP.md`. The lifecycle is now
  `triage/ → backlog/ → active/ → done/`.

#### Changed

- **`task-rules.md`** — documents the triage holding area: filing to
  it, graduating out of it (assign a phase, `git mv` to `backlog/`,
  add the `ROADMAP.md` line), and the carve-out from the phase rule
  (the "no orphans" rule applies to `ROADMAP.md`, with triage as the
  explicit exception).
- **`/task`** — gains "file to triage" and "graduate from triage"
  operations; no longer forces a phase when there isn't one.
- **`/backlog`** — now includes `tasks/triage/`, shown with a
  `🗂 Triage` state and sorted last (tracked, not yet planned).

### Release planning — `tasks/RELEASES.md`

The kit had only after-the-fact deploy mechanics — release scope was
"whatever merged," read off the integration PR at `/release` time.
`tasks/RELEASES.md` makes release scope a forward-looking plan.

#### Added

- **`bootstrap/RELEASES.md.template`** → `tasks/RELEASES.md`
  (`skip-if-exists`) — the release plan. Per release: version, status
  (📋 planned / 🚧 in progress / ✅ shipped), and the phases / tasks
  slated for it. Slots into the doc family: PHASES → ROADMAP →
  RELEASES → AUDIT.
- **`release-rules.md`** — a "Release planning" section: the release
  lifecycle, declaring scope as phases/tasks, and how `/release`
  cross-checks the plan.

#### Changed

- **`/release`** — Step 5 reads `RELEASES.md` for the planned version
  and scope and cross-checks the declared scope against what merged;
  Step 9 marks the release entry ✅ Shipped with its tag.
- **`/roadmap`** — fixed: its "Shipped in" column looked up a
  `## Production releases` section of `ROADMAP.md` that no template
  ever created. It now reads `tasks/RELEASES.md`.

---

## v0.22.0 — 2026-05-13

### `/export-env` — generate `.env-template` from stamps

Inverse of `/import-env`. Reads every active stamp under `env/stamps/`
and emits a `.env-template` (or filtered variant) at the project root,
with placeholder values and inline metadata comments grouped by
`stamp.group`. The two skills round-trip: import reads `.env*` →
writes stamps, export reads stamps → writes `.env-template`.

#### Added

- **`kit/skills/export-env/export-env.sh`** — pure bash. Subcommands:
  - `build` — write template to `--output` (default `.env-template`)
  - `preview` — same as build but stdout, no write
  - `diff <env-file>` — compare actual file vs stamps; reports missing
    required, missing optional, unregistered keys. Exit 3 on required
    drift, 0 on clean.
  - `list-profiles` — every profile name referenced by any stamp
  - `help`

  Filter flags (apply to all read commands):
  - `--profile <name>` — stamps with `environments[]` containing name
  - `--runtime <name>` — stamps with `used_by.runtimes[]` containing name
  - `--cloud <name>` — stamps with `used_by.clouds[]` containing name
  - `--group <pat>` — substring match against `group:` field
  - `--required-only` — skip `required: false` stamps
  - `--include-deprecated` / `--include-retired` (default: skip)

  Build/preview-only: `--output <path>`, `--force`, `--stdout`.

- **`kit/skills/export-env/SKILL.md`** — orchestrating skill that
  routes the user through filter choice, preview, overwrite
  confirmation, and round-trip validation.

#### Placeholder convention

| Stamp shape | Placeholder |
|---|---|
| required, type=string | `__SET_ME__` |
| required, purpose=secret | `__SECRET__` |
| required, type=url | `__URL__` |
| required, type=int | `0` |
| required, type=bool | `false` |
| required, type=list | `__COMMA_SEPARATED__` |
| required, type=json | `{}` |
| optional + default | the default value |
| optional, no default | empty after `=` |

#### Use cases

- After `/import-env` first run — generate the canonical template
- Generate per-profile template: `--profile production`
- Generate per-runtime template: `--runtime api`
- Minimum-boot template: `--required-only`
- Drift audit: `export-env.sh diff .env.production`

#### Design notes

- **Doesn't write values.** Only placeholders distinct from real
  values (`__SET_ME__`, `__SECRET__`) so a populated `.env` is obvious
  if accidentally committed.
- **Doesn't read existing `.env*` values** — not even to "preserve"
  them across regeneration. Templates are pure metadata.
- **Doesn't auto-commit.** Generated template left unstaged for review.

---

## v0.21.1 — 2026-05-13

### `/import-env` script-driven mechanics — values never enter AI context

Hardens the v0.21.0 import flow. Adds `kit/skills/import-env/import-env.sh`
(pure bash) and rewrites `SKILL.md` to route through it. The orchestrating
skill no longer reads `.env*` files itself; the script does, and returns
KEY names only.

**Security guarantee:** values never leave the script. Every subcommand
reads keys; values are discarded at the read line. No subcommand
returns, logs, or echoes a value. Tested with a `.env` containing fake
secrets — no value appears in any output.

#### Added

- `kit/skills/import-env/import-env.sh` — script-driven mechanics.
  Subcommands:
  - `parse <file>` — KEYs one per line (handles `export` prefix,
    comments, blank lines, malformed lines)
  - `diff <file>` — NEW / KNOWN / MISSING sets vs `env/stamps/`
  - `suggest <KEY>` — heuristic defaults from var-name patterns
    (`*_PASSWORD` → secret, `FEATURE_*` → feature-flag, etc.)
  - `add <KEY> [opts]` — generate stamp at `env/stamps/<kebab>.md`
  - `add-profile <KEY> <profile>` — append profile to `environments[]`
  - `list` — tabulate existing stamps (filterable by required/group)
  - `validate` — coverage check vs `.env-template`

#### Changed

- `kit/skills/import-env/SKILL.md` — rewritten to invoke
  `import-env.sh` throughout. Never reads `.env*` directly.

#### Doctrine

Follows `script-craft.md`: script owns deterministic mechanics;
SKILL.md owns content + choices. Matches the existing
`save.sh` / `runtime.sh` pattern.

---

## v0.21.0 — 2026-05-13

### Env-var registry — stamps + `ENV.md` + `/import-env`

Adds first-class env-var management to the kit. Every env var a project
uses gets a YAML-frontmatter stamp under `env/stamps/`. **No values** —
only metadata: `var_name`, `group`, `required`/optional, `purpose`,
`used_by` (which runtime/cloud stamps depend on it), `environments`
(which profile files set it).

`env/ENV.md` is a human-readable rollup grouped by domain (database,
auth, external-apis, feature-flags, etc.). Profile files at project
root follow the kit's existing runtime-stamp dotenv convention:
`.env-template` (committed reference) + `.env` (local) +
`.env.<profile>` (named profiles like test, staging, production).

#### Added (synced)

- **`kit/env-rules.md`** — conventions, full stamp model, profile
  naming, secret discipline. Documents the `purpose` taxonomy
  (connection / credential / feature-flag / config / secret / url /
  derived) and the `credential` vs `secret` distinction.
- **`kit/stamps.md`** — added the `env-var` stamp model entry.
- **`kit/skills/import-env/SKILL.md`** — interactive bulk-import
  skill. Parses a `.env*` file line by line, drafts a stamp for any
  unregistered var, asks `required` / `group` / `purpose` / `type` /
  description per var. **Never reads values into stamps; never
  echoes values.** Suggests defaults from var-name heuristics
  (`*_HOST` → connection, `*_PASSWORD` → secret, `FEATURE_*` →
  feature-flag, etc.). Supports bulk mode for large `.env` files.

#### Bootstrap (one-time)

- `bootstrap/ENV.md.template` → `env/ENV.md`

#### Scaffold dirs

`env/`, `env/stamps/`.

#### Design notes

- **Why a separate system.** Runtime stamps already declare per-runtime
  `env.required`. Cloud stamps describe per-cloud credentials. Build
  pipeline exports per-deploy-env vars. What was missing: a single
  registry of every env var, with required/optional split, group
  rollup, and audit trail. Env-var stamps fill that gap without
  duplicating per-resource declarations.
- **Stamps don't store values.** Ever. Values live in `.env*` profile
  files; secret-source discipline (1Password / Key Vault / etc.) is
  documented in each stamp's body. The `/import-env` skill is
  explicitly forbidden from echoing values to stdout or logs.
- **Profile convention matches existing kit runtime stamps:**
  `.env-template` (committed) + `.env` (local) + `.env.<profile>`
  (named). Profile names in env-var stamps should match runtime
  stamp `env.environments` keys.
- **`required` vs `optional` is structural.** Required = system
  won't boot without it. Optional = enables/disables a feature
  (has a `default`). Lets tooling answer "what's the minimum env
  set to start?"

---

## v0.20.0 — 2026-05-13

### Deploy pipeline + test infrastructure + `/setup-deploy`

Three closely-tied additions that give every kit-enabled project a
universal, platform-agnostic CI/CD scaffold plus first-class test
archival. After running `/setup-deploy`, deploys are dumb shell calls
(`./build/deploy --env=<env>`) — no AI reasoning at run time.

1. **Migrations system** — `migrations/` folder, `migration-rules.md`,
   `MIGRATIONS.md` registry. Date-sequence naming
   (`YYYYMMDD_NNN_slug.sql`), atomic / idempotent / reversible /
   immutable discipline, language-agnostic (SQL, Python, JS, etc.).
2. **Deploy pipeline** — `build/` scaffolding with universal
   vocabulary: **stages** (numbered scripts), **gates** (reusable
   checks), **args** (`--env`, `--tag`, `--skip-tests`, `--dry-run`),
   **environments** (one folder per env). `--env` is always required,
   never defaulted. `pipeline-rules.md` documents the model.
3. **Test infrastructure** — `tests/` scaffolding mirroring the
   migrations + stamps patterns. Tests live where their native
   framework wants them; the kit references them via stamps in
   `tests/stamps/<dated>.md`. Suites in `tests/suites/<name>.md`
   group stamps for pipeline gates. Container projects get a
   built-in **greenlight** pattern (validate-image → run-local →
   check-logs) under `tests/container/`. `test-rules.md` documents
   the test + test-suite stamp models.
4. **`/setup-deploy` skill** — interactive walkthrough that detects
   project type, asks one question at a time, and fills in the
   scaffolding with project-specific commands. Stages changes for
   git review; never auto-commits. Resumes gracefully on a
   partially-configured project.

#### Added (synced)

- **`kit/migration-rules.md`** — database migration conventions.
- **`kit/pipeline-rules.md`** — platform-agnostic pipeline doctrine.
  Documents stages/gates/args/environments vocabulary.
- **`kit/test-rules.md`** — test stamp model, suite-as-gate
  pattern, container greenlight.
- **`kit/build/deploy`** — universal pipeline entry script.
  Requires `--env`, sources `environments/<env>/env.sh`, runs
  numbered stages, delegates final step to env-specific
  `deploy.sh`, appends to `deploy-log.md`.
- **`kit/build/stages/`** — `10-preflight.sh`, `20-build.sh`,
  `30-test.sh`, `40-publish.sh`, `50-deploy.sh`. The test stage
  parses a suite's frontmatter and runs each member test's
  `run_command`.
- **`kit/build/gates/`** — `git-clean.sh`, `tag-matches.sh`,
  `approval.sh`. Approval requires explicit `yes` (case-insensitive);
  bypassable in CI via `FORCE_APPROVAL=1`.
- **`kit/build/environments/example/`** — `env.sh` + `deploy.sh`
  template. Projects copy per real environment.
- **`kit/tests/suites/pre-deploy.md`** — default test suite stamp
  with empty `tests: []` for projects to fill.
- **`kit/tests/container/`** — `greenlight.sh`, `validate-image.sh`,
  `run-local.sh`, `check-logs.sh`. The greenlight composes the
  three checks; pass = deploy proceeds.
- **`kit/tests/stamps/container-greenlight.md`** — test stamp
  wireable into any suite.
- **`kit/tests/scripts/`** — placeholder folder for fallback test
  scripts (projects without a native test framework).
- **`kit/skills/setup-deploy/SKILL.md`** — interactive setup skill.

#### Bootstrap (one-time)

- `bootstrap/MIGRATIONS.md.template` → `migrations/MIGRATIONS.md`
- `bootstrap/TESTS.md.template` → `tests/TESTS.md`
- `bootstrap/pipeline-config.toml.template` → `build/pipeline-config.toml`
- `bootstrap/deploy-log.md.template` → `build/deploy-log.md`

#### Scaffold dirs

`migrations/`, `build/`, `tests/`, `tests/stamps/`, `tests/suites/`,
`tests/scripts/`.

#### Design notes

- **Approval gates are platform-native, not template logic.**
  Production environments configure approvers in their CI platform
  (Azure DevOps Environments, GitHub Environments, etc.) or via the
  kit's `gates/approval.sh` for interactive deploys.
- **Test stamps don't move tests.** XCTest stays in Xcode, jest
  stays alongside source, pytest stays in `tests/`. The stamp is
  metadata — `location` + `run_command` fields.
- **Tasks need tests** is documented in `test-rules.md` as a rule
  but not enforced. Enforcement (e.g. `/task done` refusing without
  a stamp) is opt-in later.

---

## v0.19.0 — 2026-05-11

### `/runtime` preflight + named env profiles + `stamps.md` doctrine

Structural change worth flagging. Three closely-tied additions:

1. **`/runtime` skill** — preflight + env management for runtime
   stamps. Validates `env.required` is set, runs `depends_on`
   check commands, reports a clean diagnostic with VERDICT:
   READY / NOT READY.
2. **Named env profiles** — runtime stamps gain `env.template`
   and `env.environments` fields. Switch profiles via
   `runtime.sh check <name> --env <profile>`.
3. **`kit/stamps.md`** — canonical models for every reference
   stamp in the kit. Documents the shape of each model (cloud,
   runtime, test, save, skill, agent, mode) and proposes models
   for not-yet-stamped concepts (decisions, postmortems, tasks,
   handoffs, audits). New doctrine file synced as
   `.claude/stamps.md`.

#### Added

- **`kit/skills/runtime/`** — new skill with SKILL.md +
  runtime.sh. Subcommands: `list`, `show`, `check`, `env`,
  `preflight`. Uses python3 + PyYAML for YAML parsing (per
  `script-craft.md`'s "Python only when bash is clumsy" policy).
  Exit codes: 0 ready, 1 operational, 2 usage, 3 not ready.

- **`kit/stamps.md`** — canonical reference-stamp model
  registry. Three layers: universal conventions (field naming,
  evolution rules), canonical models (one section per existing
  stamp type), and proposed models for concepts not yet stamped.
  The place skill authors look first when designing a new stamp
  type.

- **`env.template` and `env.environments` fields** on runtime
  stamps. Existing simple `env.file: ".env"` stamps continue to
  work — new fields are additive.

#### Changed

- **All four runtime templates** (`runtime-dev-server`,
  `runtime-mobile-app`, `runtime-script`, `runtime-worker`)
  gain the new env fields and demonstrate the named-profile
  pattern in their bodies.

- **Runtime template bodies** gain "First-time setup" steps
  that include a preflight check
  (`bash .claude/skills/runtime/runtime.sh check <name>`) and
  document the `--env <profile>` flag for environment switching.

#### Example diagnostic (from `runtime.sh check api`)

```text
runtime: api (dev-server, python)
env file: .env (loaded)
profile:  default

env vars:
  ✓ JWT_SECRET                       set (mysecret)
  ✓ POSTGRES_DB_HOST                 set (192.168.1.6)
  ✗ REDIS_DB_HOST                    NOT SET (required)
  ✗ OPENAI_API_KEYS                  NOT SET (required)
  · LOG_LEVEL                        not set (optional, default: 'INFO')

dependencies:
  ✓ postgres                         reachable
  ✗ redis                            UNREACHABLE
    └─ redis-cli ping
       Could not connect to Redis at 127.0.0.1:6379: Connection refused

VERDICT: NOT READY
  - 2 required env vars missing
  - 1 dependency unreachable
```

This is the actionable diagnostic that prevents the "I ran
`python api.py` and got a Redis stack trace" surprise — the user
sees exactly what's missing before booting.

#### `stamps.md` — what's in it

| Section | Content |
|---|---|
| Universal conventions | snake_case naming, ISO dates, evolution rules, common fields (`name`, `kind`, `tags`) |
| Canonical models | cloud, runtime, test, save (model only — `save.sh` migration pending), skill, agent, mode |
| Proposed models | decision, postmortem, task, handoff, audit (laid out before adoption) |
| Adding a stamp | Five-step process for new stamp types |

#### Compatibility

- **Existing runtime stamps continue to work.** `env.file: ".env"`
  is still valid. New fields (`env.template`, `env.environments`)
  are additive.
- **Save stamp model is documented but not yet adopted.** Current
  `save.sh` emits blockquote-style metadata (`> **When.**`).
  Migration to YAML frontmatter per the canonical model is targeted
  for v0.20.0+.
- **PyYAML dependency** — `runtime.sh check/env` requires PyYAML.
  Script fails fast with a clear install instruction
  (`pip install pyyaml`) if missing.

#### Migration: adopting env profiles in existing stamps

If your project has runtime stamps from v0.18.0 with just
`env.file: ".env"`:

1. Add `env.template: ".env-template"` if you have a committed
   example file.
2. Add `env.environments` if you want named profiles:
   ```yaml
   env:
     template: .env-template
     file: .env
     environments:
       local: .env
       test: .env.test
       production: .env.production
     required: [...]
   ```
3. Run `bash .claude/skills/runtime/runtime.sh check <name>` to
   see the new diagnostic in action.

No skill ships that's forced to use the new fields. Backward
compatibility is intact.

---

## v0.18.0 — 2026-05-11

### `.claude/runtimes/` + `.claude/tests/` — reference stamps for local-dev + test scenarios

Structural change worth flagging. Two new per-repo structures, both
following the **reference stamp** pattern established by
`.claude/clouds/` in v0.16.0:

- **Reference stamp** — the YAML frontmatter at the top of a
  markdown file that gives it a machine-readable identity. Skills
  parse the stamp; humans read the body. One file per resource,
  one directory per concept. Coined this release as the canonical
  kit term for the pattern we've been shipping since clouds.

#### Added

**`.claude/runtimes/`** — one file per runnable thing in the project.
Captures how to install, run, test, and lint it; ports; env
requirements; dependencies on other runtimes/services; health
checks. Replaces the prose `## Commands` / `## Local dev` /
`## Environment variables` sections in CLAUDE.md.

Four kind-specific templates ship:

- **`_template-dev-server.md`** — long-running with a port (web
  frontends, REST/GraphQL APIs).
- **`_template-mobile-app.md`** — build-and-run (iOS, Android,
  Flutter, React Native). Captures simulator/device defaults
  and build artifact paths.
- **`_template-script.md`** — one-shot CLI scripts and batch
  tools.
- **`_template-worker.md`** — long-running queue consumers / cron
  jobs / file watchers. Captures broker / queue config.

**`.claude/tests/`** — one file per integration test scenario.
Each test declares which runtimes it requires, points at a
verification script, and (importantly) marks that script as a
**reference implementation** for clients wanting to call the
same endpoints or walk the same flow.

Four kind-specific templates ship:

- **`_template-endpoint-test.md`** — single API endpoint
  verification. Script doubles as how-to-call-this-endpoint
  documentation for client code.
- **`_template-flow.md`** — multi-step user flow (signup,
  checkout, etc.).
- **`_template-e2e.md`** — end-to-end across multiple runtimes
  (web + api + worker). Coordinates parallel runtime starts.
- **`_template-smoke.md`** — minimal "does it boot?" check.

#### Why both at once

Runtimes and tests are paired concepts. A test declares
`runtimes_required: [api]`, and the orchestrating skill (future
work) reads the runtime stamp to know how to start it. Tests
reference runtimes; runtimes have no dependencies on tests. They
ship together so the schema can co-evolve.

#### MANIFEST changes

- **8 new bootstrap entries** (skip-if-exists for each template).
  Filename pattern: `_template-<kind>.md` — the `_` prefix marks
  them as templates, not real entries.
- **2 new scaffold dirs**: `.claude/runtimes/`, `.claude/tests/`.
- **`bootstrap/CLAUDE.md.template`** — `## Commands`, `## Local dev`,
  and `## Environment variables` sections become short overviews
  pointing at `.claude/runtimes/`. **Affects fresh bootstraps only;
  existing projects keep their content** (skip-if-exists).

#### The "reference implementation" insight

Tests aren't just verification. Every test's verification script
shows exactly how a client calls the system. iOS / web / other
clients can read the test scripts to learn the contract.

The `references` field in test stamps makes this explicit:

```yaml
references:
  - file: tests/scripts/chat-happy-path.sh
    purpose: "Reference implementation — how to call POST /chat from a shell"
```

A future `/show-contract <endpoint>` skill could pull these
together. Not built yet — laying the ground.

#### Migration from CLAUDE.md prose → `.claude/runtimes/` (existing projects)

If your project has commands and run instructions in CLAUDE.md,
the new structure is strictly cleaner — especially for multi-
runtime projects.

**No skill is forced to use `.claude/runtimes/` in v0.18.0.**
`/build`, `/run`, `/release` continue to read CLAUDE.md as before.
Migrate when ready; future versions may integrate the skills.

**Steps:**

1. After `/sync` pulls v0.18.0, you'll have four runtime templates
   and four test templates under `.claude/runtimes/_template-*.md`
   and `.claude/tests/_template-*.md`, plus empty `runtimes/` and
   `tests/` directories ready for real entries.

2. **For each runnable thing** in your project (API, web frontend,
   worker, CLI tool, mobile app), pick the right template and
   create `.claude/runtimes/<name>.md` (e.g. `api.md`, `web.md`,
   `worker.md`). Naming: kebab-case, descriptive of what it is.

3. **Fill in the stamp first** (the YAML frontmatter):
   - `name`, `kind`, `language`, `framework`
   - `commands` — from your CLAUDE.md `## Commands` table
   - `ports`, `env`, `depends_on` — from CLAUDE.md sections + .env.example
   - `health_check` — from your project knowledge
   - `process.type`, `tags` — context

4. **Fill in the body** — the qualitative bits from CLAUDE.md's
   `## Local dev` section: first-time setup, gotchas, references.

5. **Replace CLAUDE.md sections** with short overviews:
   - `## Commands` → one line pointing at `.claude/runtimes/`
   - `## Local dev` → one line pointing at `.claude/runtimes/`
     for the per-runtime first-time setup
   - `## Environment variables` → note that per-runtime env vars
     live in stamps now

6. **For tests** — for any integration scenario you regularly
   exercise (an endpoint smoke test, a signup flow, an e2e),
   pick a test template and create `.claude/tests/<name>.md`.
   Point the `verification.script` at where your actual script
   lives in the repo.

#### Compatibility

- **Pure additive at the file-layout level.** Existing projects
  keep all current files.
- **`/build`, `/run`, `/release` continue reading CLAUDE.md** as
  before. Skill integration with the new stamps is targeted for
  v0.19.0+.
- **The bootstrap CLAUDE.md.template change is fresh-bootstrap-only.**
  `skip-if-exists` protects existing projects.

---

## v0.17.0 — 2026-05-11

### Auto-save (toggle) + install-hook foundation

Adds session-lifecycle auto-save built on Claude Code hooks. Toggle
ON for big sessions; toggle OFF when not needed. Plus a reusable
foundation (`install-hook`) that any future skill can use to wire
up its own hooks.

#### Added

- **`kit/skills/install-hook/`** — reusable JSON manipulator for
  Claude Code's `settings.json` hooks block. Subcommands:
  `add <Event> <command>`, `remove <Event> <command>`, `list`.
  Idempotent. Defaults to `.claude/settings.local.json`
  (per-user, gitignored) but can target any settings file via
  `--target`. Uses python3 for JSON manipulation (per
  `script-craft.md`'s "Python only when bash is clumsy" rule —
  JSON-by-bash is genuinely clumsy).

- **`kit/skills/auto-save/`** — toggle skill that installs three
  Claude Code hooks via `install-hook`:
  - `SessionStart` → `auto-save.sh context` emits JSON injecting
    "auto-save mode active" instruction into the AI's context.
    The AI reads it on session start and knows to do periodic
    in-session merges via `/save --mode replace`.
  - `PreCompact` → `auto-save.sh archive` archives the current
    `SAVED.md` before context compaction (otherwise the thread is
    lost and the next merge would write a stub).
  - `SessionEnd` → `auto-save.sh archive` archives `SAVED.md` at
    session termination — the standard archive-style save we'd
    do manually.

  Subcommands: `on`, `off`, `status`. Per-user by default
  (writes to `.claude/settings.local.json`).

#### Cadence + merge rules

When auto-save is on, the SessionStart hook injects this guidance:

> Every 5–8 user prompts, OR at any clear thread shift, invoke
> `/save --mode replace` with merged content.

Section-by-section merge behavior (in auto-save's SKILL.md):

| Section | Behavior |
|---|---|
| `> **When.**` | Update timestamp |
| `> **Thread.**` | Keep unless materially shifted |
| `✅ What we did` | **Accumulate** |
| `🧠 What we worked out` | **Accumulate** |
| `🚧 What's open` | **Replace** with current state |
| `🧪 Threads not yet pulled` | **Accumulate** |
| `📎 References` | **Accumulate, dedupe** |

#### Honest calibration

Two schema assumptions in this release that are testable only
with real use:

1. Hook entry schema (`{"matcher": "", "hooks": [{"type": "command", ...}]}`).
   If Claude Code expects a simpler shape for session-lifecycle
   hooks, `install-hook.sh` is the single place to fix.
2. SessionStart context-injection output shape
   (`{"hookSpecificOutput": {"hookEventName": "SessionStart", "additionalContext": "..."}}`).
   If the actual schema differs, `auto-save.sh`'s `cmd_context`
   function is the single place to fix.

Both are isolated to one function each — easy patch in v0.17.1 if
needed.

#### Compatibility

Pure additive. Existing skills unchanged. Two new skill directories
appear in projects on next `/sync`. No structural-change alert
(no breaking changes).

The `install-hook` script is reusable foundation — future skills
wanting to wire up their own hooks should use it rather than
hand-editing `settings.json`.

---

## v0.16.0 — 2026-05-11

### Auditor agent + `.claude/clouds/` structure

Two structural changes worth flagging:

1. **`/audit` becomes script-driven + uniform output.** `audit.sh`
   handles deterministic scaffolding (header, library table, section
   headers, severity scheme). The new `auditor` agent (`kit/agents/auditor.md`,
   replaces the retired `code-reviewer` agent) handles judgment.
   Same output shape every invocation.
2. **`.claude/clouds/` directory** — one file per cloud / deployment
   surface. Existing projects with cloud info in `CLAUDE.md` should
   migrate; see the migration section below.

#### Added

- **`kit/agents/auditor.md`** — broader-scope auditor with lens
  parameter (`code` / `docs` / `config` / `architecture` / `security` /
  `mixed`). Read-only (Read/Glob/Grep/Bash diagnostic). Returns a
  uniform structured audit body for the calling skill to wrap +
  persist.

- **`kit/skills/audit/audit.sh`** — scaffolding + persistence script
  for `/audit`. Subcommands: `resolve` (scope info), `scaffold` (markdown
  skeleton with `<to-fill>` placeholders), `validate` (sections + no
  unfilled placeholders), `save` (writes to `docs/audits/<date>-<slug>.md`
  with collision suffix), `lenses` (list). Top-of-script arrays
  declare sections, severity tiers, lenses, manifest parsers, and
  ignored paths — extend by editing the array.

- **`bootstrap/cloud.md.template`** — per-cloud template. Each
  surface gets a file at `.claude/clouds/<name>.md` with frontmatter
  (name, provider, kind, environments, pulls_from) + body sections
  (auth, commands, config files, gotchas, references). One template,
  many surfaces. Frontmatter is machine-parseable for future skill
  integration.

- **`.claude/clouds/` scaffold directory** — added to MANIFEST so
  fresh bootstraps get the dir.

#### Changed

- **`kit/skills/audit/SKILL.md`** — overhauled. The skill now
  orchestrates: `audit.sh resolve` → invoke `auditor` agent →
  `audit.sh validate` → `audit.sh save`. Adds an explicit
  **Output policy** section (same load-bearing rule as `/status`'s):
  AI passes the assembled audit to the user verbatim, no summary,
  no preamble, no closing chat.

- **`bootstrap/CLAUDE.md.template` `## Deploy` section** — now a
  short overview + pointer to `.claude/clouds/`, not a prose blob.
  This affects FRESH bootstraps only; existing projects keep their
  old `## Deploy` content because the template is `skip-if-exists`.
  Migration to the new structure is opt-in (see below).

- **MANIFEST.json**:
  - New bootstrap entry: `cloud.md.template` → `.claude/clouds/_template.md`
    (skip-if-exists; the `_` prefix marks it as a template, not a
    real cloud entry).
  - New scaffold directory: `.claude/clouds/`.

#### Removed

- **`kit/agents/code-reviewer.md`** — retired. Its PR-review use case
  folds into `auditor` invoked with `--lens code`. Severity scheme
  unified on CRITICAL/HIGH/MEDIUM/LOW (was BLOCKER/WARN/NIT in
  code-reviewer). If your skills called `code-reviewer` directly,
  switch them to `auditor` with appropriate lens.

#### Migrating cloud info from `CLAUDE.md` `## Deploy` → `.claude/clouds/`

If your project has cloud / deploy details in CLAUDE.md, the new
structure is strictly cleaner — especially for multi-cloud setups.
**No skill is forcing this migration in v0.16.0** — `/release` and
`/status` continue to read from CLAUDE.md as before. Migrate when
ready.

**Steps:**

1. After `/sync` pulls v0.16.0, you'll have `.claude/clouds/_template.md`
   and the empty `.claude/clouds/` directory. Verify with
   `ls .claude/clouds/`.

2. **For each cloud / deployment surface** mentioned in your CLAUDE.md
   `## Deploy` (or scattered in Commands / Tech stack), create a
   per-resource file at `.claude/clouds/<name>.md` following the
   template. Naming convention: `<provider>-<service>[-<env>].md`,
   e.g. `firebase-hosting.md`, `azure-acr.md`, `azure-aks-prod.md`.

3. **Granularity:** one file per RESOURCE, not per provider. ACR
   and AKS are distinct surfaces with distinct commands — separate
   files, cross-referenced via the `pulls_from` frontmatter:

   ```yaml
   # In .claude/clouds/azure-aks-prod.md:
   pulls_from: [azure-acr]
   ```

4. **Copy the relevant prose** from CLAUDE.md into each new file's
   sections (Auth, Commands, Config files, Gotchas). The frontmatter
   captures the machine-readable bits (project ID, region, environments).

5. **Once everything has moved**, replace your CLAUDE.md `## Deploy`
   section with a short overview + pointer to `.claude/clouds/`:

   ```markdown
   ## Deploy

   Deploy targets and cloud surfaces are documented per-resource at
   `.claude/clouds/<name>.md`. Run `ls .claude/clouds/` to see them.

   <one-line overview of what this project deploys>
   ```

6. **Update `.claude/settings.json`** if you want auto-allow on
   cloud CLI commands you use frequently (e.g. `firebase deploy:*`,
   `az aks:*`, `kubectl rollout:*`). Distinct from cloud docs —
   `settings.json` configures the *harness*; cloud files document
   the *surfaces*.

7. **Verify nothing's lost** — git diff your CLAUDE.md to confirm
   what you trimmed lives in `.claude/clouds/` now.

The kit does NOT automate this migration in v0.16.0. Future versions
may ship a `/migrate-clouds` skill if the pattern proves valuable.

#### Compatibility

- **`/audit` output shape changes** — existing audits in `docs/audits/`
  are unaffected (they're just files). New audits use the locked
  structure. Anyone scripting against `/audit`'s output format
  should review the new shape.
- **`code-reviewer` agent removed** — `/sync` will surface this as
  a "removed in kit" file. Confirm the deletion if no project
  skills call it directly. If they do, switch the call to `auditor`.
- **`.claude/clouds/` migration is opt-in** — existing CLAUDE.md
  `## Deploy` sections continue to work in v0.16.0. v0.17.0+ may
  start integrating `.claude/clouds/` into `/release` and `/status`.

---

## v0.15.0 — 2026-05-10

### /status becomes script-driven + inbox surfaced

Structural change worth flagging: **`/status` is now Cat 1F per
`script-craft.md` — the entire user-facing report is rendered by
`kit/skills/status/status.sh`, not synthesized by the AI per
invocation.** Same project state → same output, every time.

Plus: status now surfaces unread inbox messages addressed to you,
so they're visible alongside production / branch / tasks state
instead of waiting for a separate `/inbox` run.

#### Added

- **`kit/skills/status/status.sh`** — deterministic project
  snapshot renderer. Subcommands:
  - `dashboard` (default) — full markdown report including §2
    box, recent commits, open PRs (via `gh`), in-flight tasks,
    top of roadmap, and inbox.
  - `data` — raw `key=value` lines for composition / debug.
  - Exit codes 0 / 1 (not in git repo) / 2 (usage error).

- **Inbox section in /status output** — counts and lists up to 5
  unread messages from `.claude/inbox/<your-handle>.md` (identity
  from `git config user.name`). Silently skipped if the project
  has no `.claude/inbox/` directory.

#### Changed

- **`kit/skills/status/SKILL.md`** — gains a "**Output policy
  (the load-bearing rule)**" section with explicit MUST /
  MUST NOT / MAY language. The AI's job is to pass the script's
  stdout to the user verbatim — no summary, no preamble, no
  closing remarks, no section reordering. This is the load-bearing
  contract for every script-driven skill going forward.

- **`/status` output shape** — values in the §2 dashboard now use
  ASCII separators (`|`, `/`, `-`) instead of `·` and `—`. Reason:
  bash `${#var}` is locale-dependent (bytes vs chars), so values
  with multi-byte chars broke padding math. Box-drawing chars in
  borders stay Unicode (those aren't padded). Net effect: rock-solid
  alignment, slightly less ornate values.

#### Deferred to a later release

- §23 Activity timeline (was sourced from `tasks/AUDIT.md`)
- §25 Alert variants ("anything off" section)

Both are conditional sections in the original spec; the v1 script
covers the core ~90% of snapshot value. They can land in v0.15.x
or v0.16.x once we know the core is stable.

#### Compatibility

Pure additive at the file-layout level. Existing projects pull via
`/sync` without breakage. The script-driven render is a behavior
change for `/status`, but the skill's *purpose* (read-only project
snapshot) is unchanged. Anyone who built habits around the
free-form prior output will notice a tighter, more predictable
shape.

---

## v0.14.0 — 2026-05-10

### /load skill + user-global save state + branch tracking

Structural change worth flagging: **`/save` no longer writes to
`docs/saved/` inside the project repo.** Saves now live in
user-global space at `~/.claude/projects/<mangled-repo-key>/saves/`,
matching the existing memory-directory convention.

The bigger picture: claude-kit is starting to push toward
user-separation where it makes sense. Personal continuity (saves,
working memory, "where I left off") goes user-global; team-shared
project context (decisions, postmortems, audits, handoffs) stays
project-local. `/save` is the first feature to land in this
direction; `/handoff` is its team-shared counterpart.

#### Added

- **`/load` skill** — read-side companion to `/save`. Reads
  `SAVED.md`, scans recent TIMELINE entries, and surfaces `git log`
  activity since the save was written so the AI can flag mismatches
  ("you said X was open, but commit Y closed it"). Includes
  `load.sh` script with subcommands `status` / `orient` / `branch` /
  `checkout`. Exit codes 0/1/2/3 per `script-craft.md`.

- **Branch tracking in `/save`** — `save.sh write` auto-injects
  `> **Branch.** <name>` into SAVED.md's header block if not
  already present. Captured via `git symbolic-ref --short HEAD` —
  records "None" for detached HEAD or repos with no commits.
  Idempotent: won't overwrite an existing Branch line, so users can
  manually mark a save as branch-agnostic (`> **Branch.** None`).

- **`load.sh checkout` subcommand** — checks out the branch
  recorded in SAVED.md. Strict refusals: dirty working tree
  (untracked counts), branch doesn't exist locally, branch is in
  use by another worktree, or saved branch is "None"/unrecorded.

- **`save.sh current-branch` subcommand** — exposed for `/load`
  and external readers. Echoes current branch or "None".

#### Changed

- **`/save` storage location** moved from project-tracked
  `docs/saved/` to user-global
  `~/.claude/projects/<key>/saves/`. Three concrete benefits:
  1. **Survives `git checkout`.** Saves visible from any branch.
     `/load` can read a save and offer to switch back to the saved
     branch from anywhere.
  2. **Unified across worktrees.** `git rev-parse --git-common-dir`
     resolves to the *main* repo path; `cd -P` / `pwd -P` follows
     symlinks (critical on macOS where `/tmp → /private/tmp`
     would otherwise fragment keys). All worktrees of one project
     share one save state.
  3. **Cross-project trajectory.** `ls ~/.claude/projects/*/saves/SAVED.md`
     gives a one-shot "what have I been working on lately" view.

- **`MANIFEST.json`** — `docs/saved` removed from the scaffold
  directories array. The kit no longer creates that path; saves
  initialize lazily under `~/.claude/projects/<key>/saves/` on
  first `/save`.

#### Compatibility

If you ran `/save` between v0.12.0 and v0.13.0, your old saves
are still at `<project>/docs/saved/`. They aren't readable by
the new `/load` (which looks only in user-global space). To
migrate, manually move them:

```sh
mkdir -p ~/.claude/projects/$(pwd -P | tr / -)/saves/
mv docs/saved/* ~/.claude/projects/$(pwd -P | tr / -)/saves/
rmdir docs/saved/
```

In practice the migration burden is near-zero — `/save` only
shipped 12 hours ago in v0.12.0 and isn't yet in active use.

---

## v0.13.0 — 2026-05-10

### Subagent foundation + settings scaffold

Two additive pieces that bring claude-kit closer to the Claude Code
feature surface projects already have access to but the kit didn't
yet template:

1. **Subagent definitions** — `kit/agents/` directory with three
   canonical agents (code-reviewer, doc-scanner, spec-expander).
   Kit-shipped agents synced to `.claude/agents/` per project.
2. **Settings scaffold** — `bootstrap/settings.json.template` so
   every project bootstrapped from the kit gets a Claude Code
   `settings.json` shape it can extend (permissions, env, hooks).

#### Added

- **`kit/agents/code-reviewer.md`** — restricted to Read/Glob/Grep/Bash
  (diagnostic). Opus default. Critical-review agent for `/review`,
  `/audit`'s deep pass, pre-merge verification. Returns a structured
  review with severity-tagged concerns (BLOCKER / WARN / NIT) and a
  ship / fix-first / needs-discussion verdict.

- **`kit/agents/doc-scanner.md`** — restricted to Read/Glob/Grep.
  Sonnet default. Multi-file markdown scanner for `/update-docs`,
  `/retro`, `/rule-promote`, `/lessons`. Returns findings grouped by
  theme with `path:line` citations and verbatim quotes.

- **`kit/agents/spec-expander.md`** — Read/Glob/Grep/Bash. Opus default.
  Expands task stubs into full specs (purpose, acceptance criteria,
  files expected to change, out-of-scope, test plan, risks). For
  `/spec-phase`, `/task`, `/mvp`. Grounds specs in actual codebase
  paths via Read/Glob — no fabricated file references.

- **`bootstrap/settings.json.template`** — minimal Claude Code
  settings scaffold with `permissions` / `env` / `hooks` keys ready
  for the project to extend. Empty values — kit doesn't ship
  opinionated defaults that might conflict with project preferences.
  Use `/fewer-permission-prompts` after bootstrap to auto-populate
  read-only auto-allows.

#### MANIFEST changes

- **Sync entry** added: `kit/agents/` → `.claude/agents/`
  (`directory-mirror` policy, same as `kit/skills/` and `kit/modes/`).
- **Bootstrap entry** added: `bootstrap/settings.json.template` →
  `.claude/settings.json` (`skip-if-exists` policy — project owns it
  after bootstrap).

#### Compatibility

Pure additive. Existing projects pull via `/sync`:

- New `.claude/agents/` directory appears with three canonical agents.
  Existing skills don't currently call named agents (only
  `general-purpose` and `Explore`); the new agents are available for
  skill authors to start using.
- Existing projects that already have a `.claude/settings.json` are
  untouched (skip-if-exists). Projects without one will receive the
  scaffold on next bootstrap.

#### Note on prior calibration

A bug was floated and retracted during this release. The
`/handoff` skill's "welcome.md auto-loads via @-import" contract
was claimed to be violated; on re-verification, the bootstrap
`CLAUDE.md.template` already ships the full `@-import` block
including `@.claude/welcome.md`. No fix needed — contract honored.

---

## v0.12.0 — 2026-05-10

### Save skill + script-craft doctrine — script-driven skill foundation

Introduces the **script-driven skill pattern**: skills whose mechanics
live in a versioned bash script that ships alongside the SKILL.md.
The script owns deterministic plumbing (file moves, archive policy,
timestamps); the AI owns synthesis and choice routing. Same outcome
every run — no AI re-interpretation of mechanics.

`/save` is the canonical example and the first user-facing skill in
this pattern. It's distinct from `/handoff`: thread-of-work
checkpoint (lightweight, frequent) vs project-leave snapshot
(heavyweight, occasional).

#### Added

- **`kit/skills/save/SKILL.md`** + **`kit/skills/save/save.sh`** —
  mid-session state-save. Snapshot what we did, worked out, and
  what's open. Script handles `docs/saved/SAVED.md` (current),
  archived snapshots at `docs/saved/<YYYY-MM-DD-HHMM>.md`, and
  newest-first index at `docs/saved/TIMELINE.md`. Subcommands:
  `status`, `write <file> [--mode auto|archive|replace]`, `archive`.
  Exit codes: 0/1/2/3 per script-craft.md.

- **`kit/script-craft.md`** — doctrine for create/update/run. Covers
  when a script is appropriate (deterministic mechanics) vs when
  not (synthesis/judgment), folder structure, language policy
  (bash default), the canonical skeleton, exit-code contract, I/O
  discipline, and portability boundary (BSD/macOS + GNU/Linux;
  Windows out of scope). Synced to projects as
  `.claude/script-craft.md` (file-replace).

- **`docs/saved/`** added to MANIFEST scaffold — projects get the
  directory at init.

#### Changed

- **`kit/skills/sync/SKILL.md`** Step 6 — added explicit "Preserve
  exec bit on script files" rule. Every copy operation chmod +x's
  files under `kit/skills/**/*.{sh,py,ts,js,mjs}` and `bin/`.
  Belt-and-suspenders with the SKILL.md `bash <script>` invocation
  convention that script-driven skills use.

- **`kit/skills/new-skill/SKILL.md`** — sixth input added to the
  scaffold question block: "Script mechanics — none / partial /
  full?" Picks a script-mode clause for the behavior contract.
  If partial or full, scaffolds `<name>.sh` skeleton alongside
  SKILL.md, following script-craft.md conventions. Pushback rule
  fires when the script answer mismatches the purpose (e.g.
  "partial" for a pure-synthesis skill).

- **`kit/task-rules.md`** — added blockquote pointer to
  `script-craft.md` in the doctrine-references section, alongside
  the existing Craft / Output / Git / Release / Batch / Vocabulary
  pointers.

#### Compatibility

Pure additive. Existing projects pull via `/sync` without breakage.
The new SKILL.md questions in `/new-skill` only fire when
scaffolding a new skill; existing skills are unaffected. The chmod
rule in `/sync` only chmod's files the sync was already copying.

---

## v0.11.0 — 2026-05-08

### Orchestrator integration — read-side hooks for cross-repo notices

Closes the loop with [claude-orchestrator](https://github.com/ChazzCoin/claude-orchestrator).
Without this, the orchestrator could drop coordination signals into a
sub-repo (`<repo>/.claude/active-migrations.md`, etc.) and the sub-kit
wouldn't know to read them on session start.

Generic enough to work with any orchestrator that writes `.claude/active-*.md`
into a sub-repo — the v1 active concern is migrations, but `active-adrs.md`,
`active-contract-changes.md`, and other future variants plug in without
further kit changes.

#### Added

- **`bootstrap/CLAUDE.md.template`** grows a `## Macro architecture (orchestrator)`
  section after `## Platform`. Declares the orchestrator repo path
  (`{{ABSOLUTE_PATH_TO_COMPANY_ORCHESTRATOR or "n/a — solo project"}}`),
  points at the orchestrator's macro-state files (`stack/`, `contracts/`,
  `conventions/`, `features/`) for cross-repo context, and points at the
  active-orchestrator-notices rule below for session-start reads.

- **`kit/task-rules.md`** grows an `## Active orchestrator notices` section
  between Schema discipline and Files-that-require-explicit-permission.
  Defines the discipline for any `.claude/active-*.md` files dropped by an
  upstream orchestrator: read on session start and at task start, treat as
  authoritative cross-repo state, never edit or delete by hand, don't mirror
  into project files. Falls open if the orchestrator path is `n/a — solo project`.

#### Behavior

When a sub-kit'd project is registered with an orchestrator:
1. Sub-repo's CLAUDE.md declares the orchestrator path
2. Orchestrator's `/migration` skill drops `<sub>/.claude/active-migrations.md`
3. Sub-kit reads it on session start (per the new task-rules.md section)
4. Sub-kit surfaces open migrations to the user in initial orientation
5. Sub-kit treats the file as read-only — orchestrator regenerates it
   wholesale; hand edits get overwritten

#### Compatibility

Pure additive change. Existing projects can pull via `/sync` without
breakage. The orchestrator-integration sections are no-ops if the
project doesn't declare an orchestrator path (`n/a — solo project`).

---

## v0.10.0 — 2026-05-07

### Craft rules + web stack defaults

Two structural additions and one expansion of the platform-conventions
pattern.

#### Added

- **`kit/craft-rules.md`** — universal code-quality discipline. Sits
  alongside `git-flow-rules.md`, `release-rules.md`, `output-rules.md`
  in the rule-decomposition pattern. Covers: build it right the first
  time, modular by default, reusable / dynamic / composable, naming,
  comments, error handling, dead code, premature abstraction. Applies
  to every project, every language. Referenced via blockquote pointer
  from `task-rules.md`.
- **`kit/web-conventions.md`** — platform reference for web projects,
  mirroring `kit/ios-conventions.md`. Includes a **`## Default stack`**
  section at the top stating the kit's opinionated default for new
  browser SPAs:
  - Vite 6+ (ESM) · React 18 (JSX) · Tailwind 3+ + PostCSS · lucide-react
  - Firebase (Auth + DB + Hosting) with cache-discipline headers
  - Playwright (chromium-only, headless gate, headed `:watch`)
  - No state-management library by default
  - **Secondary default for paired Node backends:** Node ≥20 ESM,
    strict TypeScript, `tsx watch` / `tsc`, Express 4 + better-sqlite3
    + dotenv (the `claude-messages` / Galt shape).

#### Changed

- **`kit/ios-conventions.md`** — added a `## Default stack` section
  near the top so the convention is consistent across platforms
  (SwiftUI · Swift 5.9+ · SPM · Realm · Firebase · XCTest+XCUITest ·
  TestFlight via `/ios-release`).
- **`kit/web-task-rules.md`** — replaced the `STATUS: PLACEHOLDER`
  contents with the real defaults pulled from the chosen web stack:
  concrete verification gate (`npm run build` + `npm run test:e2e`),
  protected files list (build/test/hosting config, security rules,
  `paths.js`), Firebase schema discipline rules, gotchas tied to the
  verification gate.
- **`kit/task-rules.md`** — added a blockquote pointer to
  `craft-rules.md` in the existing rule-pointer list.

#### Architecture and navigation discipline

- **`kit/craft-rules.md`** — two new sections:
  - **Architecture from day one.** Separate business logic from UI
    views. Decide the architectural shape before file three. Cleanup-
    as-you-grow doesn't work — by the time the seams hurt, they're
    load-bearing.
  - **Navigation discipline.** Set up real navigation from the first
    commit. View-state app routers (`useState("landing")` /
    `setView("dashboard")`) are the explicit anti-pattern. Web
    default: React Router. iOS default: `NavigationStack` with typed
    path.
- **`kit/web-conventions.md`** — two new sections:
  - **Architecture — separation of concerns.** Layer model table:
    `firebase/` + `models/` + `lib/` are leaves; `hooks/` own
    business logic; `components/ui/` are render primitives;
    `components/<area>/` are feature views; `pages/` compose. Rules:
    components don't call Firebase directly, hooks don't render,
    pages compose-don't-compute.
  - **Routing.** React Router v6+ from the first commit. Mount
    `BrowserRouter` at `main.jsx`; define routes in `App.jsx` or
    `src/routes.jsx`. `<Navigate>` redirects for auth gating.
    Deep-link aware.
- **`kit/ios-conventions.md`** — two new sections:
  - **Navigation.** `NavigationStack` with typed `NavigationPath`
    (or enum-driven path). One navigator per tab / per main flow.
    Sheet-vs-push semantics. State restoration via `@SceneStorage`.
  - **Architecture — ViewModels (separation of concerns).** iOS 17
    `@Observable` and pre-17 `ObservableObject` patterns. Views
    render + dispatch intents; ViewModels own state, derived data,
    and data-access calls. Stores / Repositories injected into
    ViewModels.

#### Naming + type discipline

- **`kit/craft-rules.md`** — three sections changed:
  - **Naming.** New casing table — kit-wide and overrides language
    idioms where they conflict. Classes / types / structs / enums /
    protocols → **PascalCase**. Variables / properties / fields →
    **camelCase**. Functions / methods → **camelCase**. React hooks
    → camelCase prefixed `use…`. Constants → UPPER_SNAKE_CASE.
    Python in this kit uses camelCase, not PEP 8 snake_case —
    consistency across the kit beats deference to per-language
    style guides.
  - **Type strictness (new section).** The kit declares types
    everywhere, regardless of whether the language requires them.
    Per-language mechanism: JSDoc on JS / JSX (web kit default,
    validated by `tsconfig.json` with `checkJs: true`); type hints
    on Python; explicit annotations on Swift; native types on
    Go / Rust / Java / Kotlin / C#. No `any` / `unknown` /
    dynamic-type escape hatches. Section includes JSDoc patterns
    for component props, hooks, and type-only utilities.
  - **Comments (rewritten).** Three reasons to comment: types
    (JSDoc / docstrings — part of the contract, not commentary),
    why (hidden constraints, workarounds), and future-dev
    orientation. JSDoc blocks are explicitly NOT what "comment
    noise" means. Still excluded: what the code already says,
    references to current task / fix / callers, decorative
    banners, filler.
- **`kit/web-conventions.md`** — language re-anchored on **JSX +
  JSDoc** (not TypeScript). File extensions stay `.jsx` / `.js`;
  type discipline is carried via JSDoc annotations and validated by
  a `tsconfig.json` with `checkJs: true, strict: true, noEmit: true,
  allowJs: true` for IDE-only type checking. TypeScript itself is a
  per-project opt-in. Updated samples: `App.jsx` and `main.jsx` use
  the explicit `getElementById`-throws-if-null pattern; `App.jsx`
  has `@returns {JSX.Element}` JSDoc; architecture-layer table
  describes the JSDoc-on-JS expectations per layer.

#### Follow the pattern (don't recreate the wheel)

- **`kit/craft-rules.md`** — new section as the second section in
  the file (after "Build it right the first time", before "Modular
  by default"):
  - **Look for the pattern first.** Before adding a feature, scan
    how similar features are done elsewhere; if a precedent exists,
    follow it.
  - **Follow even if you'd have done it differently.** Disagreeing
    is fine; *silently forking* is not. If a pattern is wrong,
    migrate everywhere — don't let divergence rot.
  - **No pattern? Set the precedent deliberately** and document the
    decision in `CLAUDE.md`.
  - **Cascade of fallbacks.** Match the file → match the codebase →
    fall back to kit conventions (`web-conventions.md`,
    `ios-conventions.md`) when no project-local pattern exists.
- **`kit/craft-rules.md`** — "When in doubt" trimmed to one bullet
  ("Ask before guessing"). The "Match the file you're editing"
  bullet moved up into "Follow the pattern" as part of the cascade
  of fallbacks.

---

## v0.9.1 — 2026-05-02

### Catalogue applies to conversational asks too

The structured-outputs catalogue's scope was implicitly
"skill deliverables only" — `task-rules.md` invokes a skill,
the skill renders catalogue. Free-form chat asks like
*"what's the status?"* or *"what's deployed?"* fell back to
prose because they didn't go through `/status` or `/release`.

That carve was wrong. The right line is **structured ask →
structured response, open-ended dialogue → prose**, regardless
of whether a skill is invoked. A direct chat ask of the same
type gets the same catalogue template the skill would produce.

#### Changed

- **`kit/output-rules.md`** — restructured the "What this file
  governs" / "What this file does NOT govern" sections:
  - **What governs:** output TYPES (status, deployment, audit,
    backlog, decision, alert, etc.) — applies whether the
    output comes from a skill or from a direct chat ask.
  - **New section: "Conversational (in-chat) use is included"**
    with a 10-row table mapping common chat asks to catalogue
    entries (e.g. *"what's the status?"* → §2 inline; *"any
    issues?"* → §6 or §26; *"how does X compare to Y?"* → §24).
  - **What does NOT govern:** narrowed to genuinely
    open-ended dialogue (mid-task narration, free-form Q&A
    about HOW something works, brainstorming, multi-turn
    clarification, one-line affirmations).
  - **Closing rule:** "When uncertain, default to prose. A
    wrong catalogue use is heavier than a missed one."

No skill changes — wired skills (/status, /release, /audit)
still pin their specific § entries. The shift only affects
free-form chat responses where no skill was invoked.

---

## v0.9.0 — 2026-05-02

### Modes — integrated and shipping

The `feat/modes` branch (originally drafted against a parked
v0.6.0 slot that was reserved during v0.7.0 release but never
claimed) integrated into the kit, plus a new third mode
(`project-manager`) added on top. Adds a new tier alongside
skills and primitives: **modes** — prose drives that prime
Claude's appetite for the work at hand, distinct from
skill-routing or permission-gating.

#### Added — modes tier

- **`kit/modes/`** — directory mirror, synced via `/sync` like
  `kit/skills/`. Each `*.md` is a mode definition.
  - `kit/modes/README.md` — concept doc + voice rules.
  - `kit/modes/task.md` — drive prose for task mode (clear
    backlog, pull batches, count tasks closed).
  - `kit/modes/cleanup.md` — drive prose for cleanup mode
    (improve in place, push back on new features, time-only
    counter).
  - `kit/modes/project-manager.md` (NEW on this branch) — drive
    prose for project-manager mode. Walk the backlog phase by
    phase, push every stub through `/task` Op 3's full recon
    flow, surface phase-level shape questions, log the session
    to `docs/refinement/<date>.md`. Counts stubs refined
    (delta of files containing `STATUS: STUB`).
- **`kit/skills/mode/SKILL.md`** — `/mode` skill. Activate,
  switch, end, or report current mode + cross-activation stats.
  Extended on this branch to detect the new
  `stubs_remaining_count` unit type for project-manager mode.
- **`MANIFEST.json`** — new `kit.files` entry: `kit/modes/` →
  `.claude/modes/` (directory-mirror).
- **`bootstrap/CLAUDE.md.template`** — adds `@.claude/mode.md`
  to the auto-loaded primitives section. The `@`-import is a
  no-op when no mode is active (file absent), so projects that
  never use modes pay nothing.
- **`bin/init`** — new mirror loop for `kit/modes/*.md`. Plus
  scaffold for `docs/refinement/` (project-manager mode's
  durable session log directory).
- **`MANIFEST.json`** scaffold list — adds `docs/refinement/`.
- **`README.md`** — adds modes tree, a "Universal — drive"
  section in the skills catalog with `/mode`, and entries for
  `.claude/modes/`, `.claude/mode.md`, `.claude/mode-stats.md`
  in the existing-project install table.

#### How modes work

- Mode = a *drive* (priming Claude's appetite), not a permission
  filter or skill router. Universal rules from `task-rules.md`
  (verification gate, gated files, never auto-commit) always win
  inside any mode.
- Activation writes `.claude/mode.md` (small frontmatter +
  `@`-import of the chosen mode definition). `CLAUDE.md`
  `@`-imports `.claude/mode.md`, so the active drive prose loads
  on every session start.
- Switching between modes finalizes the prior mode's deltas to
  `.claude/mode-stats.md` before activating the new one.
- `/mode normal` is the off-switch — removes `.claude/mode.md`;
  the file's absence is the "no mode" signal.

#### Integration notes

- `feat/modes`'s original v0.6.0 CHANGELOG entry was dropped —
  that version slot was reserved during v0.7.0 release and never
  claimed. Modes ship under whatever version this branch lands
  as (likely v0.9.0).
- Smart-merge: 7 of 9 files merged cleanly; CHANGELOG and
  MANIFEST resolved by hand (kept v0.8.0 baseline + grafted in
  modes additions).
- All 4 mode files (`kit/modes/*.md`, `kit/skills/mode/SKILL.md`)
  integrated verbatim from `feat/modes`.

---

## v0.8.0 — 2026-05-01

A self-discipline release. Five interlocking issues raised against
v0.7.0, all addressed:

1. **No self-audit** — nothing enforced the platform-prefix
   convention. iOS rules were drifting into universal files. Now
   there's a linter.
2. **`task-rules.md` was a kitchen sink** — four concerns in one
   ~700-line file. Split into focused, separately-loadable files.
3. **No CHANGELOG delta on sync** — projects upgrading kit versions
   had to `git log --oneline` to see what changed. `/sync` now
   surfaces the delta as a §23 timeline.
4. **No kit-vs-project overlap detection** — when the kit ships
   content that overlaps with project-elaborated files, /sync now
   flags it and offers four reconcile paths.
5. **Hardcoded vocabulary** — `patch / minor / major` semver
   semantics, "batch", "tag and bag", etc. were universal across
   the kit. iOS build-number constraints distort them in practice.
   Now there's a configurable vocabulary layer with project
   overrides.

### Added

#### Kit linter (`bin/lint` + `/lint-kit` skill)

- **`bin/lint`** (~490 LOC, pure bash + awk, no Python). Greps
  every universal kit file (any `kit/*.md` without a platform
  prefix, plus `kit/skills/<name>/SKILL.md` where `<name>` lacks
  a platform prefix, plus `bootstrap/*.template`) for
  platform-specific keywords:
  - **iOS:** `xcodebuild`, `xcrun`, `altool`, `fastlane`, `AVKit`,
    `SwiftUI`, `UIKit`, `SwiftData`, `Combine`, `.xcodeproj`,
    `.xcworkspace`, `Package.swift`, `Podfile`, `Realm`,
    `Kingfisher`, `Cocoapods`, `TestFlight`
  - **Android:** `gradle`, `build.gradle`, `Jetpack Compose`,
    `Kotlin`, `Room`, `Hilt`, `Coroutines`, `CameraX`, `Coil`,
    `AndroidX`
  - **Web:** `package.json`, `npm`, `yarn`, `pnpm`, `react`,
    `vue`, `next`, `svelte`, `nuxt`, `vite`, `webpack`, `tailwind`
  - **Python:** `pyproject.toml`, `requirements.txt`, `pip`,
    `poetry`, `flask`, `fastapi`, `django`, `pandas`, `numpy`,
    `pytest`
  - **Go / Ruby:** `go.mod`, `go.sum`, `gin`, `Gemfile`, `rails`,
    etc.

  Output is rendered in §6 Severity audit format (per
  `kit/output-styles.md`). Severity tiering:
  - **HIGH** — keyword in a non-cross-platform context (e.g.
    `xcodebuild test` as a literal command).
  - **MEDIUM** — likely platform-specific reference but ambiguous.
  - **LOW** — keyword appears alongside cross-platform peers
    (e.g. a list mentioning iOS, Android, web). Suppressed by
    default; `VERBOSE=1` to show.

  Exit code: non-zero on any HIGH findings (CI-friendly).

- **`kit/skills/lint-kit/SKILL.md`** — wraps `bin/lint`. `/lint-kit`
  bare runs the lint and renders output. `/lint-kit fix` walks
  HIGH findings and offers per-finding moves to the right
  platform file (with consent).

  Pins §6 Severity audit as the catalogue entry.

- **First-run drift fixed:** four HIGH findings caught in the
  initial run, all fixed:
  - `kit/task-template.md` — replaced `npm run build clean` with
    "the project's build command (per CLAUDE.md / `/build`)".
  - `kit/skills/update-docs/SKILL.md` — three `package.json`
    references generalized to "the project's package manifest"
    with examples across platforms.
  - `kit/skills/task/SKILL.md` — AVPlayer/AVKit example in the
    external-recon section rephrased to be platform-neutral
    (per-platform examples now live in `<platform>-task-rules.md`).

  Three MEDIUM findings retained as intentional cross-platform
  references (`Realm` in `/schema-check`'s "iOS / Android Realm
  or Core Data models" line; `vite.config.ts` and `package.json`
  in templates and skill copy that legitimately cite the project's
  manifest).

#### Vocabulary layer

- **`kit/vocabulary.md`** (~270 lines) — canonical kit term
  definitions. Sections:
  - **Versioning** — `Patch` / `Minor` / `Major` with iOS
    `CFBundleVersion` monotonic constraint surfaced as a known
    override case.
  - **Tasks** — `Batch` / `Tag and bag` (extracted canonically
    from `task-rules.md`).
  - **Lifecycle states** — `Backlog` / `Active` / `Done`.
  - **Stub vs. spec** — task spec maturity levels.
  - **Phase** — first-class organizational unit.
  - **Verification gate** — the headless test contract.
  - **Gated file** — files needing explicit modification consent.
  - **Hotfix** — emergency patch path.
  - **Closing report** — mandatory PR-opens completion artifact.

  Each section ends with an "Override in
  `.claude/vocabulary-overrides.md`" pointer.

- **`bootstrap/vocabulary.md.template`** (~120 lines) — project
  override seed. Bootstrap-only, `skip-if-exists`. Lands at
  `.claude/vocabulary-overrides.md` (different filename to avoid
  collision with the kit-managed defaults file). Includes the iOS
  build-number worked example.

- **`kit/task-rules.md`** — old inline `## Vocabulary` section
  removed; replaced with a top-of-file pointer block (parallel to
  "Platform extensions" and "Output styles") pointing at the new
  vocabulary files.

- **`bootstrap/CLAUDE.md.template`** — one-line reference to
  `.claude/vocabulary-overrides.md` added near the auto-loaded
  primitives block.

#### `/sync` — CHANGELOG delta + overlap reconcile

- **Capability A — CHANGELOG delta surfacing.** When the project's
  pinned SHA differs from kit HEAD, /sync now parses
  `CHANGELOG.md` and renders a §23 Activity timeline of every
  release between the pin and HEAD. Headline + version + date
  per entry. Reserved-version markers (e.g. parked v0.6.0)
  rendered with a special glyph.

  When a release between pin and HEAD has structural / breaking
  signals (e.g. v0.7.0's `/audit` 3-bucket → 2-section change),
  emits a §25 WARNING alert above the timeline pointing at the
  CHANGELOG section.

- **Capability B — Overlap detection + reconcile.** Two
  heuristics fire before installing kit files:
  - **Filename topic match** — project `.claude/<name>.md`
    shares a 5+ char substring (excluding stop-words) with a
    kit file's basename.
  - **Bold-claim phrase overlap** — kit file's `**...**`
    phrases overlap >30% (and ≥3 phrases) with an existing
    project file.

  For every flagged pair, /sync renders a §25 INFO alert + four
  reconcile options:
  1. **Keep project version** — record as override; kit version
     installed at `.claude/.kit-shadow/<name>` for comparison.
  2. **Replace project version with kit** — backup to
     `.claude/_archive/<name>.<YYYY-MM-DD>` first.
  3. **Merge** — render diff, defer for manual reconciliation.
  4. **Delete project version** — backup first.

  Backup discipline is non-negotiable: any deletion or
  replacement first writes the original to `.claude/_archive/`.
  Per Rule 4 (protect main like prod) and Rule 2 (no
  unauthorized destructive ops).

  Schema addition documented in /sync's SKILL.md: optional
  `shadows` array in `foundation.json` for tracking kit-version
  comparisons under Option 1 overrides. Lazily written; the
  bootstrap template stays minimal.

### Changed

#### Split `kit/task-rules.md` into focused files

The kitchen sink is gone. `task-rules.md` (was ~800 lines) keeps
the always-applicable execution core (Scope, Schema, Gated files,
Branch + PR rules, Verification gates, Honest reporting, State
machine, Closing report, Audit log, Phase structure, Adding
tasks, Postmortem, Final review). Three new files split out:

- **`kit/git-flow-rules.md`** (~115 lines) — the five git flow
  rules added in v0.7.0. Read before any task touching branches,
  merges, or deploys.
- **`kit/release-rules.md`** (~190 lines) — production deploy
  tagging format, version-bump heuristic, hotfix path,
  dependency hygiene. Read when shipping or auditing deps.
- **`kit/batch-handoff.md`** (~75 lines) — the multi-task
  integration flow, post-handoff standby state, and the
  merge-to-main confirmation gate. Read when wrapping a phase /
  batch.

`task-rules.md` retains a top-of-file pointer block for each
(parallel to existing "Platform extensions" / "Output styles"
notes). Readers load only what's relevant to the work at hand.

The split is move-and-rename — no content rewriting. Diffable
section-by-section.

#### `MANIFEST.json` — version bump + new sync entries

- Version `0.7.0` → `0.8.0`.
- Four new kit-file sync entries: `git-flow-rules.md`,
  `release-rules.md`, `batch-handoff.md`, `vocabulary.md`.
- One new bootstrap entry: `vocabulary.md.template` →
  `.claude/vocabulary-overrides.md` (skip-if-exists).
- `bin/init`'s `kit/*.md` glob (added in v0.5.0) picks up the
  three new top-level kit files automatically — no init script
  edit needed.

### Notes

- **The vocabulary layer is opt-in for projects to use.** Existing
  projects that sync to v0.8.0 get the new files installed, but
  nothing breaks if they don't fill in `.claude/vocabulary-overrides.md`.
  Skills fall back to kit defaults silently.
- **The split is non-breaking but visible.** Every project that
  syncs to v0.8.0 will see three new files appear in `.claude/`.
  Existing references to "task-rules.md" sections that moved (git
  flow, release, batch handoff) need to be re-pointed to the new
  files. The `/sync` CHANGELOG delta surfaces this on upgrade.
- **The linter is information, not a gate (yet).** `bin/lint`
  exits non-zero on HIGH findings, which makes it CI-suitable, but
  no CI is wired up. Run manually for now.
- **Three MEDIUM lint findings remain** as intentional
  cross-platform references (Realm in /schema-check, vite.config
  in bookmarks template, package.json in /run skill). Not drift
  — documentation features. Documented in the lint output for
  future triage.

---

## v0.7.0 — 2026-05-01

A foundational release. Five interlocking pieces:

1. **Structured outputs catalogue + selection rules** — a shared
   design language for kit deliverables (status reports, deploy
   reports, audits, etc.), with 3 high-leverage skills wired as
   proof-of-concept.
2. **Live HTML dashboard** — opt-in browser-rendered companion
   that visualizes kit state in real time, with environment-aware
   start (auto-opens browser locally; prints SSH tunnel command on
   remote; points at platform port-forwarding for cloud editors).
3. **Git flow safety rules** — five non-negotiable rules in
   `task-rules.md` that protect `main` from unauthorized merges,
   require version-tagging on every deploy, and route all
   releases through `/release`.
4. **`/prototype` rewrite** — replaced the rapid-R&D 4-step loop
   with a mini task manager scoped to `tasks/proto/<slug>/`, fully
   isolated from main backlog/roadmap.
5. **`/task` Operation 3 refinement** — added internal +
   external reconnaissance steps before drafting full specs.
   The task-builder→task-developer interface gets thorough
   research up front so implementation runs without re-asking
   questions.

### Added

#### Structured outputs

- **`kit/output-styles.md`** — catalogue of 34 visual templates
  (hero cards, dashboards, roadmaps, deployment reports, severity
  audits, kanban boards, etc.) with consistent glyph vocabulary
  (`● ◐ ○ ✓ ✗ ▲ ▼ ═ ▌ ★ ▶`) and semantic color palette. Designed
  for monospace + ANSI color, with a "two encodings beat one"
  principle so output stays readable when color is stripped.
- **`kit/output-rules.md`** — selection / composition / discipline
  layer. Defines what counts as a "structured output" (status,
  deploy, audit, backlog, etc.) vs. conversational reply; maps
  each kit scenario to a catalogue §; sets composition rules;
  pins glyph and color semantics; states rendering constraints
  (monospace + code fences); documents fallback behavior when
  no entry fits.

#### Live HTML dashboard (opt-in)

- **`kit/dashboard/`** — opt-in, NOT installed by `bin/init`,
  NOT synced by default. Single-file Python server + single-file
  HTML page. Zero runtime deps beyond Python 3.9+ stdlib.
  - **`dashboard.py`** (~410 LOC) — server + state gatherer +
    environment detection. Subcommands: `start [--port]
    [--no-open]`, `stop`, `status`, `refresh`. Auto-detects
    local / SSH / Codespaces / Gitpod / dev container and tailors
    output. Locally auto-opens the browser; on SSH prints a
    ready-to-paste `ssh -L PORT:localhost:PORT user@host` tunnel
    command; on cloud editors points at the platform's port
    forwarding UI.
  - **`index.html`** (~700 LOC) — vanilla JS, inline CSS, no
    build. Dark theme. Polls `/state.json` every 3s.
  - **`README.md`** — opt-in install + architecture + environment
    matrix.
  - **`.gitignore`** — runtime artifacts (`state.json`,
    `.dashboard.pid`, `.dashboard.log`, `__pycache__/`).
- **`kit/skills/dashboard/SKILL.md`** — `/dashboard start | stop
  | status | refresh | restart`. Detects installation; surfaces
  opt-in step if missing. §25 Alert variants for status messages.

  **Dashboard panels (single "kit" view):**

  | Panel | Source | Catalogue § |
  |---|---|---|
  | Production | `git describe --tags`, deploy frequency strip | §2 + §28 |
  | Git state | branch, dirty/clean, ahead/behind, worktrees | §2 + §17 |
  | Activity | `tasks/AUDIT.md` (or `CHANGELOG.md` fallback) | §23 |
  | Open PRs | `gh pr list` (graceful degrade) | tabular |
  | In flight | `tasks/active/*.md` | tabular |
  | Inbox | `.claude/inbox/*` | tabular |
  | Backlog | `tasks/ROADMAP.md` phases | §3 / §4 |
  | Recent commits | `git log -10 origin/main` | §16 |
  | Anything off | derived warnings (stale PR, dirty main) | §25 |

  Bound to `127.0.0.1` only — never LAN-exposed. SSH tunnel is
  the only way in for remote setups.

### Changed

#### `kit/task-rules.md` — Git flow discipline (5 new rules)

New top-level section between "Vocabulary" and "Scope discipline."
Five non-negotiable rules:

1. **Always branch.** Every change starts on a new branch. Never
   edit code on `main` directly. Naming table for `task/`,
   `chore/`, `hotfix/`, `feat/`, `proto/`, `integration/` prefixes.
2. **Never merge to `main` without explicit user confirmation.**
   No skill auto-merges. No agent runs `git push origin main`
   without a confirm in chat.
3. **Tag every deploy ("tag and bag").** Every deploy from `main`
   is annotated-tagged with a semver version. No exceptions.
4. **Protect `main` like prod.** Never force-push to `main`. Any
   action touching `main` (merge, rebase, push, force) is
   user-confirmed.
5. **Deploys route through `/release`.** Never run deploy
   commands directly bypassing the skill. The skill is the gate
   that enforces pre-flight, version, deploy, tag, audit.

Plus an "Output styles" reference paragraph at the top of
`task-rules.md` (parallel to "Platform extensions"), pointing
to `output-rules.md` and `output-styles.md`.

#### `/prototype` — full rewrite

Replaced the rapid-R&D 4-step loop (gather → plan → do → present)
with a mini task manager scoped to `tasks/proto/<slug>/`. The
prototype is its own complete bubble:

- Branch `proto/<slug>` (off `main` by default).
- Directory `tasks/proto/<slug>/{PHASES.md, ROADMAP.md, backlog/,
  active/, done/}` mirroring the kit's task structure but kept
  totally isolated.
- Brief at `docs/proto/<slug>.md`.

Subcommands: `start <slug>`, `resume <slug>`, `add <title>`,
`spec <id>`, `move <id> active|done`, `status`, `list`,
`graduate`, `shelve`, `drop`. Graduation moves prototype tasks
into main `tasks/` (explicit user action only). Per the new
git-flow Rule 2, no path in `/prototype` ever auto-merges to
`main`.

#### `/task` Operation 3 — major refinement (the spec-drafting flow)

Added two reconnaissance phases before drafting:

- **Internal recon** — read `CLAUDE.md`, the stub, referenced
  files, grep / glob for existing patterns matching the task's
  domain, identify likely-touched files. Every claim in "Files
  expected to change" must be grounded in code actually read.
- **External recon** — fetch current official documentation for
  the frameworks involved. LLM training cutoffs lag the real
  state of frameworks; the spec must feed accurate, current
  context to whoever implements. Concrete doc-source examples
  per stack:
  - iOS / macOS — `developer.apple.com/documentation/<framework>/<symbol>`
  - Android — `developer.android.com/{jetpack,reference}/...`
  - React / Vue / Next — `react.dev`, `vuejs.org`, `nextjs.org` refs
  - Flask / FastAPI / Django — official framework docs
  - Plus generic guidance for any stack.
  Use `WebFetch`, targeted to the specific symbols this task
  touches.
- **Synthesize a recon report** — show the user what you found
  (existing patterns, integration points, current docs say,
  open questions) **before drafting the spec**. The user can
  correct your read of the territory.

Then sharpened requirements drilling (concrete observable
behavior, named edge cases, MUST-NOT-change constraints,
specific test scenarios), per-file rationale (WHAT changes
WHERE and WHY for every file), and the spec draft itself.

A new behavior-contract bullet — *"Don't draft from memory"* —
makes the rule explicit: framework code goes through WebFetch,
not LLM memory.

#### `/spec-phase` — inherits refined Op 3

Step 3 now delegates to the full `/task` Operation 3 recon flow
(internal + external + synthesize + drill + draft). Surfaces
the cost upfront when phases are large: *"7 stubs × ~10–20 min
recon each = an hour or two. Spec all 7 or pick a subset?"*

#### `/task` Operation 3 — Step 3.8 user-context check (added)

After drafting the spec, before showing for sign-off, the skill
now scans for **judgment calls only the user can make** —
business / product decisions, UX preferences, equally-valid
technical paths, real-world edge cases, outside-the-codebase
constraints. Surfaces them as explicit questions before
finalizing, so the implementing developer doesn't have to
re-ask later. *"No user-context questions"* is a valid answer
when the spec is fully grounded in code + docs.

Old Step 3.8 (show / sign-off / write) renumbered to Step 3.9.

#### `/wrangle` — dependency inventory (new area #13)

Phase 1 now produces `docs/wrangle/13-dependencies.md` — every
external library, SDK, package, and third-party service the
project uses, parsed from every manifest in the repo
(`package.json`, `Package.swift`, `Podfile.lock`,
`requirements.txt`, `pyproject.toml`, `build.gradle*`,
`Gemfile.lock`, `go.mod`, `Cargo.lock`, etc.). Three sections:
libraries (vendored code), third-party services (runtime
integrations), dev/build/CI tools. Each row carries the
official doc URL.

This file becomes the **starting list** for `/task` Operation
3's external reconnaissance — when speccing a task that
touches Realm or Kingfisher or AVKit, /task knows where to
WebFetch from without re-discovering.

`.claude/context/project-map.md` tech stack section now also
includes per-entry doc URLs and links to the full inventory.

#### `/audit` — external libraries section (added to Part 1)

Audit reports now include an "External libraries used in this
slice" table — every external library / SDK / service used in
the audited code, with version + purpose + doc URL. Per-slice
scope (not the whole project — that's `/wrangle`'s job).

#### `/skills/new-skill/SKILL.md`

Skeleton requires future skills to pin a catalogue §-entry from
the `output-rules.md` selection table.

#### `MANIFEST.json`

- Version bumped 0.5.0 → 0.6.0.
- Registers `output-rules.md` and `output-styles.md` for sync.
  `bin/init`'s `kit/*.md` glob (added in v0.5.0) picks them up
  automatically — no init script edit needed.

### Wired skills (catalogue proof-of-concept)

- **`/status`** — pins §2 Live status dashboard (project state
  row) + §23 Activity timeline (AUDIT log). Markdown tables
  retained for commits and PRs (legitimate tabular data). §25
  Alert variants for the "anything off" section. Section emoji
  (🚀 🌿 📦 🔀 🛠 🗺 📜 ⚠️) dropped from headings — the
  catalogue's typographic glyphs (`● ◐ ○ ◆`) carry the visual
  weight inside catalogue blocks.
- **`/release`** — pins §5 Deployment report for the closing
  artifact, §2 Live dashboard for the pre-flight check, §25
  Alert variants for failure conditions at any step. The prior
  closing-report markdown table replaced by the catalogue's
  two-column key/value rows below the deployment box.
- **`/audit`** — pins §6 Severity audit for the Findings
  section. **Structural change worth flagging:** the prior 3
  buckets (✅ working / ⚠️ shaky / 🚧 gaps) collapse into 2
  sections — "What's working" (praise, plain bullets) and
  "Findings" (§6 severity tiers: CRITICAL / HIGH / MEDIUM /
  LOW). Severity calibrates honesty better than category.

Remaining ~30 skills wire to the catalogue in a future release.

### Notes

- **Retroactive tags.** v0.3.0, v0.4.0, v0.5.0 are now
  annotated-tagged retroactively on their respective merge
  commits — closing the audit-log drift surfaced by the
  `/status` simulation. Tag history matches release history
  going forward, per Rule 3.
- **Aesthetic shift in 3 wired skills.** Output from `/status`,
  `/release`, `/audit` now looks distinctly different —
  denser, more terminal-app in feel. Other skills follow in a
  future release.
- **Dashboard is opt-in.** Not in `MANIFEST.json` default sync.
  Users copy `kit/dashboard/` into `.claude/dashboard/` when
  they want it. The `/dashboard` skill itself ships universally
  (just markdown) and surfaces the install step on first use.
- **Backwards compatible.** Skills not yet wired to the
  catalogue continue rendering in their prior style — nothing
  breaks.

---

## v0.5.0 — 2026-05-01

Bundles four post-v0.4.0 merges that shipped without a version bump
(`/wrangle`, the 10-skill batch, `/lessons`+`/retro`, the primitive
layer). The kit goes from 21 to 36 universal skills + 1 platform skill,
and gains a new "primitives" tier of bootstrap templates. Also
reconciles the README skills table, which had drifted since v0.3.0
(missing `/spec-phase`, `/prototype`, `/mvp` even at v0.4.0).

### Added

#### Skills — read & assess
- **`/wrangle`** — two-phase: read-only audit producing durable refs
  under `docs/wrangle/` plus a Claude-targeted `.claude/context/project-map.md`,
  followed by a consent-gated cleanup plan. For inheriting an unfamiliar
  codebase.
- **`/blast-radius`** — pre-mortem a destructive change. Scans direct
  references, indirect references, tests, docs, deploys, external
  surfaces; saves a confidence-tagged report to `docs/blast-radius/`.
- **`/scope-check`** — counter to estimate optimism. Measures actual
  file/test/consumer surface area of a planned change vs the user's
  stated size. Saves to `docs/scope/`.
- **`/glossary`** — generate or sync `docs/glossary.md` from README,
  CLAUDE.md, schema files, and prevalent code identifiers.
- **`/export-project`** — single beautifully-formatted markdown export
  summarizing identity, stack, architecture, data model, current
  phase, in-flight work. Saves to `docs/exports/`.

#### Skills — capture & reflect
- **`/handoff`** — snapshot in-flight context. Writes to
  `docs/handoff/<date>.md` AND a tight ~15-line summary at
  `.claude/welcome.md` (the file Claude reads on session start).
- **`/lessons`** — per-task introspective sub-agent. Extracts durable
  learnings, writes to `docs/notes/<date>-<slug>.md`, appends a
  one-liner to `docs/notes/INDEX.md`. CLAUDE.md @-imports INDEX.md so
  prior notes load on every session start.
- **`/retro`** — longitudinal retrospective over a date window
  (default 2w). Synthesizes across `docs/notes/`, `tasks/done/`,
  `docs/decisions/`, `docs/postmortems/`, `docs/regrets/`,
  `docs/audits/`, and the git log. Pairs with `/loop` for cadence.
- **`/regret`** — architectural hindsight on a *choice*, distinct
  from `/postmortem` (incident-focused). Saves to `docs/regrets/`.
- **`/codify`** — capture a rule that emerged in conversation into
  project `CLAUDE.md` or kit `task-rules.md` (via `/contribute` PR).
  Confirms wording and scope before applying.

#### Skills — coordination
- **`/inbox`** — multi-dev messaging plus personal scratchpad.
  Identity from `git config user.name`. Recipients pick up messages
  on their next `git pull` + `/inbox`. Lower bar than `/task`,
  higher coordination value than a private TODO.
- **`/brainstorm`** — open or resume a tradeoff session at
  `.claude/tradeoffs/<topic>.md`. Living markdown that accumulates
  ideas, options, pros/cons, dated session logs. When a brainstorm
  converges, routes to `/decision` for the durable record.

#### Skills — kit-level meta
- **`/new-skill`** — scaffold a new skill with the kit's canonical
  shape (frontmatter triggers, behavior contract, output structure,
  what-NOT-to-do, when-NOT-to-use, "done" definition).
- **`/contribute`** — package a local edit to a kit-managed file
  into a PR back to claude-kit. Detects drift, classifies portable
  vs project-specific, drafts PR title + body. Closes the kit ↔
  project loop.
- **`/rule-promote`** — find rules that have crystallized in two or
  more projects' `CLAUDE.md` files; propose them for graduation to
  kit-level `task-rules.md`. Routes through `/contribute` for the
  PR.

#### Bootstrap templates — the primitive layer
Five small files that change how the project feels without bloating
the skill catalog. All `skip-if-exists` (user owns them after init).

- **`pact.md`** — personal working-relationship contract with Claude.
  Distinct from CLAUDE.md (project facts vs personal contract).
  Portable across repos.
- **`welcome.md`** — first-thing-on-session-start file. Auto-updated
  by `/handoff`.
- **`wont-do.md`** — anti-feature list. Closed conversations the
  project has decided against.
- **`playlists.md`** — curated skill chains for routine moments
  (morning ritual, end-of-day, weekly, pre-release).
- **`bookmarks.md`** — curated path:line treasure map for fast
  orientation.

#### Scaffold dirs
Init now scaffolds the durable-output destinations every new skill
writes to: `docs/notes/`, `docs/audits/`, `docs/handoff/`,
`docs/regrets/`, `docs/retros/`, `docs/blast-radius/`, `docs/scope/`,
`docs/exports/`, `docs/proto/`, `docs/mvp/`, `.claude/tradeoffs/`,
`.claude/inbox/`.

### Changed

- **`/audit`** — now persists each report to
  `docs/audits/<date>-<slug>.md` so audits accumulate as durable
  project history future sessions can reference (rather than living
  only in chat).
- **`/wrangle`** Phase 1 — additionally writes
  `.claude/context/project-map.md` (tight Claude-targeted index into
  `docs/wrangle/`) and offers, with consent, to draft `CLAUDE.md`
  from audit findings when missing or stub. Future Claude sessions
  land cold with project context already loaded.
- **`/handoff`** — also rewrites `.claude/welcome.md` (~15 lines) on
  every run. Makes the "auto-updated on handoff" promise real.
- **`bootstrap/CLAUDE.md.template`** — added an "Auto-loaded
  primitives" section with `@`-imports for `welcome.md`, `pact.md`,
  `bookmarks.md`, `wont-do.md`, and `docs/notes/INDEX.md`. Fresh
  projects load the primitive layer on every session by default.
- **`MANIFEST.json`** version `0.4.0` → `0.5.0`. Bootstrap entries
  added for the 5 primitive templates; scaffold list expanded for
  the new docs/ subdirs and `.claude/{tradeoffs,inbox}/`.

- **`bin/init`** — three classes of drift fixed:
  - **Kit `.md` files now iterated** (`for f in kit/*.md`) instead
    of hardcoded. Picks up `task-rules.md`, `task-template.md`,
    `ios-task-rules.md`, `web-task-rules.md`, `ios-conventions.md`,
    and any future `<platform>-*.md` the kit ships. Fixes a
    v0.2.0-era bug where the platform extension files were
    declared in MANIFEST but never installed by init.
  - **Primitive templates copied** (`pact.md`, `welcome.md`,
    `wont-do.md`, `playlists.md`, `bookmarks.md`). Fixes a v0.5.0
    gap where the primitive layer was added to MANIFEST in commit
    `507d057` but the init script wasn't updated.
  - **Scaffold dirs extended** to all 17 declared in MANIFEST
    (was 5). Adds the 10 skill-output dirs from v0.5.0
    (`docs/notes/`, `docs/audits/`, `docs/handoff/`, `docs/regrets/`,
    `docs/retros/`, `docs/blast-radius/`, `docs/scope/`,
    `docs/exports/`, `.claude/tradeoffs/`, `.claude/inbox/`) plus
    the 2 from v0.4.0 (`docs/proto/`, `docs/mvp/`).

  Existing projects were unaffected by the prior gaps — kit-managed
  files already existed or are user-owned via `skip-if-exists`. The
  script remains intentionally simple: pure `cp + mkdir`, no
  `MANIFEST.json` parsing, no network. Bootstrap templates and
  scaffold dirs are still hardcoded (additions require a script
  edit); only the kit `.md` files self-maintain via the glob loop.

### Did not change

- `kit/task-rules.md`, `kit/ios-task-rules.md`, `kit/web-task-rules.md`,
  `kit/ios-conventions.md`, `kit/task-template.md`. Untouched.
- Bootstrap `CLAUDE.md.template` apart from the auto-loaded
  primitives section. `PHASES.md`, `ROADMAP.md`, `AUDIT.md`,
  `foundation.json` templates are unchanged.

### Counts

| | v0.4.0 | v0.5.0 |
|---|---|---|
| Universal skills | 21 | 36 |
| Platform skills | 1 | 1 |
| Bootstrap templates | 5 | 10 |
| Scaffold dirs (declared in MANIFEST) | 7 | 17 |
| Scaffold dirs (actually installed by `bin/init`) | 5 | 17 |

---

## v0.4.0 — 2026-04-30

### Added

- **`kit/skills/prototype/`** — new skill for rapid R&D mode.
  Isolates the work into a `proto/<slug>` branch off the user's
  current branch, ignores ROADMAP / PHASES / backlog entirely,
  and runs a four-step loop: gather → plan → do (one task if
  possible) → present for review. Speed-optimized: no tests by
  default, light code review, reuse over new code, no new
  dependencies without naming the alternative. Always leaves a
  `docs/proto/<slug>.md` doc behind so the throwaway has a
  paper trail even if shelved. Surfaces the
  speed-over-discipline tradeoff at session start so the user
  enters with eyes open. Pairs with `/task` (graduate path
  when a prototype proves out).
- **`kit/skills/mvp/`** — new skill for product-level MVP
  scoping. Slow, deliberate planning mode for greenfield apps
  or major features. Five-step flow: gather (product, user,
  problem, shippable / marketable definition, constraints) →
  define MVP boundary (in / deferred / anti-features) → phase
  the work → bootstrap the full planning bundle (`docs/mvp/<slug>.md`,
  populated `tasks/ROADMAP.md` and `tasks/PHASES.md`, stub
  task files in `tasks/backlog/`, optional `CLAUDE.md` /
  rule-update proposals) → iterate or close. Sits above
  `/plan` (which assumes phases exist) and `/spec-phase`
  (which assumes stubs exist). Push-back built in for
  vague users, padded scope, or "shippable = doesn't crash."
- **Scaffold dirs**: `docs/proto/` and `docs/mvp/` added to
  `MANIFEST.json` so existing projects pick them up via
  `/sync` and new projects get them at init.

### Changed

- `MANIFEST.json` version `0.3.0` → `0.4.0`. No structural
  changes — the `kit.files` directory-mirror on `kit/skills/`
  picks up both new skills automatically; only the scaffold
  list grew.

### Did not change

- Bootstrap files. CLAUDE.md / PHASES.md / ROADMAP.md /
  AUDIT.md templates are unaffected.
- `bin/init`. New skills come along with the existing
  `kit/skills/` mirror.
- Existing skills. `/prototype` and `/mvp` are additive and
  don't modify any sibling skill's behavior.

---

## v0.3.0 — 2026-04-28

### Added

- **`kit/skills/spec-phase/`** — new skill for phase-scoped batch
  prep. Walks every stub in a named phase, expands each into a
  full spec via the same template `/task` Operation 3 uses, then
  proposes a working order with dependency analysis and a
  release strategy. Companion to `/task` (single-task scope) and
  `/plan` (phase-shaping scope). Surfaces the "speccing too far
  ahead" tradeoff at session start so the user enters with eyes
  open — invoking this is consciously trading JIT-spec-
  flexibility for batch coherence.
- **Vocabulary section** in `kit/task-rules.md`. Two operational
  terms now have hard, unambiguous definitions:
  - **batch** = a phase of tasks (not "any group of PRs," not
    "a sprint")
  - **tag and bag** = the full release pipeline on whatever's
    ready right now (merge → build → deploy → annotated tag →
    push tag → AUDIT entry)
  Inserted between the platform-extensions note and "Scope
  discipline" so the rest of the doc and the skills can lean on
  the terms without ambiguity.

### Changed

- `MANIFEST.json` version `0.2.0` → `0.3.0`. No structural
  changes — `kit.files` already mirrors `kit/skills/` as a
  directory, so the new skill is picked up by `/sync`
  automatically.

### Did not change

- Bootstrap files. CLAUDE.md / PHASES.md / ROADMAP.md / AUDIT.md
  templates are unaffected.
- `bin/init`. New skills come along with the existing
  `kit/skills/` mirror.

### Origin

Both additions originated in vsi-web during a release session,
got dogfooded on Phase 3 batch prep, then upstreamed here. The
project-specific version of the skill had a few VSI-specific
illustrations baked in (e.g., a `TASK-018a/b/c` example);
genericized for the kit.

---

## v0.2.0 — 2026-04-28

### Added

- **Filename-prefix platform-scoping convention.** `ios-*`, `web-*`,
  `python-*`, `android-*` prefix files extend the universal kit with
  platform-specific rules. The prefix is a discovery hint, not a gate
  — every project pulls everything; each work session reads the
  prefix files relevant to the work at hand. Multi-platform projects
  (iOS + Python backend, web + native, monorepos) work without
  install-time flags. Documented in `README.md` and at the top of
  `kit/task-rules.md`.
- `kit/ios-task-rules.md` — iOS platform extensions: verification
  gate (xcodebuild), iOS-specific protected files, Realm schema
  migration rule (when applicable), Apple build-number monotonic
  constraint, code-signing assumptions, common iOS gotchas.
- `kit/ios-conventions.md` — generic iOS architectural reference for
  any iOS project (app entry points, config file inventory,
  versioning, dep managers, SwiftUI state ownership patterns,
  Realm/Firebase usage, testing, Apple-specific gotchas).
- `kit/skills/ios-release/SKILL.md` — iOS-specific release
  orchestrator: archive → export → validate → upload to App Store
  Connect via `xcodebuild` + `xcrun altool`. Production deploys are
  user-confirmed every time.
- `kit/web-task-rules.md` — placeholder, mirrors ios-task-rules
  structure. Will populate when first real web project (e.g.
  vsi-web) integrates with the kit.
- Universal `/release` skill now detects platform and proposes
  delegation to `<platform>-release` when a matching skill exists.
  Detection rules: explicit `## Platform` declaration in `CLAUDE.md`
  wins; otherwise inferred from manifest files (`*.xcodeproj` →
  iOS, `pyproject.toml` → python, etc.).
- `bootstrap/CLAUDE.md.template` — new `## Platform` section so
  fresh projects declare their platform and the right
  `<platform>-*.md` files apply.
- `bin/init` next-steps output now mentions platform declaration.

### Changed

- `MANIFEST.json` version `0.1.0` → `0.2.0`. Added
  `naming_convention` block with examples and rationale. New file
  entries for the iOS prefix files and the web placeholder.
- `kit/task-rules.md` — added "Platform extensions" paragraph at
  the top so every Claude session is aware of the prefix convention
  on first read.
- `README.md` — updated tree showing prefix examples; new
  "Platform-prefix naming convention" section; skills table split
  into Universal vs Platform-specific.

### Did not change

- `bin/init` already copied everything in `kit/`, so no
  `--platform` flag was needed. Left the discovery logic alone.
- `/sync` skill — same reason. Kit's existing sync policy mirrors
  every kit/ file; the new prefix files are pulled correctly.
- `bootstrap/` templates other than `CLAUDE.md.template` —
  `PHASES.md`, `ROADMAP.md`, `AUDIT.md`, `foundation.json` are
  universal already.

---

## v0.1.0 — 2026-04-28

Initial release.

- 18 universal skills: `/audit`, `/backlog`, `/build`, `/decision`,
  `/onboard`, `/plan`, `/postmortem`, `/release`, `/review`,
  `/roadmap`, `/run`, `/schema-check`, `/skills`, `/status`,
  `/stuck`, `/sync`, `/task`, `/update-docs`.
- Generic `kit/task-rules.md` (project-specific commands referenced
  via `CLAUDE.md`).
- `kit/task-template.md` — task-spec template.
- `bootstrap/` templates: `CLAUDE.md`, `PHASES.md`, `ROADMAP.md`,
  `AUDIT.md`, `foundation.json`.
- `bin/init` — bootstrap script (copies kit files into target's
  `.claude/`, scaffolds `tasks/{backlog,active,done}` and
  `docs/{decisions,postmortems}`).
- `MANIFEST.json` — file-level sync policy (`directory-mirror`,
  `file-replace`, `skip-if-exists`, `init-only-with-sha`).
- `README.md` — onboarding doc with greenfield + existing-project
  instructions, iteration patterns, design principles.
