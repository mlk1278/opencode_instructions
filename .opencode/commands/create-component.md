---
description: "Create a new BMAD component (agent, workflow, or command)"
---

# Create Component

## Usage

`/create-component <type>` where type is: `agent`, `workflow`, or `command`

## Instructions

### For All Types

1. Read `docs/bmad-conventions.md` for file format reference
2. Ask the user for the component name and purpose
3. Look at existing examples in the codebase for patterns to follow
4. Follow the naming conventions documented in `docs/bmad-conventions.md`

### Creating an Agent

1. Read an existing agent file from `_bmad/bmm/agents/` as a reference template
2. Create the agent `.md` file following the XML-based structure:
   - `<agent>` root with id, name, title, icon attributes
   - `<persona>` section with identity, communication-style, principles
   - `<menu>` section listing available workflows and commands
   - `<activation>` section defining startup behavior
   - `<routing>` section for workflow detection
3. Add a row to `_bmad/_config/agent-manifest.csv` with the new agent's id, name, file path, and description
4. Create a customization YAML at `_bmad/_config/agents/{name}.agent.yaml`
5. Create the `.opencode/agent/{name}.md` wrapper file that points to the agent definition

### Creating a Workflow

1. Read an existing workflow directory from `_bmad/bmm/workflows/` as a reference template
2. Create the workflow directory at `_bmad/bmm/workflows/{workflow-name}/` containing:
   - `workflow.yaml` — entry point with name, description, agent, steps, output config
   - `instructions.md` or `instructions.xml` — detailed execution instructions
   - `checklist.md` — validation checklist for quality gates
   - `steps/` directory with step files following the continuation pattern
3. Create step files numbered sequentially (`step-01-init.md`, `step-02-gather.md`, etc.) each with:
   - YAML frontmatter (name, description, nextStepFile)
   - Body sections: STEP GOAL, MANDATORY EXECUTION RULES, EXECUTION PROTOCOLS, MANDATORY SEQUENCE, EXIT CONDITION
4. Add a row to `_bmad/_config/workflow-manifest.csv` with the workflow's phase and sequence
5. Create the `.opencode/command/bmad-bmm-{workflow-name}.md` wrapper file

### Creating a Command

1. Read an existing command file from `.opencode/command/` as a reference template
2. Create the command `.md` file with:
   - YAML frontmatter containing `description`
   - Clear usage section
   - Step-by-step instructions
3. Update `_bmad/_config/bmad-help.csv` with the new command's name and description
