# muse-work-skills

[English](./README.md) | **繁體中文 (台灣)** | [日本語](./README.ja.md)

> 去角色化的 Meta Muse 工作流技能包：拆成 **Work Pack** 與 **Learn Pack**，需要哪個裝哪個。

---

## 選擇你的組合包

### Work Pack（規劃、整理檔案、安全瀏覽）
- [`skills/plan-mode/SKILL.md`](./skills/plan-mode/SKILL.md) — 理解 → 查證 → 討論 → 收斂成可核准的計畫
- [`skills/work-hygiene/SKILL.md`](./skills/work-hygiene/SKILL.md) — `source / working / output / notes` 最小目錄規範
- [`skills/browser-safety/SKILL.md`](./skills/browser-safety/SKILL.md) *（選用補強）* — 補強 Muse 原生瀏覽器安全規則（衝突時以原生規則與使用者指示為準）

### Learn Pack（陪伴教學、出卷、圖卡）
- [`skills/learn-tutor/SKILL.md`](./skills/learn-tutor/SKILL.md) — 循序引導教學（相容 Obsidian Vault）
- [`skills/exam-blueprint/SKILL.md`](./skills/exam-blueprint/SKILL.md) — 命題藍圖驅動出卷（知識點 → 能力 → 題型）
- [`skills/diagram-cards/SKILL.md`](./skills/diagram-cards/SKILL.md) — Mermaid 與 SVG 學習圖卡規範

---

## 安全安裝流程（固定版本 `v0.1.2`）

本專案**沒有任何自動執行腳本**（詳見 [`install-manifest.json`](./install-manifest.json)）。

```bash
git clone --branch v0.1.2 --depth 1 https://github.com/4yuying/muse-work-skills.git
```
先檢視 `install-manifest.json` 並備份同名資料夾，再把真正需要的 **1–2 個 Skill** 複製到 `~/workspace/custom-skills/`。

### 移除與回滾
直接刪除 `~/workspace/custom-skills/` 中複製的資料夾即可，無須修改 `SOUL.md` 或 `MEMORY.md`。

## 免責聲明
本專案為非官方開源工具，與 Meta 無關，也未獲得 Meta 認可或支持。Muse 為 Meta 之產品。

## 授權
MIT
