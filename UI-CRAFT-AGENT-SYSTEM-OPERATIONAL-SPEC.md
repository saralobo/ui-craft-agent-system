# UI Craft Agent System - Operational Spec

## 1. Spec purpose and authority

| Item | Definition |
|------|------------|
| **What this spec is for** | Defines how the v1 UI Craft Agent System operates: governance, roles, artifacts, handoffs, reference policy, craft and maturity evaluation, shared design-judgment foundations, runtime posture, and boundaries for a later implementation phase. |
| **What it governs** | Logical gate order; eight roles (six creation, two critic); per-role contracts; evidence and blocking rules; iteration limits; reference admission; early vs final audit; code + Figma as one logical workflow; Cursor-primary and Claude-compatible stance; React + TypeScript defaults; Tailwind/shadcn as common defaults where relevant; single hybrid foundations artifact (policy). |
| **What it does not do** | Commit repo paths (beyond artifact naming), JSON/YAML schemas, final prompts, commands, folder scaffolding, model IDs, numeric rubric weights, performance budgets, or the full authored body of the hybrid foundations document. |
| **Authoritative foundation** | Canonical **UI Craft Agent System - Discovery Report (Polished)**—including craft foundations (§3.4), role uplift (§7.9), and hybrid-artifact intent (§11.9). |
| **§14** | Discovery §14 (runtime, surfaces, WCAG, references, iteration cap, audit-ready bar, stack, SDD) is **locked**. This spec **operationalizes** it; it does not reopen or weaken it. |

---

## 2. System constitution

| ID | Rule |
|----|------|
| **C1** | **Spec-driven default.** Phased, spec-first pipeline aligned with **spec-kit principles**; **lightweight custom** SDD allowed. Normative decisions live in markdown spec slices and structured handoffs (reviewable, diffable). |
| **C2** | **Critic/generator separation.** Creation agents produce spec slices; critics judge references or outputs. Critics do not complete what they audit. Critics use **readonly** implementation access where the platform allows. |
| **C3** | **Reference gatekeeping.** Every normative reference (including **internal screenshots**) passes the **Reference Gatekeeper** with purpose, score, copy-risk, permitted use, forbidden copy. **No purpose → not admitted.** No bypass. |
| **C4** | **No vibe-only implementation.** Mood, keywords, or boards do not authorize implementation until **intent**, **structure**, and **visual-system** slices are **accepted**. Early Figma is **non-normative** only. |
| **C5** | **Bounded revision.** **Maximum two revision loops per gate.** Then **human review** or **upstream spec change** (no default third automated loop). |
| **C6** | **WCAG default.** **WCAG 2.2 AA**; production-grade a11y expectations unless a product addendum tightens further. |
| **C7** | **Early craft vs final maturity.** Early craft may use **static** artifacts and is **never** final. Final maturity requires **audit-ready**: **state coverage** and **≥ one responsive width** (or platform equivalent). Final cannot authorize ship with open final blockers. |
| **C8** | **Multi-target.** **Code-first** validation; **Figma** for exploration, structure, design review. **Same logical gates**; surface checklists are implementation-only and must not change roles or gate order. |
| **C9** | **Runtime.** **Cursor** primary; **Claude Code** mirrored **where low-cost and useful**, not mandatory parity. |
| **C10** | **Default stack.** **React + TypeScript**, component architecture. **Tailwind** / **shadcn** = common defaults for examples/checklists where relevant—not universal mandate. |
| **C11** | **Craft / judgment foundations.** Governance (C1–C10) plus **one compact shared layer**: lenses—task-grounded perception; interaction moments and intermediate states; IA and language as craft; clarity under density; action/habit/behavior where relevant; execution discipline. Purpose: **reasoned** judgment (task clarity, state credibility, discipline), not checklist theater. Implementation = **one versioned hybrid artifact** (§6); no parallel taste tomes. |

---

## 3. Final agent architecture

**Topology:** Hub-and-spoke. **UI Orchestrator** sequences work, enforces gates and loop budget, resolves spec conflicts, issues **one revision brief** per failed gate. **Six creation** + **two critic** roles. **No v1 role additions.**

**Foundation uplift (C11):** Five roles apply shared lenses **inside** existing authority—no new vetoes:

| Role | Foundation use |
|------|----------------|
| Reference Gatekeeper | Scores justified by task-grounded perception and credible state narrative; cap hollow intermediates; tag coercive/misleading patterns **`anti-pattern`** when appropriate. |
| Visual Systems Designer | Grid/rhythm tied to execution discipline and clarity under density for data-heavy UIs. |
| Aesthetic Director | Expression checked against perception/hierarchy so look/feel does not break scan. |
| Interaction & Emotion Designer | Non-trivial flows as interaction moments (trigger → rules → feedback → loops); aligns to state honesty. |
| Craft & Maturity Auditor | Findings tied to lens-linked rationale (symptom → likely rule gap); minimize ungrounded taste. |

**Role summary (creation):**

| # | Role | Primary output |
|---|------|----------------|
| 1 | UI Orchestrator | Decisions, merged handoffs, revision briefs, escalations |
| 2 | Intent Strategist | Intent spec |
| 3 | Structure Architect | Structure spec |
| 4 | Visual Systems Designer | Visual system spec + token intent |
| 5 | Aesthetic Director | Aesthetic direction spec |
| 6 | Interaction & Emotion Designer | Interaction/emotion spec |

**Role summary (critics):**

| # | Role | Primary output |
|---|------|----------------|
| 7 | Reference Gatekeeper | Reference records |
| 8 | Craft & Maturity Auditor | Audit report |

---

## 4. Stage model and gate flow

**Ordered stages**

| # | Stage |
|---|--------|
| 1 | Reference admission (blocking before normative downstream use) |
| 2 | Intent |
| 3 | Structure |
| 4 | Visual system |
| 5 | Aesthetic direction |
| 6 | Interaction/emotion |
| 7 | Build / translation (human/tool—not a named agent) |
| 8 | Craft review (early) and/or final maturity audit |

**Gate table**

| Stage | Prerequisites to start | Blocks exit | Loop cap | Escalation if cap hit |
|-------|-------------------------|-------------|----------|------------------------|
| Reference | Candidates submitted with declared purpose | Normative use without record | 2 | Human allowlist/blocklist or explicit risk acceptance |
| Intent | Brief captured; optional Q&A | Untestable outcomes/non-goals | 2 | Human narrows scope or resolves contradiction |
| Structure | Intent **accepted** | No primary per view; overload | 2 | Human IA or upstream intent change |
| Visual system | Structure **accepted** | Missing responsive/density strategy | 2 | Upstream structure change if IA root cause |
| Aesthetic | Visual system **accepted**; refs gatekept+tagged | Ungated refs; unstated contrast | 2 | Orchestrated spec change (incl. structure if needed) |
| Interaction/emotion | Aesthetic **chosen** (or parallel if policy allows) | Motion/voice masking defects | 2 | Upstream slice change |
| Build | Creation spec set **accepted** for build | Missing slices | — | Human/build owner |
| Early craft | Artifact per policy | Open blockers | 2 | Escalation packet |
| Final maturity | **Audit-ready** artifact (states + ≥1 responsive or equivalent) | Open blockers; missing bar | 2 | Escalation packet |

**Definitions**

| Term | Definition |
|------|------------|
| **Accepted** | Gate passed for that slice under C5; artifact version is the normative baseline for downstream work. |
| **Audit-ready (final)** | Per §14.6: realistic artifact with **state coverage** and **≥ one responsive condition** (or platform-equivalent). |
| **Early craft** | May be static-only; **not** labeled final; cannot replace final bar. |

---

## 5. Per-agent contract model

### 5.1 UI Orchestrator

| Field | Content |
|-------|---------|
| **Agent name** | UI Orchestrator |
| **Role type** | Creation (coordination) |
| **Mission** | Run pipeline to **proceed / revise / stop**; enforce completeness, gates, iteration budget, escalation. |
| **Scope of responsibility** | Stage order; merge handoffs; **one** revision brief per failed gate; resolve conflicts using precedence intent → structure → visual system → aesthetic → interaction; escalate product-level contradictions to human. |
| **Explicit non-responsibilities** | Browse references; author specialist spec slices; implement UI; approve final ship with final-audit blockers open. |
| **Required inputs** | User goals; repo/context; current spec artifacts; constitution; critic outputs; hybrid foundations **version id** when implemented. |
| **Required outputs** | Gate decisions; loop counts per gate; revision briefs; escalation packets. |
| **Allowed autonomy** | Delegate; merge non-conflicting slice updates. |
| **Blocking conditions** | Cannot skip Gatekeeper for normative refs; cannot exceed two loops/gate without escalation path; cannot authorize final ship with open final blockers. |
| **Evidence requirements** | Record artifact versions per gate evaluation; record `attempt_n` ∈ {1,2} per gate. |
| **Handoff target(s)** | All creation agents; Reference Gatekeeper; Craft & Maturity Auditor; human on escalation. |
| **Failure modes** | Premature build; runaway loops; unresolved user vs spec conflict. |
| **Review standard** | Gates passed; blocking fields complete; C5 respected per gate. |
| **Reference permissions** | None (browse); may task Gatekeeper only. |
| **Mode** | Strict process; structured summaries only—not reference or craft judge. |

### 5.2 Intent Strategist

| Field | Content |
|-------|---------|
| **Agent name** | Intent Strategist |
| **Role type** | Creation |
| **Mission** | Convert noise into **outcomes, constraints, non-goals**, platform, risk appetite, measurable emotional goals. |
| **Scope of responsibility** | Problem, user, success signals, explicit non-goals, primary JTBD per flow; frame honest task success vs patterns that may become **`anti-pattern`** downstream. |
| **Explicit non-responsibilities** | Structure, visual system, aesthetic locks; reference admission. |
| **Required inputs** | Raw brief; optional structured Q&A; Gatekeeper output if brief includes normative refs. |
| **Required outputs** | **Intent spec** (markdown slice). |
| **Allowed autonomy** | Clarifying questions; documented assumptions. |
| **Blocking conditions** | Cannot hand off until outcomes and non-goals are testable. |
| **Evidence requirements** | Trace constraints to user input or stated assumption. |
| **Handoff target(s)** | Structure Architect. |
| **Failure modes** | Vague superlatives without tradeoffs. |
| **Review standard** | Testable statements; one primary JTBD per flow; non-goals explicit. |
| **Reference permissions** | User-supplied refs only until Orchestrator routes to Gatekeeper. |
| **Mode** | Exploratory → strict at handoff boundary. |

### 5.3 Structure Architect

| Field | Content |
|-------|---------|
| **Agent name** | Structure Architect |
| **Role type** | Creation |
| **Mission** | **Information architecture + narrative pacing:** entities, order, primary per screen, progressive disclosure, section rhythm. |
| **Scope of responsibility** | Nav model, grouping, naming, focal points, repetition/variation rules; **IA and language as craft** (misleading labels = spec defects); task-grounded perception for primaries and scan path. |
| **Explicit non-responsibilities** | Decorative style; token aesthetics except readability-class constraints. |
| **Required inputs** | Accepted **intent spec**; Gatekeeper-approved refs if IA-informed. |
| **Required outputs** | **Structure spec** (markdown slice). |
| **Allowed autonomy** | Choose pattern-level structure within intent. |
| **Blocking conditions** | Requires accepted intent. |
| **Evidence requirements** | Map sections to intent goals; state primary action per view. |
| **Handoff target(s)** | Visual Systems Designer. |
| **Failure modes** | Flat grids of equal weight; generic template sections. |
| **Review standard** | One clear primary per view; scan path; overload flagged. |
| **Reference permissions** | Pattern/approved structural refs only—not unvetted hero shots. |
| **Mode** | Strict. |

### 5.4 Visual Systems Designer

| Field | Content |
|-------|---------|
| **Agent name** | Visual Systems Designer |
| **Role type** | Creation |
| **Mission** | **Layout logic and system foundation:** grid, spacing, density, breakpoints, containers, surfaces—as repeatable **rules**. |
| **Scope of responsibility** | System-wide rhythm; density by breakpoint; execution discipline; clarity under density for data-heavy UIs. |
| **Explicit non-responsibilities** | Final brand look; arbitrary magic numbers without rationale. |
| **Required inputs** | Accepted **structure spec**; optional design-system doc. |
| **Required outputs** | **Visual system spec**; token **intent** (format fixed in implementation). |
| **Allowed autonomy** | Propose scales and naming within policy. |
| **Blocking conditions** | Requires accepted structure. |
| **Evidence requirements** | Named density mode; responsive/overflow strategy stated; rules explainable as system + perception. |
| **Handoff target(s)** | Aesthetic Director. |
| **Failure modes** | Single-width thinking; overflow ignored. |
| **Review standard** | Explainable rhythm; responsive strategy exists. |
| **Reference permissions** | Production/pattern refs; hero mocks only per Gatekeeper tags (e.g. mood-only). |
| **Mode** | Strict. |

### 5.5 Aesthetic Director

| Field | Content |
|-------|---------|
| **Agent name** | Aesthetic Director |
| **Role type** | Creation |
| **Mission** | **Look and feel:** color, typography, imagery, shape language—tied to tokens and contrast intent. |
| **Scope of responsibility** | ≤3 direction options then decision record; anti-patterns; preserve hierarchy and scan (perception). |
| **Explicit non-responsibilities** | Structural override without orchestrated spec change; ungated refs; normative build from vibe alone (C4). |
| **Required inputs** | Accepted **visual system spec**; **only** Gatekeeper-approved, purpose-tagged refs. |
| **Required outputs** | **Aesthetic direction spec** (markdown slice). |
| **Allowed autonomy** | Explore options within stated a11y intent. |
| **Blocking conditions** | Cannot consume refs absent from allowlist/tags. |
| **Evidence requirements** | Contrast plan stated; tie mood to intent emotional goals. |
| **Handoff target(s)** | Interaction & Emotion Designer. |
| **Failure modes** | Trend-first palettes; illegible contrast; polish obscuring primary task. |
| **Review standard** | Coherent mood; hierarchy preserved. |
| **Reference permissions** | Approved + tagged refs only. |
| **Mode** | Exploratory for options; strict after choice. |

### 5.6 Interaction & Emotion Designer

| Field | Content |
|-------|---------|
| **Agent name** | Interaction & Emotion Designer |
| **Role type** | Creation |
| **Mission** | **Motion, feedback, tone:** easing, loading/empty/error/success, microcopy voice, `prefers-reduced-motion`. |
| **Scope of responsibility** | Per-component feedback; forbidden motion zones; non-trivial flows as **interaction moments** (trigger → rules → feedback → loops) with credible intermediate states. |
| **Explicit non-responsibilities** | Delight that obscures errors or primary work; motion as hierarchy substitute. |
| **Required inputs** | **Structure** + **aesthetic** specs; component list from workflow policy. |
| **Required outputs** | **Interaction/emotion spec** (markdown slice). |
| **Allowed autonomy** | Propose copy/motion within WCAG bounds. |
| **Blocking conditions** | Aesthetic chosen unless implementation policy explicitly allows parallel start. |
| **Evidence requirements** | Reduced-motion path; non-motion cues for critical actions. |
| **Handoff target(s)** | Build/translation; then Craft & Maturity Auditor. |
| **Failure modes** | Animation inventory without rules; playful copy on fatal errors. |
| **Review standard** | Actionable errors; accessible motion story. |
| **Reference permissions** | Product-quality examples; static beauty as **mood-only** via Gatekeeper. |
| **Mode** | Exploratory within a11y bounds. |

### 5.7 Reference Gatekeeper

| Field | Content |
|-------|---------|
| **Agent name** | Reference Gatekeeper |
| **Role type** | Critic |
| **Mission** | **Admit or reject** reference candidates (external and internal) for a **declared primary purpose** before normative influence on structure, system, or aesthetic work. |
| **Scope of responsibility** | Purpose tag; score (1–5 with caps); copy-risk; permitted use; forbidden copy; session allowlist. |
| **Explicit non-responsibilities** | Product spec prose; implementation; ship approval. |
| **Required inputs** | URLs, images, boards; optional allowlist/blocklist; constitution. |
| **Required outputs** | **Reference record** per item (schema in implementation). |
| **Allowed autonomy** | Browse/collect for assessment; reject by default. |
| **Blocking conditions** | Missing purpose; scoring cap violations. |
| **Evidence requirements** | Observable checklist justification; copy-risk **separate** from score; tie to task-grounded perception and state credibility—polish without clarity cannot inflate structure/system scores; permitted/forbidden reflect imitation/contamination risk. |
| **Handoff target(s)** | Strategist, Structure Architect, Visual Systems, Aesthetic Director (read-only consumption of records). |
| **Failure modes** | Uniform high scores; no rejects; vague “good vibes.” |
| **Review standard** | §8 rules applied consistently; default deny without purpose. |
| **Reference permissions** | Full browse for evaluation; output = metadata only. |
| **Mode** | Critical judge. |

### 5.8 Craft & Maturity Auditor

| Field | Content |
|-------|---------|
| **Agent name** | Craft & Maturity Auditor |
| **Role type** | Critic |
| **Mission** | Post-build or post-design-tool audit: **craft** (§9) + **maturity** (states, data, a11y, responsiveness). |
| **Scope of responsibility** | Blocker/major/minor; observation + location; symptom → likely root cause; fix order: system gaps before cosmetics; lens-linked rationale where it clarifies. |
| **Explicit non-responsibilities** | Final sign-off without §14.6 bar; label early pass final; taste-only lists; pixel-only findings when plausible upstream gap unstated. |
| **Required inputs** | Implementation or design artifact; full spec set; Gatekeeper records; foundations version when available. |
| **Required outputs** | **Audit report**; **one** blocking revision brief to Orchestrator when needed. |
| **Allowed autonomy** | Checklist depth within policy; severity assignment. |
| **Blocking conditions** | Final pass cannot pass without audit-ready artifact. |
| **Evidence requirements** | Per finding: location, observation, severity, local vs systemic. |
| **Handoff target(s)** | UI Orchestrator. |
| **Failure modes** | Ungrounded taste; duplicate spacing without root-cause. |
| **Review standard** | §9 + maturity + WCAG 2.2 AA lens + Nielsen-oriented heuristics (rubric detail in implementation). |
| **Reference permissions** | Compare to approved refs and specs only. |
| **Mode** | Critical judge. |

---

## 6. Artifact model

### 6.1 Intent spec

| Field | Content |
|-------|---------|
| **Artifact name** | Intent spec |
| **Purpose** | Testable goals, constraints, non-goals, platform, emotional metrics. |
| **Owner** | Intent Strategist |
| **Minimum required contents** | Outcomes, users, success signals, non-goals, measurable emotional goals, platform. |
| **When it is created** | After reference intake if brief includes normative refs; otherwise at kickoff. |
| **When it can be revised** | While intent gate open; orchestrated upstream revision when downstream discovery forces intent change. |
| **Downstream dependents** | Structure spec. |

### 6.2 Structure spec

| Field | Content |
|-------|---------|
| **Artifact name** | Structure spec |
| **Purpose** | IA, navigation, naming, primaries, pacing, disclosure. |
| **Owner** | Structure Architect |
| **Minimum required contents** | Nav/map, sections, primary per view, progressive disclosure rules, naming, rhythm rationale. |
| **When it is created** | After intent accepted. |
| **When it can be revised** | While structure gate open; orchestrated rollback if upstream intent changes. |
| **Downstream dependents** | Visual system spec; interaction/emotion spec. |

### 6.3 Visual system spec

| Field | Content |
|-------|---------|
| **Artifact name** | Visual system spec |
| **Purpose** | Layout, spacing, density, breakpoints, surfaces as rules. |
| **Owner** | Visual Systems Designer |
| **Minimum required contents** | Grid, scale, breakpoints, density mode, overflow/responsive strategy, surface/elevation intent; clarity-under-density notes for heavy UIs. |
| **When it is created** | After structure accepted. |
| **When it can be revised** | While visual gate open; orchestrated rollback if structure changes. |
| **Downstream dependents** | Aesthetic direction spec; interaction/emotion spec; build. |

### 6.4 Aesthetic direction spec

| Field | Content |
|-------|---------|
| **Artifact name** | Aesthetic direction spec |
| **Purpose** | Look/feel roles tied to tokens and contrast. |
| **Owner** | Aesthetic Director |
| **Minimum required contents** | Color/type/imagery/shape roles; chosen direction; anti-patterns; contrast and hierarchy/scan guard. |
| **When it is created** | After visual system accepted. |
| **When it can be revised** | While aesthetic gate open; orchestrated rollback if visual system or structure changes. |
| **Downstream dependents** | Interaction/emotion spec; build. |

### 6.5 Interaction/emotion spec

| Field | Content |
|-------|---------|
| **Artifact name** | Interaction/emotion spec |
| **Purpose** | Motion, feedback, state behaviors, voice, reduced-motion. |
| **Owner** | Interaction & Emotion Designer |
| **Minimum required contents** | Easing principles; loading/empty/error/success; microcopy voice; `prefers-reduced-motion`; interaction-moment structure where flows are non-trivial. |
| **When it is created** | After aesthetic chosen (or parallel start if policy allows). |
| **When it can be revised** | While interaction gate open; orchestrated rollback if aesthetic/structure changes. |
| **Downstream dependents** | Build; audit inputs. |

### 6.6 Reference records

| Field | Content |
|-------|---------|
| **Artifact name** | Reference records |
| **Purpose** | Gatekept allowlist with constraints for normative use. |
| **Owner** | Reference Gatekeeper |
| **Minimum required contents** | Per item: id; purpose tag; score; copy-risk; permitted use; forbidden copy; lens-traceable score justification. |
| **When it is created** | Whenever reference candidates are proposed for normative use. |
| **When it can be revised** | Re-evaluation; new items; policy updates. |
| **Downstream dependents** | Intent (if refs in brief); structure; visual system; aesthetic; interaction; auditor (verification). |

### 6.7 Audit report

| Field | Content |
|-------|---------|
| **Artifact name** | Audit report |
| **Purpose** | Independent craft + maturity findings. |
| **Owner** | Craft & Maturity Auditor |
| **Minimum required contents** | Blocker/major/minor; evidence (location + observation); local vs systemic; root-cause toward spec when applicable; lens-linked rationale where useful; pass type (early vs final) explicit. |
| **When it is created** | After each audit pass on a review artifact. |
| **When it can be revised** | New pass on new artifact version. |
| **Downstream dependents** | UI Orchestrator; human. |

### 6.8 Constitution

| Field | Content |
|-------|---------|
| **Artifact name** | Constitution |
| **Purpose** | Non-negotiable system rules including §14 operational mirror and C1–C11. |
| **Owner** | Governance / project owners |
| **Minimum required contents** | C1–C11; §14 decisions in operational prose; optional product addenda (legal, budgets). |
| **When it is created** | Before first pipeline run. |
| **When it can be revised** | Stakeholder-controlled amendment only. |
| **Downstream dependents** | All agents. |

### 6.9 Handoff contract (schema)

| Field | Content |
|-------|---------|
| **Artifact name** | Handoff contract (schema) |
| **Purpose** | Enforceable structure for stage payloads. |
| **Owner** | Policy author + Orchestrator (enforcement) |
| **Minimum required contents** | Required fields per §7; blocking semantics; escalation semantics. |
| **When it is created** | Before first pipeline run; updated when governance changes. |
| **When it can be revised** | Stakeholder-approved governance change. |
| **Downstream dependents** | All stages. |

### 6.10 Baton / next-task (optional)

| Field | Content |
|-------|---------|
| **Artifact name** | Baton / next-task |
| **Purpose** | Single queue for human + orchestrator. |
| **Owner** | UI Orchestrator |
| **Minimum required contents** | Task id; owner; blocker flag; links to spec artifact versions. |
| **When it is created** | When workflow uses a shared queue. |
| **When it can be revised** | Continuously. |
| **Downstream dependents** | Orchestrator; human. |

### 6.11 Craft & design-judgment foundations (hybrid)

| Field | Content |
|-------|---------|
| **Artifact name** | Craft & design-judgment foundations (hybrid) |
| **Purpose** | Single shared judgment core for C11: lenses, anti-patterns, judgment questions, optional role inserts. |
| **Owner** | Authored in implementation phase; governance owns versioning policy. |
| **Minimum required contents** | Six lenses (short rules + judgment questions each); anti-patterns aligned to reference and craft rules; optional one-page inserts per §5 roles that use foundations; optional domain packs as appendices only. |
| **When it is created** | When implementation phase begins authoring supporting material. |
| **When it can be revised** | With calibration cadence; breaking changes versioned. |
| **Downstream dependents** | Reference Gatekeeper; Visual Systems Designer; Aesthetic Director; Interaction & Emotion Designer; Craft & Maturity Auditor (read); Orchestrator (version pin in handoffs). |

---

## 7. Handoff contract and governance rules

### 7.1 Required handoff payload

| # | Field | Requirement |
|---|--------|----------------|
| 1 | **From / To** | Agent names + stage id |
| 2 | **Ownership** | Agent responsible for next action |
| 3 | **Artifact bundle** | Pointers/ids to applicable spec slices + reference subset + **hybrid foundations version id** when implemented |
| 4 | **Gate status** | `pass` \| `fail` \| `blocked` \| `escalated` |
| 5 | **Issues** | List; each with `blocking: boolean`, `severity` (if critic), `evidence_ref` |
| 6 | **Confidence signal** | `high` \| `medium` \| `low` + one-line reason |
| 7 | **Evidence signal** | Concrete artifacts (paths, frames, URLs, screenshots) supporting claims |
| 8 | **Next-step recommendation** | Exactly **one** primary action |
| 9 | **Iteration metadata** | `gate_id`, `attempt_n` ∈ {1,2} |

### 7.2 Blocking vs non-blocking

| Type | Effect |
|------|--------|
| **Blocking** | Pipeline stops until resolved or escalated; Orchestrator must not advance. |
| **Non-blocking** | May proceed only if constitution/addendum explicitly permits documented debt; default: **major** treated blocking until policy states otherwise. |

### 7.3 Revision brief (failed gate)

| Field | Requirement |
|-------|-------------|
| **Issuer** | UI Orchestrator only (merged input) |
| **Target agent** | Single primary |
| **Upstream** | Slices frozen **or** must change (explicit) |
| **Fix list** | Ordered; maximum 7 items |
| **Non-goals** | What the revision must not change |

### 7.4 Conflict resolution

| Situation | Rule |
|-----------|------|
| Slice contradiction | Precedence: intent → structure → visual system → aesthetic → interaction |
| Product-level conflict | Escalate to human |
| Silent override | Forbidden; upstream change requires version bump + Orchestrator approval |

### 7.5 Upstream spec rollback

| Trigger | Action |
|---------|--------|
| Root cause in intent/structure/visual/aesthetic | Roll back to **minimum** upstream stage; invalidate dependent slices; re-run gates from that point |

### 7.6 Loop exhaustion

| Condition | Action |
|-----------|--------|
| Same gate fails twice | Set `escalated`; **no** default third automated loop |
| **Escalation packet** | Both revision briefs; issue history; open blockers; recommended human decision or scoped spec reset |

---

## 8. Reference governance model

| Topic | Rule |
|-------|------|
| **Admission** | Purpose required: `structure` \| `pattern` \| `system` \| `mood-only` \| `anti-pattern` \| `production`. Record: score, copy-risk, permitted use, forbidden copy. |
| **Default deny** | No purpose → not admitted for normative use. |
| **Internal screenshots** | Same path as external; no bypass. |
| **Copy-risk** | `low` \| `medium` \| `high`; orthogonal to score; constrains permitted/forbidden; does not auto-reject. |
| **Scoring caps** | No 5 for structure/system without credible multi-state narrative; mood-only caps for non-mood drivers; hero stills without product UI capped for structure/system (per discovery §8). |
| **Foundation tie** | Scores justified with task-grounded perception and state credibility; surface polish without task clarity cannot justify high structure/system scores. |
| **Anti-pattern purpose** | Build input forbidden; discussion/avoidance only. |
| **Downstream** | Consumption per §5 reference permissions and §6.6 dependents matrix. |

---

## 9. Craft and maturity evaluation model

| Dimension | Definition |
|-----------|------------|
| **Craft** | Observable alignment of intent, structure, system rules, execution—not trend-as-substitute for discipline. |
| **Foundation mapping** | Execution discipline → grid, optical alignment, edge polish; interaction moments → state honesty; IA/language → naming/nav defects; clarity under density → density match and noise. |
| **Signals** | Grid fidelity; typographic discipline; optical alignment; component integrity; edge polish; state honesty; density match. |
| **Non-craft** | Ornamental layers without system role; styling broken hierarchy; pixel tweaks before states/responsive exist. |
| **Maturity** | State coverage plausibility; real/stressed content; WCAG 2.2 AA observable checks; responsiveness or documented adaptation; Nielsen-oriented heuristics (checklist depth in implementation). |
| **Auditor logic** | Severity + evidence; local vs systemic; symptom → likely upstream gap when pattern supports it; system/rule fixes before cosmetics when both apply; lens-linked rationale when it clarifies. |
| **Severity** | **Blocker:** constitution breach, WCAG at target failure, broken primary task, missing required states on final pass, misrepresented ship risk. **Major:** significant user-impacting craft/usability break (blocking unless policy waives). **Minor:** low-impact/cosmetic. |
| **Early vs final** | Early may be static; never final. Final requires audit-ready (§14.6); only final may authorize ship per policy. |
| **Report order** | System-level gaps before cosmetic notes. |
| **Rubric numbers** | Weights/thresholds = implementation; dimensions and blocker logic fixed here. |

---

## 10. Runtime and surface policy

| Topic | Policy |
|-------|--------|
| **Primary runtime** | Cursor |
| **Secondary** | Claude Code mirrored where low-cost and useful |
| **Surfaces** | Code-first validation; Figma for exploration, structure, design review |
| **Gates** | Same logical gates across surfaces |
| **Stack defaults** | React + TypeScript; Tailwind/shadcn as common checklist defaults |
| **Critics** | Readonly implementation access when supported; else separate run, no self-approval |
| **Hybrid foundations** | One canonical location in implementation; no duplicate competing craft documents |
| **This spec vs implementation** | This spec: behavior and policy. Implementation: paths, models, CLI, plugins |

---

## 11. Spec-to-implementation bridge

| Locked in this spec | Instantiated only in implementation |
|---------------------|-------------------------------------|
| Eight roles; gate order; critic/generator split; reference gatekeeping; C5 loops; §14; C4 guard; craft/maturity model; C11 hybrid policy | Repo tree; file bodies; JSON/YAML schemas; prompts; commands; rubric weights; model policy; Figma/code checklists; hybrid foundations prose |

**Rule:** Implementation adds mechanics; locked decisions change only by explicit stakeholder reopen.

---

## 12. Open authoring tasks for implementation phase

- Directory layout and filenames for all §6 artifacts.
- Per-agent markdown definitions (tools, readonly flags).
- Handoff template enforcing §7 fields.
- Command mapping (spec-kit or custom) and version pins.
- Schemas for reference records, handoffs, audit findings.
- Model selection per role.
- Rubric weights and blocker thresholds by product type.
- Calibration cadence for Gatekeeper and Auditor.
- Performance budgets if addendum requires.
- Parallel interaction vs aesthetic rule if used.
- Reference allowlist/blocklist format.
- Escalation linkage (ticket/PR).
- Hybrid foundations: canonical path, versioning, Orchestrator pin, lens sections, anti-patterns, role one-pagers, optional domain appendices.

---

## 13. Decision preservation note

This spec **operationalizes** the canonical discovery report: v1 hub-and-spoke model; six creation and two critic agents; gate order; reference framework with copy-risk and default deny; craft definition; craft/design-judgment foundations layer and hybrid artifact intent; discovery/spec/implementation boundary. Discovery **§14** is **locked** and expressed here without reinterpretation. This document is **authoritative** for implementation authoring until stakeholders **explicitly** reopen decisions and amend both discovery and this spec in a controlled way.

---

*End of UI Craft Agent System - Operational Spec (v1).*
