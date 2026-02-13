# BMAD File Format Conventions

Concise reference for all BMAD component file formats, naming conventions, and config files.

---

## Workflow File Structure

A workflow lives in a directory containing:

- `workflow.yaml` or `workflow.md` — entry point
- `instructions.md` or `instructions.xml` — detailed instructions
- `checklist.md` — validation checklist
- `steps/` or `steps-c/` directory — step files

### workflow.yaml

```yaml
name: Workflow Name
description: What this workflow does
agent: agent-id
steps:
  - step-01-init
  - step-02-gather
  - step-03-produce
output:
  folder: planning_artifacts
  file: output-filename.md
```

Fields: `name`, `description`, `agent` (reference), step sequence (ordered list), output configuration (`folder`, `file`).

### Step Continuation Pattern

Each step loads the next via `nextStepFile` in its YAML frontmatter. The workflow executes as a chain: step 1 -> step 2 -> ... -> final step.

---

## Agent File Structure

Agent files are XML-based markdown files (`.md`).

### Root Element

```xml
<agent id="agent-id" name="Agent Name" title="Display Title" icon="icon-emoji">
```

### Sections

- `<persona>` — identity, communication-style, principles
- `<menu>` — available workflows and commands
- `<activation>` — startup behavior and initial prompt
- `<routing>` — how to detect which workflow the user wants

### Menu Items

```xml
<menu-item cmd="/run-workflow" workflow="_bmad/bmm/workflows/my-workflow" />
<menu-item cmd="/do-thing" exec="_bmad/bmm/commands/thing.md" data="_bmad/data/ref.md" />
```

Attributes:
- `cmd` — trigger text (e.g., `/create-prd`)
- `exec` or `workflow` — path to the command or workflow directory
- `data` (optional) — path to supporting data files

---

## Step File Conventions

### YAML Frontmatter

```yaml
---
name: Step Name
description: What this step accomplishes
subprocess: false
nextStepFile: steps/step-02-next.md
outputFile: output-template.md
---
```

Fields:
- `name` — display name
- `description` — brief purpose
- `subprocess` — boolean; if true, runs in parallel and writes output to temp files
- `nextStepFile` — path to the next step (continuation chain)
- `outputFile` — template file for this step's output

### Body Structure

Step files follow this body structure in order:

1. **STEP GOAL** — single sentence stating the objective
2. **MANDATORY EXECUTION RULES** — hard constraints that must not be violated
3. **EXECUTION PROTOCOLS** — detailed instructions for carrying out the step
4. **MANDATORY SEQUENCE** — ordered sub-tasks within the step
5. **EXIT CONDITION** — criteria that must be met before proceeding to the next step

### Subprocess Steps

Subprocess steps run in parallel. They write output to temporary files that are collected by the parent step. Named with a letter suffix (e.g., `step-03a-subprocess-research.md`).

---

## Template Output Format

- Templates use `{{variable}}` placeholders (double curly braces)
- Output goes to the configured output folder:
  - `planning_artifacts/` — PRDs, briefs, architecture docs
  - `implementation_artifacts/` — code-related outputs
  - `bmb_output/` — BMB module outputs

---

## Naming Conventions

### Agents

- Agent definition: `{name}.md` (XML-based markdown)
- Agent config: `{name}.agent.yaml`
- Location: `_bmad/bmm/agents/`

### Workflows

- Entry point: `workflow.yaml` or `workflow-{variant}.md`
- Directory: `_bmad/bmm/workflows/{workflow-name}/`

### Steps

- Sequential: `step-{NN}-{name}.md` (e.g., `step-01-init.md`, `step-02-gather.md`)
- Subprocess: `step-{NN}{letter}-subprocess-{name}.md` (e.g., `step-03a-subprocess-research.md`)
- Location: inside the workflow's `steps/` or `steps-c/` directory

### Commands

- Format: `bmad-{module}-{workflow-name}.md` (e.g., `bmad-bmm-create-prd.md`)
- Location: `.opencode/command/`

---

## Config Files

### manifest.yaml

- Path: `_bmad/_config/manifest.yaml`
- Purpose: lists installed BMAD modules

### agent-manifest.csv

- Path: `_bmad/_config/agent-manifest.csv`
- Purpose: all agent definitions (id, name, file path, description)

### workflow-manifest.csv

- Path: `_bmad/_config/workflow-manifest.csv`
- Purpose: all workflow definitions with phases and sequences

### bmad-help.csv

- Path: `_bmad/_config/bmad-help.csv`
- Purpose: help text for available commands

### BMM Module Config

- Path: `_bmad/bmm/config.yaml`
- Purpose: BMM module-specific configuration

### Agent Customization

- Path: `_bmad/_config/agents/{name}.agent.yaml`
- Purpose: per-project overrides for agent behavior and defaults
