---
id: TASK-081
type: defect
created: 2026-12-12
created_by: claude
updated: 2026-12-12
---
# TASK-081: bin/init overwrites rasa.core's codify, sync and whoami in .claude/skills but not .agents/skills, so the two copies drift

## Acceptance criteria

## Notes

Reproduced in TASK-080's end-to-end test: `bin/init --with-core <core>` then
`.rasa/bin/rasa check` warns "skill 'codify' / 'sync' / 'whoami' differs
between .agents/skills and .claude/skills". rasa.core installs its copies to
both; this Element's `bin/init` then replaces the `.claude/skills/` copy only.
Needs an ownership decision — which Element owns each of the three — before
any code: likely this Element's `/sync` and `/whoami` supersede core's for a
domain project, and `/codify` should be one skill, not two.
