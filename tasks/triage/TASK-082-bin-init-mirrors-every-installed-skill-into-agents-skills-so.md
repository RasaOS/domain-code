---
id: TASK-082
type: change
created: 2026-12-12
created_by: claude
updated: 2026-12-12
---
# TASK-082: bin/init mirrors every installed skill into .agents/skills, so Codex and other agents see them (rasa.core SA-036 SC-005)

## Acceptance criteria

## Notes

`rasa check` in a project with this Element installed: "79 skill(s) exist only
in .claude/skills, so Codex and other agents can't see them (installed by an
Element whose installer predates rasa.core 0.2)". rasa.core's reference
installer (`bin/init`, SA-036) mirrors `.claude/skills/` into `.agents/skills/`
and moves the lock and identity under `.rasa/`. Either adopt core's reference
installer here or add the mirror step; the first is a migration (lockfile and
identity move) and should be planned as one.
