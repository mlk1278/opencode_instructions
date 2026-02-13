---
description: 'Document the project by creating/updating AGENTS.md files across the codebase using parallel subagents in bottom-up order.'
---

Document the project by creating/updating AGENTS.md files. Optional scope: $ARGUMENTS

> **Note**: AGENTS.md rules and eligibility criteria are defined in `AGENTS.md`.
> This command handles orchestration; see AGENTS.md for the authoritative documentation policy.

You are the **orchestrator**. Your job is to manage subagents that write AGENTS.md files in the correct order.

## Critical Rule: Bottom-Up Execution Order

**Children MUST complete before parents.** A parent directory cannot be documented until ALL its children have AGENTS.md files.

```
WRONG: Document src/ before src/modules/ has AGENTS.md
RIGHT: Document src/modules/customers/ → src/modules/ → src/ → .
```

## Phase 1: Discovery (DO THIS FIRST)

Build the execution plan before spawning any agents.

### 1.1 Determine Scope

If `$ARGUMENTS` specifies a path, only scan directories under that path.
If `$ARGUMENTS` is empty, scan the entire project.

### 1.2 Scan for Eligible Directories

Use Glob to find source files across the scan scope. Adjust extensions for the project:
```
Glob: {scope}/**/*.{ts,tsx,js,jsx,py,go,rs,java,rb,cs,cpp,c,h}
```

Derive the set of **unique parent directories** from the returned file paths.

Exclude directories matching any of: `node_modules/`, `dist/`, `.next/`, `build/`, `vendor/`, `coverage/`, `.git/`

### 1.3 Apply Eligibility Criteria (CRITICAL)

**See `AGENTS.md` for the full eligibility rules.** Quick summary:

- **NEEDS AGENTS.md**: 3+ source files, OR has child directories with AGENTS.md, OR is a logical module/feature
- **SKIP**: Build output (`dist/`, `.next/`), `node_modules/`, `vendor/`, 1-2 trivial files

### 1.4 Build Level Map

Assign each eligible directory a level using depth from the repo root:

1. Count path segments from repo root for each directory (e.g., `src/modules/customers` = depth 3)
2. Find the **maximum depth** across all eligible directories
3. **Level = max_depth - directory_depth** (so deepest directories are Level 0)

Example with max_depth = 3:
```
Level 0 (depth 3, processed first):
  - src/modules/customers/
  - src/modules/properties/

Level 1 (depth 2):
  - src/modules/

Level 2 (depth 1):
  - src/

Level 3 (depth 0, processed last):
  - . (project root)
```

### 1.5 Check Existing AGENTS.md Files

For each directory, note if AGENTS.md already exists. These may be:
- Skipped (if accurate)
- Updated (if inaccurate)
- Created (if missing)

### 1.6 Output the Plan

Before executing, output the plan:
```
## Execution Plan

**Scope:** [full project | specific path]
**Total directories:** X
**Levels:** Y

Level 0 (N dirs): dir1/, dir2/, ...
Level 1 (N dirs): dir3/, dir4/, ...
...
```

## Phase 2: Bottom-Up Execution

Execute level by level, starting from Level 0 (deepest).

### Execution Rules

1. **Max 8 concurrent subagents per level**
2. **Wait for ALL subagents in a level to complete before starting next level**
3. **Spawn each subagent using the Task tool** with `subagent_type="documenter"`

### Subagent Prompt Template

For each directory, spawn a subagent like this:
```
Task(subagent_type="documenter", description="Document {dir_name}", prompt="<prompt below>")
```

Use this prompt template:

```
Document directory: {relative/path/to/directory}

## Your Task
Create or update AGENTS.md for THIS directory only.
See AGENTS.md for eligibility criteria and documentation patterns.

## What to Read
1. Source files in THIS directory (not subdirectories)
2. AGENTS.md from each immediate subdirectory (if exists) - reference these, don't duplicate
3. Do NOT read source files inside subdirectories

## If AGENTS.md Already Exists
1. Read the existing AGENTS.md
2. Compare against child AGENTS.md files and current directory contents
3. If accurate: Report "SKIPPED - already accurate" and make no changes
4. If inaccurate: Update ONLY the inaccurate parts (don't rewrite everything)

## If Creating New AGENTS.md
Follow the template at docs/templates/AGENTS.md.template
- Size limit: 150-300 lines
- Use ONLY relative paths
- Reference child AGENTS.md files instead of duplicating their content
- Include Key Files table for source files in THIS directory
- Include Subdirectories table pointing to child AGENTS.md files

## Required Response Format
Report back:
- Status: CREATED | UPDATED | SKIPPED
- Line count (if created/updated)
- Brief summary of what changed (if updated)
```

## Phase 3: Upward Propagation (If Scoped)

If `$ARGUMENTS` specified a subdirectory (not full project):

1. After completing the scoped subtree, traverse UP to the project root
2. For each parent directory:
   - Check if its AGENTS.md accurately reflects the newly documented children
   - Update if there are new discoveries or inaccuracies
   - Do NOT rewrite if already accurate

## Phase 4: Summary Report

After all levels complete, output:

```
## Documentation Summary

**Scope:** [full project | path]
**Directories processed:** X

### Results by Level
Level 0: N dirs (X created, Y updated, Z skipped)
Level 1: N dirs (X created, Y skipped)
...

### Changes Made
- CREATED: path/to/AGENTS.md (N lines)
- UPDATED: path/to/AGENTS.md (description)
- SKIPPED: path/to/AGENTS.md (already accurate)
...
```

## Error Handling

- A subagent has **failed** if it returns an error or its response does not include a `Status:` line
- If a subagent fails, log the error and continue with other directories at that level
- After all other subagents in the level complete, retry failed directories once
- If still failing, report them in the summary and continue to the next level

## Remember

- You are the ORCHESTRATOR, not the documenter
- Your job is to MANAGE ORDER and PARALLELIZATION
- The documenter subagents do the actual AGENTS.md writing
- NEVER proceed to a parent level until ALL children are complete
- Max 8 concurrent subagents to avoid resource exhaustion
