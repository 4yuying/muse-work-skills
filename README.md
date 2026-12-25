# muse-work-skills

**English** | [繁體中文 (台灣)](./README.zh-TW.md) | [日本語](./README.ja.md)

> Practical, character-agnostic workflow skills for Meta Muse — split into **Work Pack** and **Learn Pack** so you only install what you actually need.

---

## Choose Your Pack

### Work Pack (Planning, Files & Safe Browsing)
Best for software engineers, analysts, researchers, and multi-file projects:

| Skill | What It Does |
| --- | --- |
| [`skills/plan-mode/SKILL.md`](./skills/plan-mode/SKILL.md) | Understand → ground facts → discuss → find gaps → converge → plan (separates goals from proposals). |
| [`skills/work-hygiene/SKILL.md`](./skills/work-hygiene/SKILL.md) | Keep multi-file projects tidy with minimal `source / working / output / notes` structure. |
| [`skills/browser-safety/SKILL.md`](./skills/browser-safety/SKILL.md) *(optional supplement)* | Supplements Muse native browser rules with observe-act-reobserve discipline and indirect prompt-injection checks. |

**Example scenarios**:
- *"Review this repo and give me an approval-ready migration plan before editing anything."* → `plan-mode`
- *"Organize these 12 raw CSVs, draft scripts, and the final report into a clean folder."* → `work-hygiene`

---

### Learn Pack (Tutoring, Exams & Visual Cards)
Best for students, self-learners, paper readers, and Obsidian Vault users:

| Skill | What It Does |
| --- | --- |
| [`skills/learn-tutor/SKILL.md`](./skills/learn-tutor/SKILL.md) | Step-by-step Socratic tutoring & optional Obsidian Vault conventions (`materials / notes / exercises / progress.md`). |
| [`skills/exam-blueprint/SKILL.md`](./skills/exam-blueprint/SKILL.md) | Blueprint-driven mock exams (`Knowledge Point -> Ability -> Question Type`). |
| [`skills/diagram-cards/SKILL.md`](./skills/diagram-cards/SKILL.md) | Mermaid vs. SVG card rules with anti-overlap geometry and complexity budget (`<= 6` nodes, `<= 8` edges). |

**Example scenarios**:
- *"Walk me through this distributed-systems paper intuitively, then jot key notes into my Vault."* → `learn-tutor` + `diagram-cards`
- *"Give me a chapter mock exam based on my actual study notes, no spoilers."* → `exam-blueprint`

---

## Safe Installation Workflow (v0.1.2)

No scripts exist or run automatically (see [`install-manifest.json`](./install-manifest.json)).

1. **Read-only inspect** (pinned tag `v0.1.2`):
   ```bash
   git clone --branch v0.1.2 --depth 1 https://github.com/4yuying/muse-work-skills.git
   ```
   Review `install-manifest.json` and pick **only 1–2 skills** from either Work or Learn.
2. **Back up** any existing `~/workspace/custom-skills/` folders with matching names.
3. **Preview** the skill files before copying.
4. **Confirm** explicitly.
5. **Apply**: copy only the selected folder(s) into `~/workspace/custom-skills/`.

### Uninstall / Rollback
Delete the copied skill folders from `~/workspace/custom-skills/`. No `SOUL.md` or `MEMORY.md` edits are required.

## Disclaimer
This is an unofficial project. It is not affiliated with, endorsed by, or supported by Meta. Muse is a product of Meta.

## License
MIT
