---
description: 'Create story files for an epic from the epics definition.'
---

Create stories for epic: $ARGUMENTS

Reads story definitions from `planning_artifacts/sprints/{active_sprint}/epics.md` and creates story files in the epic folder (e.g., `epic-fe2/fe2-1-*.md`).

Use the create-story workflow at `_bmad/bmm/workflows/4-implementation/create-story/workflow.yaml`.

**CRITICAL**: Create stories ONE AT A TIME, sequentially. Do NOT spawn subagents or parallelize. Complete each story file fully before starting the next.

**Epic-local paths**: Stories are written to `planning_artifacts/sprints/{active_sprint}/epic-{epic}/` and status is tracked in `status.yaml` within that folder.
