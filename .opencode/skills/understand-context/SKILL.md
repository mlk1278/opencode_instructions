---
name: understand-context
description: Load a reference document from docs/ by topic name to understand a specific system aspect (e.g., architecture, data-model, auth-flows)
---

## What I Do

Load a self-contained reference document from the `docs/` directory to inform your understanding of a specific system aspect.

## How to Use

1. Determine which system aspect is relevant to your current task
2. Read the file at `docs/{topic}.md`

## Available Topics

Check `docs/` for available reference documents. Common examples:
- `docs/architecture.md` — System architecture overview
- `docs/data-model.md` — Data model and entity relationships
- `docs/auth-flows.md` — Authentication and authorization flows
- `docs/api-patterns.md` — API design patterns and conventions

## Rules

- Load only the 1-2 topics relevant to your current task
- Do NOT read all docs files
- These files are self-contained reference diagrams optimized for LLM consumption
- Update the relevant doc file AFTER completing changes that affect the documented system
