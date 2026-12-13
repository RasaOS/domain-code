---
name: ship-task
description: Take one change from audit to a lower-environment deploy in order — audit, plan, develop, build, test, open the PR, review, merge, deploy — with evidence at every step and a person's approval before merge. Run it for any code change that should go through the full gate — "/flow ship-task", "ship this task", "take this from audit to deploy", "run the full dev flow".
---

# ship-task flow

The domain-code development flow: the same order galt crews enforce for a
software request (understand/audit → plan → develop → test → review →
deploy), written as data. Complete means the change is merged to trunk and,
unless skipped, running in a lower environment. Production is `/release`,
not this flow.

## Steps

### 1. audit
- skill: /audit
- needs: none
- done when: the area the change touches is audited and the report is written
- evidence: required

Evidence is the audit report's path. Scope the audit to what the change
touches, not the whole codebase.

### 2. plan
- skill: /task
- done when: the task is filed with an agreed approach and started
- evidence: required

Evidence is the task id. The approach is agreed with the user, informed by
the audit's findings.

### 3. develop
- done when: the change is implemented on the task's branch
- evidence: required

By hand, or `/auto-develop` when the user hands the implementation decisions
over. Evidence is the branch and last commit.

### 4. build
- skill: /build
- done when: a successful build record exists for the branch HEAD
- evidence: required

### 5. test
- skill: /test
- done when: the gate suite passes against that build
- evidence: required

Evidence is the test run record's path.

### 6. pr
- skill: /open-pr
- done when: the pull request is open in review shape
- evidence: required

### 7. review
- skill: /peer-review
- done when: the review verdict is accept and a person approved the merge
- evidence: required
- approval: person

`/peer-review` merges on accept. Get the person's approval of the verdict
before letting it merge; close this step with `--approved-by <name>`.

### 8. merge
- done when: the PR is merged to trunk
- evidence: required

Evidence is the merge commit SHA.

### 9. deploy
- skill: /deploy
- done when: deployed to a lower environment (dev or staging) and smoke-checked
- evidence: required
- optional: true

Skip with a reason when the change doesn't deploy (docs, tooling).
