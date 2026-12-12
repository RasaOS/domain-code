---
id: TASK-079
type: change
created: 2026-12-11
created_by: claude
updated: 2026-12-11
---
# TASK-079: code-task-rules names where a task's current authority lives: docs/wrangle/14-dependencies.md, then official docs

## Acceptance criteria

## Notes

`task/expanding-a-task.md` Step 6 ("Read the current authority") says which
authority a task turns on, and how to reach it, "lives in
`.claude/<domain>-task-rules.md`, never here". `content/code-task-rules.md`
says nothing about it today, so an engineering task's expansion has no
pointer to current framework docs.

`/wrangle` (TASK-078) writes `docs/wrangle/14-dependencies.md`: every
dependency with its version and official doc URL. One short section in
`code-task-rules.md` naming that file as the first stop, falling back to
the vendor's official docs when it is absent or stale, would make the
reconnaissance real instead of recalled. `expanding-a-task.md` is vendored
and stays untouched.
