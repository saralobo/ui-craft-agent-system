# Craft & Design-Judgment Foundations

## 1. Purpose of this artifact

This artifact is the **shared reasoning layer** for UI craft and design judgment in the v1 UI Craft Agent System. It exists because governance (constitution, contracts, gates) correctly defines **who decides**, **what must pass**, and **how iteration is bounded**—but without a compact, shared vocabulary for *why* choices help or hurt task success, agents default to vague “clean/premium” language, inflated reference scores on polish, and checklist theater.

**Gap it fills:** It translates high-yield craft knowledge into **operational lenses**, **judgment questions**, **anti-patterns**, and **reasoning hooks** so generation, critique, reference evaluation, and audit share the same interpretive backbone.

**How it differs from the discovery report:** The discovery maps architecture, roles, risks, and locks policy (including §14). It **names** the need for a foundation layer; it does **not** carry day-to-day judgment content. This document **is** that layer—usable in-session, not a phase narrative.

**How it differs from the operational spec:** The spec operationalizes gates, contracts, artifacts, and C1–C11. It **requires** one hybrid foundations artifact (C11) but does **not** replace this document’s role as the **compact interpretive core** agents cite while working.

**Relationship to agents:** Contracts stay authoritative for scope, blocking rules, and outputs. This artifact **sharpens judgment inside** those boundaries; it does not grant new vetoes or change gate order.

**What this is not:** Not a book summary, not a taste manifesto, not a second spec, and not a substitute for §8 reference mechanics or §9 craft signals.

---

## 2. How to use this artifact

- **Supports judgment; does not replace authority.** Constitution, contracts, reference records, and audit severity rules remain decisive for pass/fail and admissibility.
- **Does not override** the constitution, per-agent contracts, or gate semantics—including default deny for references, copy-risk orthogonal to score, two loops per gate, and audit-ready requirements for final maturity.
- **Shared layer for:** generating spec slices, critiquing references, auditing build/design outputs, and evaluating whether a reference is credible for a declared purpose.
- **Use as a compact lens:** Ask the judgment questions; name the relevant lens or anti-pattern in rationale when it clarifies *why* something is weak or strong. Do not treat this file as abstract inspiration or a moodboard substitute.

---

## 3. Core lenses

### 3.1 Task-grounded perception

| | |
|--|--|
| **What it means** | How users **perceive** grouping, priority, and path through a UI in service of a **specific job**—not how “balanced” a composition looks in isolation. |
| **Why it matters** | Production UI is judged by whether people can **do the task**, not by thumbnail appeal. |
| **What it helps the system judge better** | Primary vs secondary actions, scan order, preattentive cues, and whether emphasis matches **task importance**. |
| **What it prevents** | Mistaking decoration or symmetry for clarity; scoring references high because they “look designed” while hiding weak hierarchy. |
| **Which agents should care most** | Reference Gatekeeper; Structure Architect (via structure spec); Aesthetic Director; Craft & Maturity Auditor. |
| **Mistakes when absent** | Equal-weight grids; trend-led palettes that compete with the main action; audit comments that are purely stylistic. |

### 3.2 Interaction moments and intermediate states

| | |
|--|--|
| **What it means** | Non-trivial flows decomposed as **moments**: trigger → rules → feedback → loops, including **credible intermediate states** (loading, empty, error, recovery, partial success). |
| **Why it matters** | Many failures are **sequential**; hero endpoints hide broken transitions. |
| **What it helps the system judge better** | Whether motion, copy, and controls **explain state** and next steps; whether references show believable progress, not only polished end screens. |
| **What it prevents** | Approving references or specs that cannot support multi-step honesty; “delight” that obscures errors or primary work. |
| **Which agents should care most** | Interaction & Emotion Designer; Reference Gatekeeper; Craft & Maturity Auditor. |
| **Mistakes when absent** | Animation inventories without rules; missing empty/error paths; high structure/system scores for single-state mocks. |

### 3.3 Information architecture and language as craft

| | |
|--|--|
| **What it means** | **Naming, navigation, grouping, and information scent** as first-class design decisions—misleading or inconsistent labels are **craft defects**, not “copy polish later.” |
| **Why it matters** | Wrong words cause wrong actions; weak IA wastes attention before visual system can fix anything. |
| **What it helps the system judge better** | Whether nav and labels match the user’s mental model; whether primaries and sections read as **intentional** progression. |
| **What it prevents** | Treating IA issues as cosmetic; using references that teach confusing hierarchy or jargon. |
| **Which agents should care most** | Structure Architect; Reference Gatekeeper; Craft & Maturity Auditor. |
| **Mistakes when absent** | Template sections with no product-specific priority; audit findings that only tweak pixels around a labeling failure. |

### 3.4 Clarity under density

| | |
|--|--|
| **What it means** | **Legitimate density** (domain-driven data, tools, tables) held readable through typographic roles, rhythm, alignment, and noise control—versus unmanaged visual pressure. |
| **Why it matters** | Data-heavy products fail when everything screams at equal volume. |
| **What it helps the system judge better** | Density **match** to chosen mode (e.g. compact vs comfortable); whether complexity is **structured** or **piled**. |
| **What it prevents** | Penalizing necessary density without offering disciplined structure; rewarding sparse marketing layouts as “good UX” for tool UIs. |
| **Which agents should care most** | Visual Systems Designer; Reference Gatekeeper; Craft & Maturity Auditor. |
| **Mistakes when absent** | Arbitrary cramming or empty waste; toy data in references mistaken for production-grade structure. |

### 3.5 Action, habit, and behavior (where relevant)

| | |
|--|--|
| **What it means** | Whether flows support **honest task success** and appropriate user agency—calling dark patterns, nagging, or misleading defaults when they appear in references or specs (tagged `anti-pattern` where policy allows). |
| **Why it matters** | Visual craft that manipulates or obscures tradeoffs corrupts trust and downstream evaluation. |
| **What it helps the system judge better** | Friction that is **legitimate** (confirming destructive acts) vs coercive; whether “optimization” hides costs. |
| **What it prevents** | Admiring high-polish references that teach harmful patterns; vague intent that invites manipulative UI. |
| **Which agents should care most** | Intent Strategist (framing); Reference Gatekeeper; Craft & Maturity Auditor. |
| **Mistakes when absent** | Scoring manipulative patterns high for aesthetics; ignoring copy-risk and permitted use when imitation would spread bad behavior. |

### 3.6 Execution discipline and surface precision

| | |
|--|--|
| **What it means** | **Grid fidelity**, finite type roles, **optical** alignment, component integrity, truncation/overflow/baseline handling, and consistent control families—**surface precision** in service of system rules, not one-off tweaks. |
| **Why it matters** | Sloppy execution erodes trust and breaks scan even when IA is sound. |
| **What it helps the system judge better** | Whether outliers are **documented exceptions**; whether §9-style signals are met with **systemic** fixes vs random nudging. |
| **What it prevents** | Ornamental layers on broken alignment; pixel-only audit trails when the real issue is a missing spacing rule. |
| **Which agents should care most** | Visual Systems Designer; Aesthetic Director; Craft & Maturity Auditor. |
| **Mistakes when absent** | Magic numbers without rationale; duplicate spacing notes without symptom → rule-gap analysis. |

---

## 4. Judgment questions by lens

### 4.1 Task-grounded perception

- Is the **primary action obvious for the user’s task**, or merely visually emphasized?
- Does visual weight follow **job importance**, or layout convention / trend?
- In ten seconds, can a newcomer name **what to do next** on this screen?
- Does this reference show **clear primary/secondary**, or balanced blocks that obscure priority?

### 4.2 Interaction moments and intermediate states

- What is the **trigger**, **rule**, **feedback**, and **loop** for each non-trivial flow?
- Are **loading / empty / error / success** credible and consistent with the domain?
- Does motion **explain state** or only decorate it?
- Does this reference show **intermediate states**, or only a polished endpoint?

### 4.3 Information architecture and language as craft

- Do labels use **the user’s vocabulary**, or internal/system jargon?
- Is navigation **scent** strong—do users know what they will get before they click?
- Does section order reflect **intent outcomes**, or a generic template?
- Would a wrong label here **cause a wrong action**? If yes, it is structural, not “copy polish.”

### 4.4 Clarity under density

- Is this density **justified by the domain**, or unmanaged visual pressure?
- Are type roles and spacing **doing the organizing work**, or is more color/motion being added to compensate?
- Under realistic row counts / label lengths, does hierarchy **hold**?
- Does this reference use **realistic content**, or toy data that flatters the layout?

### 4.5 Action, habit, and behavior (where relevant)

- Does the flow **respect user agency** and informed choice?
- Are defaults and nudges **honest** about cost and reversibility?
- Would we be comfortable if this pattern were **scaled** across the product?
- Should this reference be tagged **`anti-pattern`** for behavior, regardless of visual quality?

### 4.6 Execution discipline and surface precision

- Do elements **snap to the declared grid and scale**, or drift with ad hoc offsets?
- Are the same semantic roles using the **same type/spacing treatment**?
- Do icons, text, and controls **line up optically** where alignment is claimed?
- Are truncation, focus, and disabled states **intentional**, not accidental defaults?

---

## 5. Anti-patterns

| Name | What it looks like | Why it is dangerous | Often missed by | Lens that catches it |
|------|-------------------|---------------------|-----------------|----------------------|
| **Surface polish without task clarity** | Beautiful type, gradients, cards—but unclear primary or scan path | Ships demos that fail real tasks; inflates reference scores | Aesthetic-first reviewers; Gatekeeper if not lens-tied | Task-grounded perception |
| **Hero-shot references, no state credibility** | Marketing stills or single perfect frame; no errors, loading, or edge content | Teaches layout that collapses in production; violates multi-state expectations for high structure/system scores | Teams hungry for “inspiration” | Interaction moments; clarity under density |
| **Expressive UI that breaks scan path** | Loud color/motion/illustration competing with the job | Slows task completion; masks broken IA | Aesthetic Director without perception check | Task-grounded perception |
| **Dense UI without information discipline** | Many equal-weight panels/rows; weak type roles; noisy chrome | Cognitive overload; errors under pressure | Visual Systems if density mode undefined | Clarity under density |
| **Microinteraction as decoration** | Animation with no trigger/rule/feedback story; motion instead of hierarchy | Wastes a11y budget; hides missing states | Interaction & Emotion Designer | Interaction moments |
| **Label clarity deferred as “copy polish”** | Placeholder nav, vague buttons, inconsistent terms | Directly causes mistakes; late, expensive fixes | Structure / Orchestrator rushing stages | IA & language |
| **One-off precision without system rules** | Fixing single instances; no updated spacing/type rule | Drift returns next screen; endless tweak loops | Implementers; Auditor if only local bugs listed | Execution discipline |
| **Trend as substitute for system** | New style motif without component rules or states | Non-reproducible; breaks craft signals | Aesthetic Director | Execution discipline; interaction moments |

---

## 6. Role guidance

### Reference Gatekeeper

- **Sharpens:** Score justification tied to **task-grounded perception** and **state narrative**; disciplined use of **copy-risk** vs learning value; spotting **anti-pattern** behavior in refs.
- **Focus first:** Purpose tag fit; caps on hollow multi-step refs; observable checklist tied to lenses, not “vibes.”
- **Misuse prevented:** Uniform 4–5 scores; admitting polish that teaches wrong hierarchy or missing intermediates.

### Visual Systems Designer

- **Sharpens:** Grid, spacing, and density as **perceptual** and **systemic** choices; overflow and breakpoints as craft; data-heavy clarity.
- **Focus first:** Named density mode; responsive strategy; rules that explain rhythm without arbitrary magic numbers.
- **Misuse prevented:** Single-width thinking; treating legitimate tool density as a failure to “simplify.”

### Aesthetic Director

- **Sharpens:** Mood and expression checked against **hierarchy and scan**; contrast and type roles that survive real content.
- **Focus first:** 2–3 coherent directions; stated contrast intent; anti-patterns that protect primaries.
- **Misuse prevented:** Trend-first palettes; decoration that competes with primary tasks (C4 still requires upstream slices).

### Interaction & Emotion Designer

- **Sharpens:** Specifying **interaction moments**; ensuring feedback and motion align with **state honesty** and reduced-motion paths.
- **Focus first:** Triggers/rules/feedback/loops for non-trivial flows; actionable error copy; forbidden motion zones.
- **Misuse prevented:** Delight that obscures errors; motion as hierarchy substitute.

### Craft & Maturity Auditor

- **Sharpens:** §9 findings with **lens-linked rationale**; **symptom → likely rule gap** before pixel pile-ons; ordering **system fixes** before cosmetics when both apply.
- **Focus first:** Evidence + severity; local vs systemic; audit-ready bar on final pass (per §14.6 / C7).
- **Misuse prevented:** Pure taste rants; duplicate spacing notes without upstream diagnosis.

---

## 7. Source grounding

*Grouped by **reasoning job** in the pipeline—not by prestige. Each supports explicit lenses.*

| Source family | What it contributes | Lenses supported |
|---------------|---------------------|------------------|
| **Nielsen Norman Group (articles + heuristics)** | Usability heuristics, cognitive load, hierarchy, scan patterns, error prevention—observable judgment hooks | Task-grounded perception; IA & language; clarity under density (noise vs signal) |
| **Apple Human Interface Guidelines** | Platform-appropriate patterns, clarity, feedback, accessibility expectations | Interaction moments; execution discipline; task-grounded perception |
| **Material Design 3** | Systematic components, motion guidance, state and adaptation patterns | Execution discipline; interaction moments; clarity under density |
| **Susan Weinschenk — *100 Things Every Designer Needs to Know About People*** | Applied perception and cognition shortcuts for design decisions | Task-grounded perception; IA & language; action/habit/behavior (where relevant) |
| **Dan Saffer — *Microinteractions*** | Trigger → rules → feedback → loops as an explicit anatomy | Interaction moments |
| **Bill Scott & Theresa Neil — *Designing Web Interfaces*** | Web-native patterns and fragile states (errors, loading, edge cases) | Interaction moments; IA & language |
| **Pixel Perfect Precision** (and kindred execution handbooks) | Optical alignment, grid, export hygiene, detail discipline | Execution discipline & surface precision |

**Conditional / domain packs (appendices only):** Visualization, search-heavy IA, or analytics-heavy UIs may justify **additional** short packs—never parallel “cores.” Add only when the product domain repeats the same judgment gaps.

---

## 8. Boundaries and misuse prevention

This artifact must **not**:

- Replace the **constitution** or redefine C1–C11.
- **Bypass** the Reference Gatekeeper, scoring caps, or audit gates.
- Become a **vague inspiration board** or substitute for declared reference **purpose** and **constraints**.
- Act as a **second operational spec** (no alternate gate order, roles, or §14 reinterpretation).
- Turn into a **reading list** or syllabus; sources are **grounding**, not homework.
- Justify **subjective taste** with no observable evidence or lens link.

It must **not** spawn competing **schools of taste** between agents: one **shared core**, versioned; disagreements are resolved with **evidence + contracts**, not dueling aesthetics.

---

## 9. Maintenance logic

- **Stay compact.** If a rule is not repeatedly useful across roles, it does not belong in the core.
- **Additions** require justification: repeated audit/Gatekeeper findings, or a clear gap in lens coverage—**not** novelty.
- **Domain-specific material** lives in **appendices** (packs), not as a second canon.
- **Overlap** should be **merged**; do not multiply synonyms for the same lens.
- The **shared core** remains the **single** judgment reference agents cite (per C11); breaking changes bump the **foundations version id** used in handoffs.

---

## 10. Final note

This artifact gives the system a **compact, shared vocabulary** for **reasoned** UI craft: why a reference misleads, why a layout fails under real data, why a beautiful screen still blocks the job. It improves **generation** (richer spec reasoning), **critique** (Gatekeeper scores tied to observables), **audit** (lens-linked, systemic fixes), and **reference evaluation** (state credibility and task fit).

It works **with** the operational spec and discovery: the spec defines **gates and contracts**; the discovery defines **architecture and locked policy**; this document deepens **judgment quality** inside that frame—so §8 and §9 stay operational while reasoning scales beyond checklist theater.

---

*End of Craft & Design-Judgment Foundations (hybrid content model for C11).*
