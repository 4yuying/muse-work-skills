---
name: diagram-cards
description: Choose cleanly between Mermaid diagrams and compact hand-written SVG learning cards, enforcing anti-overlap layout rules and strict complexity budgets so visuals stay crisp and readable.
---

# Diagram Cards (SVG vs. Mermaid)

Generalized from `Cyrene-Agent`'s `cyrene-diagram` skill (theme-agnostic).

## When NOT to use
- Exact numeric charts, time-series plots, or large graphs with > 6 nodes (use a plotting library or Markdown table instead).
- Standard flowcharts, sequence diagrams, or ER diagrams (use Mermaid blocks directly).

## 1. Choose the Right Format
- **Structured diagrams** (flowchart, sequence, state, class, ER): use **Mermaid** fenced blocks—do not hand-draw them in SVG.
- **Cards, layered stacks, or matrices** (non-graph summaries): hand-write a clean **SVG card**.
- **Trends or exact data charts**: use a real chart tool/library instead of hand-drawn SVG.
- If information doesn't fit, **trim the text**—do not shrink fonts or bloat the canvas.

## 2. Layout & Anti-Overlap Rules
1. Plan coordinates before writing SVG: each row's total node width + gaps must fit inside the `viewBox` width.
2. Default `viewBox`: `0 0 720 H` (fixed width `720`, height fitted to content).
3. Minimum gaps: `>= 32px` between sibling boxes, `>= 60px` between flow steps, `>= 24px` inner padding inside each box.
4. Minimum font sizes: body `>= 14px`, caption `>= 12px` (never shrink to squeeze content).
5. Connectors must never cross nodes or text; if a label overflows, shorten it instead of shrinking text.

## 3. Complexity Budget
- Max **6 ungrouped nodes** and **8 connectors** per SVG card (max 4 boxes per horizontal row).
- One visual focus per card—split dense topics into multiple cards or a clean Markdown list.
- Reuse your project's own theme tokens consistently (background, surface, accent, primary text, muted text, border).
