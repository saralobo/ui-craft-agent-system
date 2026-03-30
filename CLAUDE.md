# CLAUDE.md — UI Craft Agent System (project)

This repo is a **reference pack** for the v1 UI Craft Agent System: constitution, operational spec, craft foundations, and **Claude Code subagents** under `.claude/agents/`.

## Your job when working in a consumer product repo

1. Copy or symlink `.claude/agents/` and point agents at this repo’s docs (or copy `CONSTITUTION.md`, `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md`, and the operational spec into the product repo).
2. Enforce **C3**: no normative reference use without Gatekeeper records.
3. Enforce **C4**: no implementation authorized from vibe alone—need accepted intent, structure, visual-system slices.
4. Enforce **C5**: at most **two** revision loops per gate, then escalate.
5. Critics stay **readonly** on implementation where possible (**C2**).

## Subagents

Run `/agents` in Claude Code to list project agents. Invoke by name, e.g.:

- “Use the **reference-gatekeeper** agent to score these URLs for `system` purpose.”
- “Use the **craft-maturity-auditor** agent on this PR diff / frame.”

## Stack defaults (C10)

React + TypeScript; Tailwind/shadcn as common examples—not mandatory for every product.

## Full contracts

See `UI-CRAFT-AGENT-SYSTEM-OPERATIONAL-SPEC.md` §5 for per-agent fields (mission, blocking conditions, handoffs).
