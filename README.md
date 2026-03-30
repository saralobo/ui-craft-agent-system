# UI Craft Agent System

Spec-driven **UI craft** agent pack for **Claude Code** and **Cursor**: eight roles (six creation + two critics), constitution-aligned gates, reference policy, and a shared **craft & judgment** layer.

## Contents

| Path | Purpose |
|------|---------|
| `CONSTITUTION.md` | C1–C11 + gate order (portable) |
| `UI-CRAFT-AGENT-SYSTEM-OPERATIONAL-SPEC.md` | Full operational spec (contracts §5) |
| `UI-CRAFT-AGENT-SYSTEM-DISCOVERY-REPORT.md` | Canonical discovery + §14 |
| `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md` | Shared lenses, questions, anti-patterns (C11) |
| `AGENTS.md` | Task → agent map (AGENTS.md standard) |
| `CLAUDE.md` | Claude Code project context |
| `.claude/agents/*.md` | **Claude Code subagents** (YAML frontmatter) |
| `.cursor/rules/ui-craft-system.mdc` | **Cursor** always-on rules for this pack |
| `artifacts/` | Placeholder convention for spec slices in consumer repos |

## Quick start — Claude Code

1. Clone this repository (or add it as a **submodule** inside your product repo).
2. Open the folder in Claude Code (or copy **only** `.claude/agents/` into your product repo’s root and copy/link the markdown governance files next to your app).
3. Run `/agents` to verify the eight agents load.
4. Invoke explicitly, e.g.: *“Use the **structure-architect** agent to draft `artifacts/structure-spec.md` from our intent spec.”*

**Project-scoped agents** are loaded from `.claude/agents/` in the repo ([Claude Code subagents](https://docs.claude.com/en/docs/claude-code/sub-agents.md)).

## Quick start — Cursor

1. Clone or submodule this repo; open it in Cursor **or** copy `.cursor/rules/ui-craft-system.mdc` plus the root `*.md` governance files into your product repo.
2. Rules in `.cursor/rules/` apply per project; `ui-craft-system.mdc` is set to **alwaysApply** so roles stay aligned with the constitution.
3. For a specific role, @-mention `CONSTITUTION.md`, `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md`, and the operational spec §5 for that role.

## Publish to GitHub

If you cloned this folder **before** `git init` was run locally, initialize and commit with **your** Git identity:

```bash
git config user.name "Your Name"
git config user.email "you@example.com"
git commit --amend --reset-author --no-edit   # only if the first commit used a placeholder author
```

From this directory (after [GitHub CLI](https://cli.github.com/) `gh auth login`):

```bash
cd /path/to/UI
git init
git add .
git commit -m "Initial commit: UI Craft Agent System pack for Claude Code and Cursor"
gh repo create ui-craft-agent-system --public --source=. --remote=origin --push
```

Or create an empty repo in the GitHub UI, then:

```bash
git init
git add .
git commit -m "Initial commit: UI Craft Agent System pack for Claude Code and Cursor"
git branch -M main
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

Replace `YOUR_USER/YOUR_REPO` with your account and repository name.

## Using this inside an application repo

Recommended patterns:

- **Submodule:** add this repo under `vendor/ui-craft-agent-system` (or similar) and symlink `vendor/ui-craft-agent-system/.claude/agents` → your project root `.claude/agents`, **or** copy the agents and docs you need.
- **Copy-once:** copy `CONSTITUTION.md`, `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md`, operational spec, and `.claude/agents/` into the app repo; track changes with your team.

Critics (`reference-gatekeeper`, `craft-maturity-auditor`) are configured **readonly** (no Write/Edit) where Claude Code supports `disallowedTools`.

## License

MIT — see `LICENSE`.
