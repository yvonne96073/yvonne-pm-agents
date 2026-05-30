# Yvonne PM Agent Collection

A personal collection of Claude Code skills and prompts built for product management learning and execution.
Designed for NYCU Global MBA students and early-career PMs transitioning into tech / AI roles.

---

## What's Inside

| Folder | Contents |
|---|---|
| `skills/` | Claude Code skills — install to use `/skill` commands in Claude Code CLI |
| `commands/` | Slash commands for Claude Code |
| `claude-ai/` | Condensed system prompts — paste directly into claude.ai Project custom instructions |

---

## Skills

### `product-playbook`
Full PM planning framework integrating 22 methodologies (JTBD, PR-FAQ, North Star, OST, Working Backwards, etc.).

Modes: Quick (30 min) / Full / Revision / Build / Feature Extension / Custom

Triggers on: "plan a feature", "product planning", "I have a product idea", "PMF", "MVP", "North Star"

---

### `product-execution-assistant`
Converts defined product direction into executable materials.

Outputs: task breakdown, RICE/ICE table, user feedback classification, meeting notes, bug triage, KPI table, release notes, QA checklist, developer handoff spec

Trigger: "進入 Product Execution Mode" or "Product Execution Assistant"

---

### `ui-ux-pro-max`
UI/UX design intelligence across 13 stacks (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui).

Covers: 67 styles, 96 palettes, 57 font pairings, 25 chart types, 99 UX guidelines

---

## Commands

| Command | Description |
|---|---|
| `/product-dev` | Generate Dev Handoff Package (CLAUDE.md + TASKS.md + TICKETS.md + ARCHITECTURE.md + setup.sh) |
| `/product-prd` | Generate PRD Engineering Package (PR-FAQ + MVP + User Story + Pre-mortem + DB Schema + UI Wireframes) |
| `/product-quick` | Quick Mode — JTBD → PR-FAQ → North Star in ~30 min |

---

## Installation (Claude Code CLI)

```bash
# Clone this repo
git clone https://github.com/yvonne96073/yvonne-pm-agents.git

# Copy skills
cp -r yvonne-pm-agents/skills/* ~/.claude/skills/

# Copy commands
cp yvonne-pm-agents/commands/* ~/.claude/commands/
```

Restart Claude Code. Skills appear in the skill list automatically.

---

## Usage in claude.ai (No CLI Required)

See [`claude-ai/README.md`](claude-ai/README.md) for instructions on pasting prompts into claude.ai Project custom instructions.

---

## About

Built by Yvonne (Peng Tzu-Han) — NYCU Global MBA
Background: Civil service → Telecom pre-sales (Fareastone) → Tech/AI strategy & PM

Focus areas: Product strategy, metrics design, PM framework application, AI-assisted product workflows
