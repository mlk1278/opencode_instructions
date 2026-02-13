---
description: 'Ship a story end-to-end: implement, test, review, commit, done. Auto-discovers next ready-for-dev story or ships a specific story by key.'
---

Ship story $ARGUMENTS end-to-end: implement → test → review → commit → done.

**Usage:**
- `/ship-story` - Auto-picks next `ready-for-dev` story from any epic
- `/ship-story fe2-7-customer-notes-ui` - Ships specific story

**Epic-local paths**: Story is resolved from `planning_artifacts/sprints/{active_sprint}/epic-{epic}/` and status is tracked in `status.yaml` within that folder.

CRITICAL: You must load and follow the workflow definition exactly.

WORKFLOW INSTRUCTIONS:
1. LOAD the workflow file from _bmad/bmm/workflows/4-implementation/ship-story/workflow.yaml
2. READ its entire contents
3. FOLLOW every step precisely as specified
4. DO NOT skip or modify any steps

WORKFLOW FILE: _bmad/bmm/workflows/4-implementation/ship-story/workflow.yaml
