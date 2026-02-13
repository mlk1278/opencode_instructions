---
description: 'Initialize a new sprint with the proper folder layout under planning_artifacts/sprints/.'
---

Initialize a new sprint with the proper folder layout.

**Usage:** `/init-sprint {sprint-name}` (e.g., `/init-sprint primary` or `/init-sprint q2-features`)

## What This Command Does

1. **Creates sprint folder structure:**
   ```
   planning_artifacts/
   ├── shared/                          # Created if missing
   │   ├── prd-base.md
   │   ├── architecture.md
   │   └── ux-design-specification.md
   └── sprints/{sprint-name}/
       ├── epics.md
       └── epic-{id}/
           └── status.yaml
   ```

2. **Prompts for required documents** (if missing):
   - PRD (product requirements)
   - Architecture document
   - UX specification (optional)
   - Epic definitions

3. **Creates epic folders** with `status.yaml` for each epic defined

## Steps

<steps>
1. Set `{{sprint_name}}` = "$ARGUMENTS" (default: "primary" if not provided)
2. Set `{{sprint_root}}` = `planning_artifacts/sprints/{{sprint_name}}`
3. Set `{{shared_root}}` = `planning_artifacts/shared`

4. **Check shared documents:**
   <check if="{{shared_root}}/prd-base.md does NOT exist">
     <ask>I need a PRD to set up the sprint. Options:
       1. Provide path to existing PRD file
       2. Run `/bmad-bmm-create-prd` to create one
       3. Create a placeholder (you'll fill it in later)
     </ask>
     <action>Copy/create PRD at {{shared_root}}/prd-base.md</action>
   </check>

   <check if="{{shared_root}}/architecture.md does NOT exist">
     <ask>I need an architecture doc. Options:
       1. Provide path to existing architecture file
       2. Run `/bmad-bmm-create-architecture` to create one
       3. Create a placeholder (you'll fill it in later)
     </ask>
     <action>Copy/create architecture at {{shared_root}}/architecture.md</action>
   </check>

   <check if="{{shared_root}}/ux-design-specification.md does NOT exist">
     <ask>UX specification (optional). Options:
       1. Provide path to existing UX spec
       2. Skip (no UX spec needed)
       3. Create a placeholder
     </ask>
   </check>

5. **Create sprint folder:**
   ```bash
   mkdir -p {{sprint_root}}
   ```

6. **Check for epics definition:**
   <check if="{{sprint_root}}/epics.md does NOT exist">
     <ask>I need epic definitions. Options:
       1. Provide path to existing epics file
       2. Run `/bmad-bmm-create-epics-and-stories` to create from PRD
       3. Create a placeholder template
     </ask>
     <action>Copy/create epics at {{sprint_root}}/epics.md</action>
   </check>

7. **Parse epics and create folders:**
   <action>Read {{sprint_root}}/epics.md</action>
   <action>Extract epic IDs (e.g., fe1, fe2, fe3, bugs)</action>
   <for-each epic in extracted_epics>
     <action>Create folder: {{sprint_root}}/epic-{{epic}}/</action>
     <action>Create status.yaml with epic metadata and empty stories list</action>
   </for-each>

8. **Update config if needed:**
   <check if="_bmad/bmm/config.yaml missing sprint_root">
     <action>Add sprint_root, active_sprint, shared_artifacts to config</action>
   </check>

9. **Output summary:**
   ```
   Sprint initialized: {{sprint_name}}

   Created:
   - {{sprint_root}}/
   - {{sprint_root}}/epics.md
   - {{sprint_root}}/epic-{id}/status.yaml (for each epic)

   Shared docs at: {{shared_root}}/

   Next steps:
   1. Review/update epics.md with your epic definitions
   2. Run `/make-stories {epic}` to create story files
   3. Run `/ship-story` to start shipping
   ```
</steps>

## status.yaml Template

```yaml
# Epic {epic_id}: {epic_name}
epic: {epic_id}
name: {epic_name}
status: backlog
depends_on: []
stories: {}
```
