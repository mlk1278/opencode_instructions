---
name: create-reference-doc
description: Create or update an LLM-optimized reference document in docs/ that serves as a self-contained system diagram for a specific topic
---

## What I Do

Create or update reference documentation in `docs/` that is optimized for LLM consumption. These documents serve as quick-loading context for agents working on the system, loadable via the `understand-context` skill.

## When to Use

- After completing significant architectural or structural changes
- When a new system aspect needs documentation (new service, new auth flow, new data model, etc.)
- When existing docs are stale or inaccurate
- When the AGENTS.md directory-level docs need a higher-level cross-cutting complement

## Output Location

`docs/{topic}.md` — where `{topic}` is a kebab-case name describing the system aspect.

## Document Format

### 1. Header

```markdown
# {Topic Title}
> Last updated: {date} | Scope: {what this covers}
```

### 2. Overview (2-3 sentences)

What this document covers and when an agent should read it.

### 3. Visual Diagram (ASCII or Mermaid)

A structural diagram showing relationships. Use ASCII art or Mermaid syntax.
Keep it under 30 lines. Show the key components and their connections.

### 4. Key Concepts Table

```markdown
| Concept | Location | Purpose |
|---------|----------|---------|
| EntityName | `src/models/entity.ts` | Brief description |
```

### 5. Patterns & Conventions

Bullet list of patterns that agents MUST follow when working in this area.
Include code snippets only when the pattern is non-obvious.

### 6. Gotchas

Things that commonly trip up agents or developers. These are the most valuable
lines in the document — they prevent repeated mistakes.

### 7. Related Docs

Links to other `docs/*.md` files and relevant `AGENTS.md` files.

## Principles

1. **Self-contained**: Each doc should make sense without reading other docs
2. **Scannable**: Tables and bullet lists over prose paragraphs
3. **Actionable**: Every section should help an agent make correct decisions
4. **Concise**: Target 80-200 lines. If longer, split into multiple topics
5. **Current**: Include a "Last updated" note so staleness is visible
6. **No duplication**: Reference AGENTS.md files for directory-level detail; docs/ files cover cross-cutting concerns

## Anti-Patterns

- Don't duplicate AGENTS.md content (those cover directory structure; these cover system concepts)
- Don't write tutorial-style prose (agents need reference, not education)
- Don't include implementation details that change frequently (link to source instead)
- Don't create a doc for every small feature (only cross-cutting or complex topics)
