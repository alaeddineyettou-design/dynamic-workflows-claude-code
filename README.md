# ⚡ Dynamic Workflows in Claude Code – Beginner Guide

> A **15-slide interactive HTML presentation** explaining Dynamic Workflows in Claude Code (Opus 4.8) — what they are, how they differ from Skills, Subagents, and Agent Teams, when to use them, and when they're a waste of money.

---

## 📸 Presentation Preview

### Slide 1 – Title
![Title Slide](./screenshots/slide1-title.png)

### Slide 2 – Core Concepts Comparison
![Comparison Table](./screenshots/slide2-comparison.png)

---

## 🎯 What This Presentation Covers

| Slide | Topic |
|---|---|
| 1 | Title — Dynamic Workflows: A complete beginner's guide |
| 2 | **The 4 concepts** — Skill · Subagent · Agent Team · Workflow |
| 3 | Who holds the plan? Normal Claude vs. a Workflow |
| 4 | **Climb the ladder** — cost tiers from "Just ask" → Workflow |
| 5 | Do agents talk to each other? Team vs. Workflow |
| 6 | Can a Skill go *inside* a Workflow? Yes — they nest. |
| 7 | `/goal` vs. Workflow — Depth vs. Width |
| 8 | Cost warning — how to prompt it without burning money |
| 9 | Deep Research is a built-in workflow |
| 10 | When you actually need it (green light vs. overkill) |
| 11 | Real example — "Audit all 40 of my skills" |
| 12 | 40 agents running at once (live screenshot) |
| 13 | Where's the code? → `.claude/workflows/` |
| 14 | UltraCode = max effort on autopilot |
| 15 | **The cheat sheet** — everything on one slide |

---

## 🧠 Key Concepts Explained

### The 4 Levels

| Concept | What it is | Agents | Talk to each other? |
|---|---|---|---|
| **Skill** | A saved recipe Claude follows | 0 extra | — |
| **Subagent** | One helper sent off for a side task | 1 | Reports back once, then gone |
| **Agent Team** | A small crew with named roles | a few | ✅ Yes — they message each other |
| **Workflow** | Claude writes code that runs many agents | up to 1,000 | ❌ No — results merge at the end |

> A **Skill** is a recipe. It can run inside **any** of the others.

---

### /goal vs. Workflow

| | `/goal` | `Workflow` |
|---|---|---|
| **Type** | DEPTH | WIDTH |
| **Agents** | 1 agent, keeps going until done | Many agents, all at once |
| **Use when** | "Keep going till it's true" | "Too big for one pass" |

---

### The Cost Ladder (cheapest → most expensive)

```
$ ──── Just ask
$$ ─── Skill
$$$ ── Subagent
$$$$ ─ Agent Team
$$$$$ ─ Workflow   ← default answer is NOT this
```

> **Climb the ladder only when you have to.**

---

### When You Actually Need a Workflow

✅ **Green light:**
- Review every file in a codebase
- A 400-file migration
- Deep research across many sources
- Stress-test a big decision

❌ **Overkill:**
- A single edit
- A quick question
- Normal back-and-forth
- Anything you need to steer

---

### Real Example Run

```
workflow: read every skill file, one Haiku agent each,
score them, then rank worst-to-best into a scorecard.
```

- **40 agents** ran in parallel, each on Claude Haiku
- Each agent costs pennies; same run on Opus = **10–15x the price**
- Claude asks for confirmation before firing
- Code saved to `.claude/workflows/` and reusable as `/audit-skills`

---

### The JavaScript It Generates

```javascript
export const meta = { name: "audit-skills" }

const files = listSkills()
await parallel(
  files.map(f => agent("score " + f))   // one Haiku agent each
)
// → a ranked scorecard
```

---

### UltraCode — The Top Rung

> X-High thinking + Workflows on by default = **UltraCode**

- Spins up workflows on its own — no "workflow" keyword needed
- Big jobs: understand → build → review (sequential workflows)
- Quick questions still stay solo
- ⚠️ Stops asking and just orchestrates — far more tokens, far more cost

---

## 🎨 Presentation Design

Built as a self-contained **HTML + CSS + SVG** slide deck:

- **Font:** `Kalam` (Google Fonts) — hand-drawn cursive feel
- **Theme:** Dark background `#1e1e1e` with dot-grid pattern
- **Colors:** Blue `#74c0fc` · Green `#69db7c` · Red `#ff8787` · Yellow `#ffd43b` · Purple `#b197fc`
- **Style:** Hand-drawn sketch boxes, SVG diagrams with roughen filter, rotated cards
- **Navigation:** Arrow keys, click zones, or nav buttons
- **Zero dependencies** — pure HTML/CSS/JS, no framework

---

## 🚀 How to Use

```bash
git clone https://github.com/YOUR_USERNAME/dynamic-workflows-presentation
open dynamic-workflows-presentation/Dynamic_Workflows_Presentation.html
```

**Controls:**
- `→` / `Space` / Click right side → Next slide
- `←` / Click left side → Previous slide
- `Home` → First slide
- `End` → Last slide

---

## 📁 File Structure

```
dynamic-workflows-presentation/
├── Dynamic_Workflows_Presentation.html   # Full 15-slide presentation
└── screenshots/
    ├── slide1-title.png                  # Title slide preview
    └── slide2-comparison.png             # Comparison table preview
```

---

## 💡 The Cheat Sheet (Slide 15)

| Situation | Use |
|---|---|
| One quick thing | Just ask |
| A thing you repeat | **Skill** |
| A messy side task | **Subagent** |
| A small crew that talks | **Agent Team** |
| Keep going till it's true | **/goal** |
| A giant parallel job | **Workflow** *(watch the bill)* |
| Plug into your apps | **MCP** *(alongside any of these)* |

---

*Created by **Alae Eddine** – KI Architekt · Claude Code Specialist · AI Automation Expert*

[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-CC785C?style=flat)](https://claude.ai/code)
[![Opus 4.8](https://img.shields.io/badge/Model-Opus%204.8-8B5CF6?style=flat)](https://anthropic.com)
[![HTML](https://img.shields.io/badge/Format-HTML%20Presentation-E34F26?style=flat)](https://developer.mozilla.org/en-US/docs/Web/HTML)
