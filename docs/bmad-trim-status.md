# BMAD Framework Trim - Status Report

## Goal
Trim BMAD framework from ~641 files to ~138 files (~76% reduction). Keep only: planning, execution, code review, testing, and backlog/bug tracking. Remove: sprint ceremonies, group modes, brainstorming, meta-tooling (BMB), creative/innovation (CIS), testing education (TEA).

## Completed

### Group 1: Deletions (DONE)
- **Deleted entire modules:** `_bmad/bmb/`, `_bmad/cis/`, `_bmad/tea/`, `_bmad/_memory/`
- **Trimmed `_bmad/core/`:** Kept only `tasks/workflow.xml`, deleted agents/, config.yaml, module-help.csv, workflows/, and other tasks
- **Trimmed `_bmad/bmm/`:** Deleted `agents/qa.md`, `agents/quick-flow-solo-dev.md`, `workflows/1-analysis/research/`, `workflows/bmad-quick-flow/`, `workflows/qa/`, `workflows/4-implementation/retrospective/`
- **Deleted 41 `.opencode/command/` files** (all bmb, cis, tea, cut bmm, core utility commands)
- **Deleted 13 `.opencode/agent/` files** and 13 `_config/agents/` customize YAMLs

### Group 2: Modifications & Creations (DONE)

#### Config Manifests Updated
- `_bmad/_config/agent-manifest.csv` - 7 kept agents (analyst, architect, dev, pm, sm, tech-writer, ux-designer)
- `_bmad/_config/workflow-manifest.csv` - ~17 kept workflow rows
- `_bmad/_config/task-manifest.csv` - cleared to header only
- `_bmad/_config/manifest.yaml` - removed bmb, cis, tea modules
- `_bmad/_config/bmad-help.csv` - cleaned to kept workflows only
- `_bmad/_config/files-manifest.csv` - rebuilt, 138 lines (some may be stale)
- `_bmad/bmm/module-help.csv` - cleaned (already had stale rows removed)

#### New Files Created
1. **`.opencode/command/test-review.md`** (97 lines) - Lean replacement for TEA module. 5-dimension test quality scoring: determinism, isolation, maintainability, coverage, performance.
2. **`docs/bmad-conventions.md`** (~130 lines) - BMAD file format reference extracted from BMB's useful knowledge.
3. **`.opencode/command/create-component.md`** (~55 lines) - Single command replacing all 12 BMB commands.

#### Agent Files Cleaned
- Removed `[PM] Start Party Mode` menu items from all 7 kept agents
- Removed `[BP] Brainstorm Project`, `[MR] Market Research`, `[DR] Domain Research`, `[TR] Technical Research` from analyst.md
- Removed `[ER] Epic Retrospective` from sm.md

#### Tech-Writer References Fixed
- `agent-manifest.csv` line 7: removed `_bmad/_memory/tech-writer-sidecar/documentation-standards.md` path
- `tech-writer.md`: updated principles, WD/US/VD menu items to reference `docs/documentation-standards.md` instead of deleted `_memory` path

### Group 3: Verification & Additional Cleanup (MOSTLY DONE)

#### Issues Found & Fixed
- `tech-writer.agent.yaml` references in CSVs - already cleaned by prior agents
- `_memory` references in agent-manifest.csv and tech-writer.md - FIXED
- document-project sub-workflows (full-scan.yaml, deep-dive.yaml) - CLEAN, no bmb/config.yaml refs

#### Group 4: Additional Fixes (DONE)

1. **`core/tasks/help.md` references in 3 completion step files** - FIXED
   Replaced deleted `help.md` references with plain-text next-workflow suggestions:
   - `step-04-final-validation.md` → suggests `create-architecture` or `sprint-planning`
   - `step-06-complete.md` → suggests `create-prd`
   - `step-14-complete.md` → suggests `create-architecture` or `create-epics-and-stories`

2. **Party-mode references in step files** - ALREADY CLEAN
   Grep found zero matches — cleaned by a prior agent pass.

3. **Missing epic-runner workflow** - RESOLVED
   Deleted orphaned `.opencode/command/bmad-bmm-epic-runner.md` (no backing workflow existed). No references remain in `_bmad/` manifests.

4. **`files-manifest.csv`** - DELETED
   Nothing in the codebase references or consumes this file. Removed as dead weight.

5. **`tech-writer.md` agent id attribute** - ALREADY FIXED
   Line 9 already reads `id="tech-writer/tech-writer.md"`.

6. **`advancedElicitationTask` / Advanced Elicitation cleanup** - IN PROGRESS
   The `advanced-elicitation/workflow.xml` was deleted with `core/workflows/`. This left broken `{advancedElicitationTask}` references and dead A/C menus (where 'A' launched the deleted workflow) across ~30 step files. YAML frontmatter refs were cleaned by prior agent. Body references and A/C menu scaffolding partially cleaned — remaining 18 files listed below.

---

## Remaining Work (NOT YET DONE)

### Advanced Elicitation Cleanup (18 files)

These step files still contain references to `advancedElicitationTask`, `advanced-elicitation/workflow.xml`, and/or A/C menu scaffolding that should be removed entirely (not just the 'A' option — the single-option 'C' menu is also pointless):

**create-ux-design/steps/ (12 files):**
- `step-02-discovery.md`
- `step-03-core-experience.md`
- `step-04-emotional-response.md`
- `step-05-inspiration.md`
- `step-06-design-system.md`
- `step-07-defining-experience.md`
- `step-08-visual-foundation.md`
- `step-09-design-directions.md`
- `step-10-user-journeys.md`
- `step-11-component-strategy.md`
- `step-12-ux-patterns.md`
- `step-13-responsive-accessibility.md`

**create-architecture/steps/ (6 files):**
- `step-02-context.md`
- `step-03-starter.md`
- `step-04-decisions.md`
- `step-05-patterns.md`
- `step-06-structure.md`
- `step-07-validation.md`

**What to remove in each file:**
- `COLLABORATION MENUS (A/C):` sections (heading + bullets)
- `PROTOCOL INTEGRATION:` sections referencing `advanced-elicitation`
- `Display: "**Select:** [A]...[C]..."` lines
- `Menu Handling Logic:` IF A/C/other blocks
- `Handle Menu Selection` subsections
- Execution protocol bullets about presenting A/C menus
- Success/failure metrics mentioning A/C menus
- Any standalone `{advancedElicitationTask}` or `advanced-elicitation` path references

Keep the collaborative content generation instructions — only strip the menu/elicitation scaffolding.

---

## Kept File Structure

```
_bmad/
  core/
    tasks/workflow.xml                          # Execution engine (CRITICAL)
  bmm/
    config.yaml
    templates/story-minimal.md
    teams/team-fullstack.yaml
    data/project-context-template.md
    agents/
      analyst.md, architect.md, dev.md, pm.md, sm.md, ux-designer.md
      tech-writer/tech-writer.md
    workflows/
      1-analysis/create-product-brief/
      2-plan-workflows/create-prd/ (create/validate/edit)
      2-plan-workflows/create-ux-design/
      3-solutioning/create-architecture/
      3-solutioning/create-epics-and-stories/
      3-solutioning/check-implementation-readiness/
      4-implementation/sprint-planning/
      4-implementation/sprint-status/
      4-implementation/create-story/
      4-implementation/dev-story/
      4-implementation/code-review/
      4-implementation/ship-story/
      4-implementation/correct-course/
      document-project/
      generate-project-context/
  _config/
    manifest.yaml
    agent-manifest.csv, workflow-manifest.csv, task-manifest.csv
    bmad-help.csv
    agents/                                     # customize YAMLs for kept agents
    default-party.csv                           # may need review

.opencode/
  command/
    bmad-bmm-*.md                               # 17 kept workflow commands (epic-runner deleted)
    bugfix.md, document.md, init-sprint.md
    make-stories.md, ship-story.md, understand-context.md
    test-review.md, create-component.md         # NEW
  agent/
    code-review-auditor.md, documenter.md       # kept custom agents

docs/
  bmad-conventions.md                           # NEW
  templates/AGENTS.md.template

AGENTS.md
```

## Verification Commands
```bash
# Count remaining files
find _bmad/ -type f | wc -l

# Check for broken references to deleted modules
grep -r "bmb\|/cis/\|/tea/" _bmad/bmm/ --include="*.md" --include="*.yaml" --include="*.csv" -l

# Check for remaining _memory references
grep -r "_memory" _bmad/ -l

# Verify workflow.xml exists
ls _bmad/core/tasks/workflow.xml
```
