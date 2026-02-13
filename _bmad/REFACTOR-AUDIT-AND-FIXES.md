# BMAD Refactor Audit: Dead References & Implementation Fixes

**Audit Date:** 2026-02-13
**Scope:** All 120+ files under `_bmad/`
**Method:** Parallel subagent scan of every file, cross-referenced against actual filesystem

---

## SUMMARY

| Severity | Count | Description |
|----------|-------|-------------|
| CRITICAL | 3 | Broken references that will cause workflow failures |
| HIGH | 4 | Missing registrations or incorrect variable names |
| MODERATE | 4 | References to non-existent optional resources |
| LOW | 3 | Cosmetic / placeholder gaps |

---

## CRITICAL ISSUES

### C1. `step-11-complete.md` references should be `step-12-complete.md`

The create-prd workflow has 12 steps (01 through 12), with `step-12-complete.md` as the final step. Two files incorrectly reference `step-11-complete` as the completion marker.

**Affected files:**
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-01-init.md:74`
  - Text: `If the document exists and has frontmatter with stepsCompleted BUT step-11-complete is NOT in the list`
  - **Fix:** Change `step-11-complete` to `step-12-complete`
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-01b-continue.md:88`
  - Text: `If stepsCompleted array contains "step-11-complete.md":`
  - **Fix:** Change `step-11-complete.md` to `step-12-complete.md`

**Impact:** PRD continuation/resume logic will never detect a completed workflow, causing it to re-run steps on an already-complete PRD.

---

### C2. `product_knowledge` variable doesn't exist in config - should be `project_knowledge`

Config defines `project_knowledge` (line 10 of `bmm/config.yaml`), but multiple step files reference `{product_knowledge}` which will never resolve.

**Config value:** `project_knowledge: "{project-root}/docs"` (config.yaml:10)

**Affected files (all in document discovery sections):**
- `_bmad/bmm/workflows/1-analysis/create-product-brief/steps/step-01-init.md:90,98`
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-01-init.md:92,100`
- `_bmad/bmm/workflows/2-plan-workflows/create-ux-design/steps/step-01-init.md:60,68`
- `_bmad/bmm/workflows/3-solutioning/create-architecture/steps/step-01-init.md:60,70`

**Fix:** Replace `{product_knowledge}` with `{project_knowledge}` in all affected files, OR add `product_knowledge` as an alias in config.yaml.

**Impact:** Document discovery sections in 4 workflows will fail to search the `docs/` folder via this variable, potentially missing relevant input documents.

---

### C3. `checkImplementationReadinessWorkflow` variable unresolved in step-12-complete.md

The variable `{checkImplementationReadinessWorkflow}` is used in `step-12-complete.md:74` but is never defined in the workflow's frontmatter or loaded from config.

**Affected file:** `_bmad/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-12-complete.md:74`

**Fix:** Either:
- Add to frontmatter: `checkImplementationReadinessWorkflow: '{project-root}/_bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md'`
- Or replace inline with the literal path/workflow name `check-implementation-readiness`

**Impact:** User sees raw `{checkImplementationReadinessWorkflow}` text instead of usable workflow reference at PRD completion.

---

## HIGH PRIORITY ISSUES

### H1. `ship-story` workflow exists but is NOT registered in any manifest

The `ship-story` workflow has 3 complete files but is absent from all registries:

**Existing files:**
- `_bmad/bmm/workflows/4-implementation/ship-story/workflow.yaml`
- `_bmad/bmm/workflows/4-implementation/ship-story/instructions.xml`
- `_bmad/bmm/workflows/4-implementation/ship-story/checklist.md`

**Missing from:**
- `_config/workflow-manifest.csv` - not listed
- `_config/bmad-help.csv` - not listed
- `bmm/module-help.csv` - not listed

**Referenced by:**
- `_bmad/bmm/workflows/3-solutioning/create-architecture/steps/step-08-complete.md:46` mentions `ship-story` as a next workflow

**Fix:** Either:
- **Register it:** Add entries to `workflow-manifest.csv`, `bmad-help.csv`, and `module-help.csv`
- **Remove it:** Delete the `ship-story/` directory and remove the reference in `step-08-complete.md`

**Decision needed:** Was ship-story intentionally excluded from manifests during refactor, or was registration missed?

---

### H2. `domain-research` workflow referenced but doesn't exist

Referenced as a recommended next workflow after product brief completion and as a required action for high-complexity domains.

**Affected files:**
- `_bmad/bmm/workflows/1-analysis/create-product-brief/steps/step-06-complete.md:108`
  - Text: `domain-research - Deep market or domain research (if needed)`
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/data/domain-complexity.csv:2-13`
  - Column value `domain-research` appears as recommended action for healthcare, fintech, legaltech, govtech, edtech, automotive, aerospace, biotech, insuretech, energy, construction domains

**Fix:** Either:
- Remove the `domain-research` references from `step-06-complete.md` (replace with general guidance)
- Update `domain-complexity.csv` to use a valid action instead of `domain-research`
- Or create the domain-research workflow if it's planned

**Impact:** Users directed to run a non-existent workflow after completing product briefs for complex domains.

---

### H3. `game-brief` / Game Module references point to non-existent module

Two data files redirect game-related projects to a "BMad Method Game Module" that doesn't exist.

**Affected files:**
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/data/project-types.csv:8`
  - Text: `REDIRECT TO USE THE BMad Method Game Module Agent and Workflows - HALT`
- `_bmad/bmm/workflows/2-plan-workflows/create-prd/data/domain-complexity.csv:14`
  - Gaming domain redirects to `game-brief`

**Fix:** Either:
- Replace redirect with guidance to use the standard PRD workflow with game-specific sections
- Add a note that the Game Module is not yet available
- Remove game entries if game development isn't a supported project type

---

### H4. `validate-create-story` is referenced as a runnable command but isn't a named workflow

The `dev-story` instructions and `create-story` template reference `validate-create-story` as a command users can run, but the actual workflow is `create-story` in Validate Mode (VS).

**Affected files:**
- `_bmad/bmm/workflows/4-implementation/dev-story/instructions.xml:43,47,57,91,101`
  - Text: `Run *validate-create-story to improve existing stories`
- `_bmad/bmm/workflows/4-implementation/create-story/template.md:5`
  - Text: `Run validate-create-story for quality check before dev-story`

**Fix:** Replace `validate-create-story` references with the correct command name. Based on `bmad-help.csv` line 13, the command is `bmad-bmm-create-story` in Validate Mode, or the code `VS`. Update the text to match however the IDE invokes workflows (e.g., `Validate Story (VS)` or `/bmad:bmm:workflows:create-story --mode validate`).

---

## MODERATE ISSUES

### M1. `docs/documentation-standards.md` doesn't exist

Referenced by the tech-writer agent in Update Standards (US) and Validate Document (VD) actions.

**Affected file:** `_bmad/bmm/agents/tech-writer/tech-writer.md:62,64`

**Mitigating factor:** The Update Standards action explicitly says "Create the file if it does not exist" so this is designed to be a user-created file. However, the Validate Documentation action references it for comparison without a creation fallback.

**Fix:** Either:
- Add a fallback note in the VD action: "If `docs/documentation-standards.md` does not exist, validate against general documentation best practices only"
- Or create a minimal starter `docs/documentation-standards.md` template

---

### M2. `tech-spec` glob pattern in correct-course may never match

The correct-course workflow searches for `{planning_artifacts}/*tech-spec*.md` but no workflow in the system produces a "tech-spec" document.

**Affected file:** `_bmad/bmm/workflows/4-implementation/correct-course/workflow.yaml:44`

**Fix:** Either remove this glob pattern, or document that tech-spec is an optional user-created artifact. If it's not a valid artifact type, remove the search pattern to avoid confusion.

---

### M3. `documenter` subagent type in ship-story may not resolve

Ship-story's instructions.xml invokes a `documenter` subagent type (line 198) for AGENTS.md updates. This isn't a standard agent type.

**Affected file:** `_bmad/bmm/workflows/4-implementation/ship-story/instructions.xml:198`

**Fix:** If ship-story is kept, verify the `documenter` subagent type is defined, or change to a `general-purpose` subagent with explicit instructions.

---

### M4. Workflow references in sprint-status use non-standard colon notation

Sprint-status instructions reference workflows using `/bmad:bmm:workflows:sprint-planning` style notation that doesn't match any standard reference format used elsewhere.

**Affected file:** `_bmad/bmm/workflows/4-implementation/sprint-status/instructions.md:30,79,81,110,132`

**Fix:** Verify these colon-delimited workflow references resolve correctly in the IDE integration layer, or update to use file paths.

---

## LOW PRIORITY ISSUES

### L1. `team-fullstack.yaml` only includes 5 of 7 agents

The team file includes: analyst, architect, pm, sm, ux-designer
Missing: dev, tech-writer

**Affected file:** `_bmad/bmm/teams/team-fullstack.yaml`

**Fix:** Likely intentional (team name is "Team Plan and Architect", not "Full Stack"). Consider renaming from `team-fullstack.yaml` to match the bundle name, or adding dev + tech-writer if truly meant to be full-stack.

---

### L2. Empty manifests and directories

- `_config/task-manifest.csv` - header only, no entries
- `_config/tool-manifest.csv` - header only, no entries
- `_config/custom/` - empty directory

These appear to be intentional placeholders for extensibility. No action needed unless they should have content.

---

### L3. Customize YAML files reference generic `{project-root}/custom/my.yaml`

All 7 `_config/agents/*.customize.yaml` files reference a customization file path that doesn't exist by default.

**Fix:** This is likely intentional as a user-override mechanism. No action needed.

---

## COMPLETE REFERENCE INVENTORY

### All Files Currently Existing in `_bmad/`

```
_config/agent-manifest.csv
_config/agents/bmm-analyst.customize.yaml
_config/agents/bmm-architect.customize.yaml
_config/agents/bmm-dev.customize.yaml
_config/agents/bmm-pm.customize.yaml
_config/agents/bmm-sm.customize.yaml
_config/agents/bmm-tech-writer.customize.yaml
_config/agents/bmm-ux-designer.customize.yaml
_config/bmad-help.csv
_config/ides/opencode.yaml
_config/manifest.yaml
_config/task-manifest.csv
_config/tool-manifest.csv
_config/workflow-manifest.csv
bmm/agents/analyst.md
bmm/agents/architect.md
bmm/agents/dev.md
bmm/agents/pm.md
bmm/agents/sm.md
bmm/agents/tech-writer/tech-writer.md
bmm/agents/ux-designer.md
bmm/config.yaml
bmm/data/project-context-template.md
bmm/module-help.csv
bmm/teams/team-fullstack.yaml
bmm/templates/story-minimal.md
bmm/workflows/1-analysis/create-product-brief/workflow.md (+7 steps + template)
bmm/workflows/2-plan-workflows/create-prd/workflow-{create,edit,validate}-prd.md (+12 steps-c + 5 steps-e + 13 steps-v + data + templates)
bmm/workflows/2-plan-workflows/create-ux-design/workflow.md (+14 steps + template)
bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md (+6 steps + template)
bmm/workflows/3-solutioning/create-architecture/workflow.md (+8 steps + data + template)
bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md (+4 steps + template)
bmm/workflows/4-implementation/code-review/{workflow.yaml,instructions.xml,checklist.md}
bmm/workflows/4-implementation/correct-course/{workflow.yaml,instructions.md,checklist.md}
bmm/workflows/4-implementation/create-story/{workflow.yaml,instructions.xml,checklist.md,template.md}
bmm/workflows/4-implementation/dev-story/{workflow.yaml,instructions.xml,checklist.md}
bmm/workflows/4-implementation/ship-story/{workflow.yaml,instructions.xml,checklist.md}  *** UNREGISTERED
bmm/workflows/4-implementation/sprint-planning/{workflow.yaml,instructions.md,checklist.md,sprint-status-template.yaml}
bmm/workflows/4-implementation/sprint-status/{workflow.yaml,instructions.md}
bmm/workflows/document-project/{workflow.yaml,instructions.md,checklist.md,documentation-requirements.csv,templates/*,workflows/*}
bmm/workflows/generate-project-context/{workflow.md,steps/*,project-context-template.md}
core/tasks/workflow.xml
```

### Cross-Reference Matrix: Manifest Registration

| Workflow | workflow-manifest.csv | bmad-help.csv | module-help.csv |
|----------|:----:|:----:|:----:|
| create-product-brief | Y | Y | Y |
| create-prd | Y | Y | Y |
| edit-prd | Y | Y | Y |
| validate-prd | Y | Y | Y |
| create-ux-design | Y | Y | Y |
| create-architecture | Y | Y | Y |
| create-epics-and-stories | Y | Y | Y |
| check-implementation-readiness | Y | Y | Y |
| sprint-planning | Y | Y | Y |
| sprint-status | Y | Y | Y |
| create-story | Y | Y (x2: CS+VS) | Y (x2: CS+VS) |
| dev-story | Y | Y | Y |
| code-review | Y | Y | Y |
| correct-course | Y | Y | Y |
| document-project | Y | Y | Y |
| generate-project-context | Y | Y | Y |
| **ship-story** | **MISSING** | **MISSING** | **MISSING** |

### Cross-Reference: Agent Registration

| Agent | agent-manifest.csv | team-fullstack.yaml |
|-------|:----:|:----:|
| analyst | Y | Y |
| architect | Y | Y |
| dev | Y | - |
| pm | Y | Y |
| sm | Y | Y |
| tech-writer | Y | - |
| ux-designer | Y | Y |

---

## RECOMMENDED FIX ORDER

1. **C1** - Fix `step-11-complete` -> `step-12-complete` (2 files, simple find-replace)
2. **C2** - Fix `product_knowledge` -> `project_knowledge` (4 files, simple find-replace)
3. **C3** - Add `checkImplementationReadinessWorkflow` to step-12-complete.md frontmatter
4. **H1** - Decide: register or remove `ship-story`
5. **H2** - Remove or replace `domain-research` references
6. **H3** - Remove or replace `game-brief` / Game Module references
7. **H4** - Fix `validate-create-story` references to use correct command name
8. **M1-M4** - Address moderate issues as time permits
