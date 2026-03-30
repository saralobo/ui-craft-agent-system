# AGENTS.md — UI Craft Agent System

This repository defines **eight** roles for spec-driven UI work: **six creation** agents, **two critics**. Use it from **Claude Code** (`.claude/agents/`) or **Cursor** (invoke behaviors via rules + explicit role prompts).

## When to use which agent

| Task | Agent | Invoke |
|------|--------|--------|
| Run gates, merge handoffs, one revision brief per failure | UI Orchestrator | `ui-orchestrator` |
| Outcomes, constraints, non-goals, measurable emotional goals | Intent Strategist | `intent-strategist` |
| IA, nav, naming, primary per view, pacing | Structure Architect | `structure-architect` |
| Grid, spacing, density, breakpoints, surfaces as rules | Visual Systems Designer | `visual-systems-designer` |
| Color, type, imagery, shape; contrast + hierarchy guard | Aesthetic Director | `aesthetic-director` |
| Motion, feedback, states, voice, reduced-motion | Interaction & Emotion Designer | `interaction-emotion-designer` |
| Admit/reject references; purpose, score, copy-risk | Reference Gatekeeper | `reference-gatekeeper` |
| Post-build craft + maturity audit | Craft & Maturity Auditor | `craft-maturity-auditor` |

## Required reading (repo root)

1. `CONSTITUTION.md` — C1–C11 and gate order  
2. `UI-CRAFT-AGENT-SYSTEM-OPERATIONAL-SPEC.md` — full contracts §5  
3. `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md` — shared lenses and judgment questions  

## Claude Code

Project agents live in `.claude/agents/`. After clone, open this repo in Claude Code or symlink/copy `.claude` into your product repo (see `README.md`).

## Cursor

Project rules live in `.cursor/rules/`. Pin `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md` and `CONSTITUTION.md` in chat or use **@** references when enacting a role manually.

## Reference purpose tags (Gatekeeper)

`structure` | `pattern` | `system` | `mood-only` | `anti-pattern` | `production`

**Default deny** if purpose is missing. **Copy-risk** (`low` | `medium` | `high`) is orthogonal to score.
