---
name: work-hygiene
description: Organize multi-file work, research, and deliverables with the smallest clear directory structure so raw inputs, drafts, and final outputs stay separated. Skip for simple Q&A or single-file edits.
---

# Work Hygiene

Use the **minimum necessary** structure—never create empty folders just to look tidy.

## When NOT to use
- Simple Q&A, read-only code checks, or single-file edits.
- When the user explicitly asks to keep an existing folder layout unchanged.

## Workflow
1. Inspect the existing workspace first to locate raw inputs and existing deliverables.
2. Pick the smallest template below.
3. Share your plan before creating or moving lots of files; never delete, overwrite, or bulk-move raw user sources without permission.
4. Keep a concise root `README.md` stating the project goal, key folders, and final deliverables.
5. Keep `output/` strictly for final deliverables; keep drafts and scratch work in `working/`.

## Templates

### Light Deliverable
```text
<project>/
  README.md
  output/
```

### Research / Analysis Project
```text
<project>/
  README.md
  source/       # Read-only raw materials
  working/      # Drafts & intermediate scripts
  output/       # Final deliverables
  notes/        # Conclusions & decisions
```
