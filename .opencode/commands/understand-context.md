---
description: 'Load a reference document from docs/ by topic name. Usage: /understand-context {topic} (e.g., /understand-context architecture)'
---

Load a reference document from `docs/` by topic and use it to understand the relevant system aspect.

**Usage:** `/understand-context {topic}`

**How it works:**
1. Set `{{topic}}` = "$ARGUMENTS"
2. Read the file at `docs/{{topic}}.md`
3. Use the contents to inform your understanding of the system

**Examples:**
- `/understand-context architecture` → reads `docs/architecture.md`
- `/understand-context data-model` → reads `docs/data-model.md`
- `/understand-context auth-flows` → reads `docs/auth-flows.md`
- `/understand-context api-patterns` → reads `docs/api-patterns.md`
- `/understand-context entity-lifecycle` → reads `docs/entity-lifecycle.md`

**Rules:**
- Load only the topic relevant to your current task
- Do NOT read all docs files — pick 1-2 maximum
- These files are self-contained reference diagrams
- Update the relevant doc file AFTER completing changes that affect the documented system
