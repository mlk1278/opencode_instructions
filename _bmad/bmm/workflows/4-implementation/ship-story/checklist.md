---
title: "Ship Story - Wrapper Workflow Checklist"
validation-target: "ship-story workflow execution"
validation-criticality: "HIGHEST"
required-inputs:
  - "Story markdown file path ({{story_path}}) - or auto-discovered"
---

# Ship Story Checklist

- [ ] Read, respect, and abide by `AGENTS.md` (applies to all agents including subagents)
- [ ] Story resolved: either provided via `story_path`/`story_key`, or auto-discovered next `ready-for-dev` story (subagent creates if none exist)
- [ ] `dev-story` executed to completion and set story Status to `review`

## Phase 1: Pre-Implementation-Commit Validation

- [ ] `{{test_command}}` passed
- [ ] `{{typecheck_command}}` passed
- [ ] `{{lint_command}}` passed
- [ ] **When UI/web files touched:** Stack started (`{{stack_start_command}}`) and running
- [ ] **When UI/web files touched:** E2E tests passed (`{{e2e_command}}`)
- [ ] **When UI/web files touched:** Manual UI smoke test performed and recorded in story (`## Manual UI Smoke Test`)
- [ ] **Implementation commit created**

## Phase 2: Code Review

- [ ] **Fresh-context adversarial review** executed via `code-review-auditor` agent
- [ ] CRITICAL and HIGH issues from auditor report fixed
- [ ] LOW/MEDIUM issues logged to `{{epic_dir}}/{{story_key}}-review-notes.md`

## Phase 3: Post-Review-Fix Validation (REQUIRED if fixes were made)

**IMPORTANT:** If you touched ANY files in Phase 2 fixes, you MUST re-run validation. Don't skip this!

- [ ] `{{test_command}}` passed
- [ ] `{{typecheck_command}}` passed
- [ ] `{{lint_command}}` passed
- [ ] **When UI/web files touched in Phase 2:** E2E tests re-run (`{{e2e_command}}`) and passed
- [ ] **Review-fixes commit created** (if changes existed)

## Phase 4: Finalize

- [ ] Story Status set to `done`
- [ ] Sprint status updated
- [ ] AGENTS.md documentation updated via general-purpose subagent
