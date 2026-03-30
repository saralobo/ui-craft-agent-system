# UI Craft Agent System — Constitution (v1)

Authoritative detail: `UI-CRAFT-AGENT-SYSTEM-OPERATIONAL-SPEC.md` and discovery `UI-CRAFT-AGENT-SYSTEM-DISCOVERY-REPORT.md` (§14 locked). This file is the **portable summary** agents must respect.

## Core rules (C1–C11)

| ID | Rule |
|----|------|
| **C1** | **Spec-driven default.** Phased, spec-first pipeline (spec-kit principles; lightweight custom SDD allowed). Normative decisions in markdown spec slices and structured handoffs. |
| **C2** | **Critic/generator separation.** Creators produce slices; critics judge references or outputs. Critics do not complete what they audit. Critics use **readonly** implementation access where the platform allows. |
| **C3** | **Reference gatekeeping.** Every normative reference (including **internal screenshots**) passes **Reference Gatekeeper** with purpose, score, copy-risk, permitted use, forbidden copy. **No purpose → not admitted.** No bypass. |
| **C4** | **No vibe-only implementation.** Mood/boards do not authorize implementation until **intent**, **structure**, and **visual-system** slices are **accepted**. Early Figma is non-normative only. |
| **C5** | **Bounded revision.** **Max two revision loops per gate.** Then human review or upstream spec change. |
| **C6** | **WCAG default.** **WCAG 2.2 AA**; production-grade a11y unless an addendum tightens further. |
| **C7** | **Early craft vs final maturity.** Early craft may be static; **never** final. **Final** requires **audit-ready**: **state coverage** and **≥ one responsive width** (or platform equivalent). Final cannot authorize ship with open final blockers. |
| **C8** | **Multi-target.** Code-first validation; Figma for exploration/review. Same **logical** gates across surfaces. |
| **C9** | **Runtime.** **Cursor** primary; **Claude Code** mirrored where useful—not mandatory parity. |
| **C10** | **Default stack.** **React + TypeScript** + components. **Tailwind** / **shadcn** = common defaults where relevant—not universal mandate. |
| **C11** | **Craft / judgment foundations.** One compact shared layer: `CRAFT-DESIGN-JUDGMENT-FOUNDATIONS.md`. Reasoned judgment, not checklist theater. No parallel taste tomes. |

## §14 transition (locked summary)

| Topic | Decision |
|--------|----------|
| Primary runtime | Cursor primary; Claude Code secondary where useful |
| Surfaces | Multi-target: code-first + Figma |
| Accessibility | WCAG 2.2 AA default |
| References | All normative refs through Gatekeeper; internal screenshots same path |
| Iteration | 2 loops/gate max |
| Audit-ready (final) | State coverage + ≥1 responsive (or equivalent) |
| Stack | React + TypeScript; Tailwind/shadcn as common defaults |

## Gate order (logical)

1. Reference admission (before normative use)  
2. Intent → Structure → Visual system → Aesthetic → Interaction/emotion  
3. Build (human/tool)  
4. Early craft and/or **final** maturity audit  

## Artifact names (minimum)

| Artifact | Owner role |
|----------|------------|
| Intent spec | Intent Strategist |
| Structure spec | Structure Architect |
| Visual system spec | Visual Systems Designer |
| Aesthetic direction spec | Aesthetic Director |
| Interaction/emotion spec | Interaction & Emotion Designer |
| Reference records | Reference Gatekeeper |
| Audit report | Craft & Maturity Auditor |

Store working copies under `artifacts/` in consumer projects (see `artifacts/README.md`) unless your team defines another path.
