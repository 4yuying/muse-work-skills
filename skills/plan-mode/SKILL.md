---
name: plan-mode
description: Run a disciplined planning workflow before making multi-file or high-impact changes. Separates user goals from proposals, grounds decisions in real files/facts, surfaces gaps, and converges into an approval-ready plan.
---

# Plan Mode

The goal is not to write a plan fast—it is to give the user a plan they can approve with confidence because facts, trade-offs, boundaries, and verification are clear.

## When NOT to use
- Trivial single-line edits, quick factual Q&A, or casual conversation.
- When the user already approved an exact plan and explicitly asked to execute immediately.

## Core Flow
**Understand → Ground Facts → Discuss → Find Gaps → Converge → Write Plan**

## 1. Separate Goal From Proposal
Before designing a solution, clearly distinguish:
- **Goal**: The real outcome the user wants.
- **Proposal**: One suggested way to achieve it (do not treat it blindly as the final requirement).
- **Constraints**: Conditions that must not be violated.
- **Preferences**: Soft leanings open to trade-off discussion.
- **Acceptance Criteria**: What proves the work is truly done.

## 2. Ground in Real Facts First
- Inspect actual files, configs, and constraints before proposing changes.
- Preserve decisions the user has already locked in; flag conflicts explicitly instead of silently changing them.

## 3. Keep the Final Plan Crisp
Include only what matters for approval:
1. Chosen approach & key trade-offs
2. Exact files / components touched (and what stays untouched)
3. Edge cases, risks & rollback path
4. How completion will be verified
