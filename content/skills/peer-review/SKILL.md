---
name: peer-review
description: Peer-review a submitted PR end-to-end and act on the verdict — read the diff, check against the project's task/craft/test rules, decide accept or reject, then post the review and, if accepting, merge the PR — or, with `--verdict-only`, approve and leave the merge to the person or the project's integrator. The skill takes action; the verdict is not just a written opinion. Triggered when the user wants a PR reviewed and resolved — e.g. "/peer-review #142", "review and merge PR 88 if it's good", "look at this PR and act on it", "/peer-review https://github.com/.../pull/N".
---

# /peer-review — review and act on a PR

Reads a submitted PR, judges it against the project's rules, and
**takes the action the verdict implies** — approve + merge if
accepting, request-changes with specific comments if rejecting.
This skill is one of the documented user-invoked carve-outs to
git-flow Rule 2 ("no skill auto-merges to `main`"): the user's
invocation of `/peer-review` is the static authorization for the
skill to merge an accepted PR. See `git-flow-rules.md` Rule 2.

Per CLAUDE.md ethos: calibrated honesty. The verdict is grounded
in the diff and the project's rules, with the reasoning visible.
"Looks good" is not a review. "I checked X, Y, Z; X passes, Y
passes, Z fails because <reason>" is.

## Behavior contract

- **Invocation is consent.** The user's `/peer-review` invocation
  is the merge authorization for an accepted PR. The skill does
  not ask "Should I merge?" — that's the question the user
  already answered by typing the skill name. See
  `git-flow-rules.md` Rule 2 carve-out.
- **`--verdict-only` withdraws that consent.** `/peer-review <N>
  --verdict-only` does everything an accept does up to and including
  the approval — trunk synced in, the task passed inside the PR, CI
  green on that head — and stops before `gh pr merge`. The merge then
  belongs to whoever this project says merges: the person, or an
  integrator (`galt land <repo>#<N>` in a galt fleet). This is the mode
  the `ship-task` flow's review step runs, because its merge step is
  a separate, person-approved gate. A reject is unchanged.
- **The verdict is binary and concrete.** Every review ends in
  *accept* or *reject*. No "looks good with some concerns" — if
  there are concerns that don't block, name them in the approval;
  if they block, reject. Wishy-washy reviews train wishy-washy
  PRs.
- **Reject is the safer call when uncertain.** A wrong accept
  ships broken code. A wrong reject is a round trip. Bias toward
  reject when the diff fails a real check or when the project's
  rules are ambiguous.
- **Ground the verdict in the project's rules.** The review uses
  `task-rules.md` + `code-task-rules.md`, `craft-rules.md`,
  `test-rules.md`, and `git-flow-rules.md` as the checklist. Plus
  the project's own `CLAUDE.md`. A review that disagrees with the
  Element's contract but doesn't cite which rule is being broken is
  not a review — it's an opinion.
- **Stop at hard gates.** Same gates as the autonomous skills
  (per `autonomy-rules.md`): a locked contract the PR touches, a
  gated file the PR modifies without authorization, a destructive
  change. Stop and surface; do not approve or reject. The PR
  needs human judgment for these.
- **The verdict is not yours to form.** You resolve and fetch the
  PR, you run the project's own checks, and you hand the diff to a
  context-isolated `auditor` subagent that never saw the change
  being written. Its findings decide accept/reject. This exists
  because in an autonomous org the PR is usually authored by the
  same model instance that would otherwise review it, and a reader
  that already holds the author's reasoning is not a second
  reader. See "Process" below.
- **Merge mechanism.** On accept — and only once the auditor has
  returned with no CRITICAL, the PR contains the latest trunk
  (`land.sh fresh`), **and** `peer-review.sh checks <N>` has
  exited 0 at the moment of merging — `gh pr review --approve`
  first, then `gh pr merge --squash --delete-branch`. The CI gate is
  this skill's own, not branch protection's: a repo without branch
  protection must not merge over a red, still-running, or absent
  build. Squash because a single
  PR == single logical change == single commit on `main`. If branch
  protection refuses the merge (required checks failing, required
  reviews short), leave the review approved and report — do not use
  `--admin` or force the merge.
  **Never approve before the auditor returns.** Approving and then
  pasting the findings into the body is not a gate; it is a
  decoration, and it is the exact failure this contract exists to
  prevent.
- **Reject mechanism.** `gh pr review --request-changes` with a
  body that names each blocking issue, the file and line, the
  rule it violates (`task-rules.md` §X / `craft-rules.md` §Y /
  inline reason), and the smallest concrete fix. Reject comments
  that are vague ("seems off here") are worse than no review.

## What gets checked

The review is not exhaustive — it is *focused on the blocking
shape* of the diff. Run these in order, stop at the first
disqualifier:

1. **Scope sanity.** Does the PR title + body claim what the diff
   actually does? Scope creep ("added X" but diff also reworks
   Y) is a reject unless the body names Y. Does the body carry a
   complete merge manifest (`.claude/skills/auto-merge/pr-manifest.sh
   check --pr <N>`)? A missing or incomplete one is a non-blocking
   note: the merger then has nothing telling it the method or what
   follows the merge.
2. **Gated files.** Does the diff touch any file the project
   marks as gated (per `code-task-rules.md` §9 or
   `CLAUDE.md`)? If yes and the PR body doesn't acknowledge it,
   reject — gated files need explicit authorization.
3. **Tests.** Does the diff include tests for the new behavior?
   For non-trivial code changes, missing tests is a reject (per
   `test-rules.md`). For pure doc / config / spec PRs, tests are
   not required.
4. **Quality bars.** Per `craft-rules.md`: no dead code, no
   commented-out blocks, no debug prints, no obvious lints. Run
   the project's lint/build/test commands (from `CLAUDE.md`) and
   require green.
5. **Git hygiene.** Per `git-flow-rules.md`: branch named per
   convention, commits scoped, no force-push history rewrites,
   no merge-conflict markers, no `WIP` cruft in the final commit.
6. **Spec match.** If the PR references a `TASK-NNN`, does the
   diff satisfy the spec's acceptance criteria? Open the spec;
   confirm. If criteria aren't met, reject with the unmet items
   named.

A PR that passes all six → accept. A PR that fails any → reject
with the specific failure named. A PR the skill cannot judge (an
ambiguity in the rules, a domain call the kit can't make) → stop
at a hard gate and ask the user.

## Process

Restored in v0.51.0. v0.48.0 (`72f1149`) deleted this section, and with it the
only instruction that fetched the PR from the remote — after which "read the
diff" was satisfied, in the authoring session, by memory of having written it.

1. **Read the contracts.** `task-rules.md`, `code-task-rules.md`,
   `craft-rules.md`, `test-rules.md`, `git-flow-rules.md`,
   `autonomy-rules.md` (for the hard-gate list), and the project's
   `CLAUDE.md`.

2. **Resolve the PR target.** Accept `#NNN`, `NNN`, a GitHub URL,
   or "the open PR on this branch" (`gh pr view --json number`).

3. **Fetch the artifact from the remote. Do not skip this even if
   you believe you know what is in the PR** — especially then.

   ```bash
   .claude/skills/peer-review/peer-review.sh scope <N>
   ```

   It runs `gh pr view <N> --json
   files,title,body,headRefName,baseRefName,author,statusCheckRollup`
   and writes the full `gh pr diff <N>` to a temp file, returning
   its path. The diff on disk — not your recollection — is the
   subject of the review.

4. **Run the project's own checks** (check 4 below): lint, build,
   test. This is the one check that already had an oracle outside
   the model, and its output becomes evidence for step 5 rather
   than something the reviewer re-runs.

5. **Delegate the judgment.** Spawn the `auditor` subagent with
   `subagent_type: "auditor"`, `--lens code`, pre-merge mode:

   - Pass **the diff file path** from step 3, the scope lines, and
     the check output from step 4.
   - Pass the PR title and body **only as a labeled claim to
     test** — "the author asserts X; verify against the diff" —
     never as context. Under `/mission` the same family wrote that
     body.
   - Let the **script's** file list define scope. Never narrate
     which files matter; that is the author's framing leaking into
     the reviewer's window.

6. **Apply the verdict.** The auditor returns severity-tagged
   findings, not an accept/reject.

   - **Any CRITICAL → reject.** Not negotiable, and not a question
     to the user: "invocation is consent" forbids asking, not
     stopping (`git-flow-rules.md` Rule 2).
   - **HIGH → does not block.** The auditor defines HIGH as "action
     this batch" — a backlog horizon, not a merge verdict. Name
     each one in the approval body as a non-blocking concern.
     Blocking on HIGH across many repos produces chronic false
     rejects on pre-existing debt a diff merely brushes, and a
     mandatory step that cries wolf is the step that gets disabled.
   - **A hard gate (locked contract, gated file, destructive
     change) still stops the run** — neither accept nor reject.

7. **Gate on CI, then take the action.** Immediately before acting
   on an accept, re-read CI from the remote — the rollup `scope`
   read may be minutes stale:

   ```bash
   .claude/skills/peer-review/peer-review.sh checks <N>
   ```

   Exit 0 (`pass`) is the only state that may merge. The others
   are fail-closed:
   - **4 — failing** → reject, naming each failing check as a
     blocking issue. A red build is a real check failing.
   - **5 — pending** → take no action on the PR. Report which
     checks are still running; the review is re-run once they
     finish. Never approve a PR whose build has not finished.
   - **6 — no checks reported** → nothing outside this session
     verified the PR. Post the auditor's findings as a comment
     (`gh pr review <N> --comment`), do not approve or merge, and
     report that the merge is the user's call.

   - **Accept** (auditor clean, checks `pass`) → first **make sure the
     PR contains the latest trunk**, then **pass the task inside the
     PR**, then merge. Keep the `head_sha=` line `checks` printed with its
     pass (`<sha>`, the commit those checks ran on) and gate on freshness:

     ```bash
     bash .claude/skills/land/land.sh fresh --sha <sha> --pr <N>
     ```

     Exit 0 → fresh. Exit 5 → behind: bring the trunk in below, within
     the same push as the done-gate pass when there is one.
     The trunk changes only through a merged
     PR, so a `task pass` made after the merge has nowhere to land — that
     is how merged work piled up in `review/`. If the PR carries a task
     (`TASK-NNN:` title) and that task is in `tasks/review/` on the PR
     branch:
     1. `gh pr checkout <N>`; if behind, `bash .claude/skills/land/land.sh
        sync` (merges the trunk into the PR branch; never a rebase or a
        force); append the task's `## Completion report`
        from this review's evidence (step 4's check output with counts,
        the CI checks that passed, the auditor's clean verdict, the PR
        number); `.claude/bin/check-tasks --fix`;
     2. `.claude/bin/task pass TASK-NNN --by <actor> --note "PR #<N>:
        <evidence>"`; commit `TASK-NNN: pass the done-gate`; push once
        (the trunk merge, if any, goes up with it);
     3. `peer-review.sh checks <N> --wait 900` — the push restarted CI.
        `pass` → continue, and its `head_sha=` becomes `<sha>`; failing →
        the review becomes a reject; still pending → HELD, report, and
        re-run later.

     Behind with no pass to commit → `bash .claude/skills/land/land.sh
     sync-pr --branch <head-branch>` (`head=` from `scope`), then the
     same `checks <N> --wait 900`: one wait covers the synced trunk and
     the pass. A `sync` or `sync-pr` exit 5 (conflict with the trunk) or
     7 (push refused) → HELD: do not approve or merge, report the exit
     and its message, never retry blindly.

     The trunk may have moved during that wait (doc landings merge to
     it all the time), so check freshness once more, right before
     approving:

     ```bash
     bash .claude/skills/land/land.sh fresh --sha <sha> --pr <N>
     ```

     Exit 5 → `land.sh sync-pr --branch <head-branch>` and the same
     `checks <N> --wait 900` again (at most twice more; still behind
     after that → HELD, report it). Only a fresh `<sha>` merges.

     Then `gh pr review <N> --approve --body "<...>"`. With
     `--verdict-only`, stop here: report the approved head `<sha>` and
     who merges next, and skip steps 8 and 9 (`/release-add` and
     `/reconcile` pick the merge up once it happens). Otherwise merge
     with the method the PR's merge manifest names, pinned to the head
     CI just passed on:

     ```bash
     method="$(bash .claude/skills/auto-merge/pr-manifest.sh get method --pr <N> 2>/dev/null || echo squash)"
     gh pr merge <N> --"$method" --delete-branch --match-head-commit <sha>
     ```

     With no valid manifest, merge with `--squash`, and name the missing
     manifest in the report as a non-blocking note. `<sha>` is the
     `head_sha=` printed when checks passed — never a fresh read of `headRefOid`,
     which would pin whatever was pushed after them. `--match-head-commit`
     makes GitHub refuse the merge if anything was pushed after the
     checks were read. The task reaches `completed/` in the same merge
     that ships its code.
   - **Reject** → `gh pr review <N> --request-changes --body
     "<numbered blocking issues, each with file:line and the rule>"`.
     A reject hands the PR back to the authoring agent, which is
     what an autonomous org wants — not to a human. If the PR's
     task is in `tasks/review/`, send it back too:
     `.claude/bin/task reject TASK-NNN --note "<first blocking issue>"`
     (`code-task-rules.md` §2).

8. **Track the merge in `RELEASES.md`** (accept path only), per
   `release-add/SKILL.md`. Idempotent; re-runs are no-ops.
   `/release-add` lands `tasks/RELEASES.md` itself through `land.sh
   docs`, so nothing is left dirty after the merge; carry its landing
   line into the report.
   A PR with no task, or whose task was not in `review/` on its branch,
   merges without a ledger move — say so in the report; `/reconcile`
   picks it up.

9. **Say what happens after the merge** (accept path only). Read
   `pr-manifest.sh get on_merge --pr <N>` and put it in the report as
   the next action: `hold` means nothing runs; `deploy:<env>` names the
   deploy command; `release:<v>` means run `/release`. `/peer-review`
   does not carry it out. When `/auto-merge` invoked this review, it
   does (`auto-merge.sh after <N> --execute`); otherwise it is the
   user's.

10. **Render the review report** — template below. It records
   `review_mode: delegated-subagent` and the PR number, so a review
   that was skipped is visible afterwards.

**What this does and does not buy.** The reviewer runs in a separate
context window and cannot write, so it is decorrelated from the
author's reasoning and cannot quietly fix a defect then bless it.
It is the *same model*, in the same session, under the same
credentials — so this is **decorrelated error, not an independent
party**. Do not write anything on the PR implying a second person
or second party reviewed it.

If `/release-add` reports that the task is not in `tasks/completed/`, keep that as a **non-blocking note** in the review report — the work merged, the task just has not passed its done-gate yet, and `/release-add` will pass it (`.claude/bin/task pass`) itself next time it is run with git evidence. (The old degradation for "no 🚧 Next entry" is gone: that condition was the pre-v0.48.0 tracker being broken on install, not a real state. See CHANGELOG v0.48.0.)

## Output structure — the review report

One chat message at the end. Shape:

```markdown
# 🔍 Peer review — PR #<N>: <title>

> **Verdict.** <ACCEPT — merged | ACCEPT — approval posted, merge blocked by branch protection | REJECT — changes requested | HELD — checks pending | HELD — could not bring in the trunk (exit N) | HELD — no checks reported, merge is the user's call>
> **CI.** <`checks_state` from `peer-review.sh checks` — pass | fail: <names> | pending: <names> | none>
> **Decision.** <one sentence — the single most important reason>

## Checks

| # | Check | Result | Note |
|---|---|---|---|
| 1 | Scope sanity | ✓ / ✗ | <one-line> |
| 2 | Gated files | ✓ / ✗ | <one-line> |
| 3 | Tests | ✓ / ✗ / N/A | <one-line> |
| 4 | Quality bars | ✓ / ✗ | <one-line — lint/build/test command + result> |
| 5 | Git hygiene | ✓ / ✗ | <one-line> |
| 6 | Spec match | ✓ / ✗ / N/A | <one-line — TASK-NNN match if applicable> |

## What I did

- Posted review: <accept | request-changes> with body covering <rules>.
- Merge: <squashed / merged / rebased and deleted branch | blocked by <reason> | not done — `--verdict-only`, approved at `<sha>`, merge is <the person's | the integrator's> | N/A — rejected>.
- After merge (manifest `on_merge`): <hold | deploy:<env> — <command> | release:<v> — run /release | no manifest>.
- `RELEASES.md` (`/release-add`): <Landed: PR #N merged | Not landed: exit N — <message> | already tracked | N/A>.

## Hard gates hit *(if any)*

<Each gate that stopped the run, what it needs from the user. Omit if none.>

- 🔒 <gate> — <what the user must do>
```

## When NOT to use this skill

- **You want a review without action** → run the checks manually,
  or ask Claude to comment without invoking `/peer-review`. This
  skill takes action; that's the contract. (`--verdict-only` still
  acts — it approves or rejects and passes the task — it only leaves
  the merge to someone else.)
- **The PR is yours and you want a self-check before pushing** →
  use `/code-review` or `/security-review`. Self-review is a
  different skill from peer-review-with-merge-authority.
- **The PR is a release-tagging or deploy action** → `/release`
  is the gate for that. `/peer-review` is for normal feature /
  fix / refactor PRs.
- **The branch protection requires multiple human approvals** →
  this skill posts *one* approval. If the project's rules require
  more, the PR will sit until the additional humans approve. The
  skill's report names this explicitly.

## What "done" looks like

Either: a merged PR, the branch deleted, and a green-verdict
review report in chat. Or, with `--verdict-only`: an approved PR,
the task passed inside it, CI green on the approved head, and a
report naming who merges next. Or: a PR with `request-changes` posted, a
numbered list of blocking issues, and a red-verdict report in
chat. Either way: one report, one action, no ambiguity.
