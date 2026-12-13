---
name: ship-task
description: Take one change from the ask to a lower-environment deploy in order — understand, audit, plan, spec, develop, build, test, open the PR, review, merge, deploy — with evidence at every step, merged only by a person or the project's integrator, never by the agent on its own say-so. The same order a galt crew runs for a software request. Run it for any code change that should go through the full gate — "/flow ship-task", "ship this task", "take this from audit to deploy", "run the full dev flow".
---

# ship-task flow

The domain-code development flow, written as data. It is galt's `software`
crew flow — understand → audit → plan → spec → develop → test → review →
deploy, the same eight stages in the same order, with the same rule that
nothing is built before the audit and the plan are on the record — plus the
two steps this Element makes explicit: a recorded **build** and an open
**pr**. Complete means the change is merged to trunk and, unless skipped,
running in a lower environment. Production is `/release`, not this flow.

In a galt crew the lead runs this flow beside the board, one run per request:
`rasa flow start ship-task r<n>-<slug>`. Each step below says which crew
stage closes it (`.claude/crew/leads/code.md` has the whole map).

**Who merges.** Never the agent alone. A solo project: the person approves
and `/peer-review` merges, or the person merges. A project with an
integrator (a galt fleet): `galt land <repo>#<n>` hands the PR over and the
integrator merges. Either way the merge step closes on the merge record,
with `--approved-by` set to the person that record names.

## Steps

### 1. understand
- needs: none
- done when: the ask is restated in one or two sentences, prior art is checked (tasks/, docs/audits/, open PRs) and every question only the person can answer has been asked once and answered
- evidence: required

Evidence is the restatement and the answers, or the existing task / PR that
already covers the ask (then abandon the run with that reason). File the
work now if nothing covers it: `.claude/bin/task new --type <type> "<title>"`.
Crew: closes with `request understood R<n>`.

### 2. audit
- skill: /audit
- done when: the area the change touches is audited and the report is written
- evidence: required

Evidence is the audit report's path. Scope it to what the change touches,
not the whole codebase; `.claude/context/project-map.md` and `docs/wrangle/`
are the starting map. Crew: the auditor's `files/R<n>-audit.md`.

### 3. plan
- skill: /plan
- done when: an approach is agreed with the person, informed by the audit, and the task is graduated into a phase
- evidence: required

Evidence is the task id, its phase and the approach in one line. Crew:
closes with `request planned R<n>` (answers to every adversary objection).

### 4. spec
- skill: /task
- done when: the task is expanded — acceptance criteria, the files expected to change, and the check that proves each criterion — and started
- evidence: required

`/task` Expand, then `.claude/bin/task start <id>`. Evidence is the task's
path in `tasks/active/`. Crew: the develop and test items exist, each with
its files and its check in `--detail`.

### 5. develop
- needs: spec
- done when: the change is implemented on the task's branch, with the test that fails without it
- evidence: required

By hand, or `/auto-develop` when the person hands the implementation
decisions over. Follow the conventions in `project-map.md`. Evidence is the
branch and the last commit. Crew: every develop item is done.

### 6. build
- skill: /build
- done when: a successful build record exists for the branch HEAD
- evidence: required

Skip with `--override` only when the project has no build pipeline yet
(`build/pipeline-config.toml` absent) and say so; evidence is then the
project's build command and its result line.

### 7. test
- skill: /test
- done when: the gate suite passes against that build, unfiltered
- evidence: required

Evidence is the test run record's path, or — without a pipeline — the
done-gate's test command with its pass count. Crew: every test item is done.

### 8. pr
- skill: /open-pr
- done when: the pull request is open in review shape and the task is submitted to review
- evidence: required

Evidence is the PR number. Crew: the lead pushes the crew branch and opens
the PR from the worktree.

### 9. review
- skill: /peer-review
- done when: the review verdict is accept, posted on the PR, with the done-gate evidence in the task
- evidence: required

Run `/peer-review <n> --verdict-only`: the verdict and the done-gate pass go
on the PR and nothing is merged — merging is the next step's, and its own
approval. Evidence is the review's URL. Crew: every review item is done.

### 10. merge
- needs: review
- done when: the PR is merged to trunk by the person or the project's integrator
- evidence: required
- approval: person

Hand it over — the person (solo), or `galt land <repo>#<n>` (integrator) —
and wait for the merge. Evidence is the merge commit SHA. Close with
`--approved-by` set to the merger `gh pr view <n> --json mergedBy` names:
the merge record is the approval. Never merge it yourself, and never fill
`--approved-by` before the record exists.

### 11. deploy
- skill: /deploy
- needs: merge
- done when: deployed to a lower environment (dev or staging) and smoke-checked
- evidence: required
- optional: true

Solo: `/deploy`. With an integrator: `galt land <repo>#<n> --deploy lower`
carries the deploy with the landing; evidence is the landing record's
deploy line. Skip with a reason when the change doesn't deploy (docs,
tooling).
