# UI Craft Agent System - Discovery Report (Polished)

*Discovery phase only: synthesis and recommendations. No implementation, no production repo artifacts, no final agent definitions.*

***Transition:** §14 records **locked decisions** for discovery → spec; the spec phase still **authors** contracts, files, and rubric detail (§11).*

---

## Boundary: discovery vs next phases

| Phase | What it is | What this report does / does not do |
|-------|------------|-------------------------------------|
| **Discovery (this document)** | Map goals, reuse, risks, a **v1 agent model**, evaluation logic; **§14 locks** runtime, surfaces, a11y, refs, loops, audit bar, stack, SDD stance | Does **not** commit file paths, per-agent contract prose, templates, or runnable agent bodies |
| **Spec phase (next)** | **Author** §11 artifacts: constitution (encoding §14), contracts, paths, rubrics, wiring—**without reopening §14** unless stakeholders explicitly decide to | Produces markdown/YAML/agent text the repo will use |
| **Implementation (later)** | Wire Cursor/Claude (or CI), check in agents/skills, integrate Spec Kit or equivalent | Out of scope here |

**Stable vs open (handoff to spec phase):**

| **Stable (architecture + §14 transition locks)** | **Still for spec authoring (not decided here)** |
|--------------------------------------------------|-----------------------------------------------|
| Hub-and-spoke + gates; eight roles; gate order; §8 references + **copy-risk**; §9 craft; critic/generator split; §5 vibe-only guard; **§14** runtime, surfaces, WCAG, refs policy, iteration cap, audit-ready bar, default stack, SDD stance | Repo paths, filenames, per-agent **contract text**, constitution prose, performance **budgets**, rubric **weights**, calibration **cadence**, model policy per role |

---

## 1. Goal of the system

A **GitHub-centered, spec-driven** workflow using a **main orchestrator** plus **specialists** and **independent critics**. Target outcomes:

- UI that is **production-viable**, not only **demo-beautiful**
- **Markdown-first** specs and handoffs (reviewable, diffable)
- **Reference quality** as a **hard gate** (curated inputs, not moodboard drift)
- **Verification separated from generation** (critics do not “finish” the same pixels they excuse)
- **Bounded loops:** **§14.5**—**two** revision cycles **per gate** max, then human review or upstream spec change
- **Design judgment, not only audit:** the same pipeline gains depth when roles share a **compact craft-foundation layer** (lenses + high-yield sources—§3.4) so generation, critique, and reference evaluation rest on **reasoned UI craft**, not checklist theater.

---

## 2. Working assumptions

- **SDD backbone:** **spec-kit principles** as default ([spec-kit](https://github.com/github/spec-kit)); allow a **lightweight custom** adaptation where needed—spec-driven, not maximally rigid (§14.8).
- **Runtime (§14.1):** **Cursor primary** for authoring; **Claude Code** as **secondary**, mirrored where **low-cost and useful** (e.g. `.claude/agents/` compatibility).
- **Design surface (§14.2):** **Multi-target**—**code-first** drives implementation-oriented validation; **Figma** for exploration, structure, and design review.
- **Accessibility (§14.3):** **WCAG 2.2 AA** default; production-grade expectations; **no** specific legal driver imposed yet—constitution may add later.
- **Quality is multi-axis:** hierarchy, states, accessibility, plausibility under real data, and **craft** (§9)—not one “looks good” score.
- **Self-review is weak:** critics **readonly** where tools allow; not a substitute for independent audit.

---

## 3. Discovery summary

### 3.1 Local (machine)

- **Workspace** `/Users/saralo/SARA/AGENTS/UI` was **empty** at discovery time (no project-local rules, specs, or agents there).
- **Reusable patterns** live mainly in user skills:
  - **`~/.cursor/skills/`:** `ai-execution-contract` (structured intake), `design-bible` (UI guardrails → [rules-design-bible](https://github.com/saralobo/rules-design-bible)), `microinteractions`, Figma MCP skills.
  - **`~/.agents/skills/`:** Stitch stack (`stitch-design`, `stitch-loop` baton, `design-md`, `enhance-prompt`), plus `react-components` / architecture checklist for **code** gates.
  - **Cursor Team Kit** (cached): engineering workflows (CI, smoke tests)—useful as **templates for “verify build”**, not for **visual craft**.

### 3.2 External

| Area | Takeaway |
|------|----------|
| **SDD** | [spec-kit](https://github.com/github/spec-kit) + GitHub’s SDD narrative: specs as the center of agent work; pin versions in spec phase. |
| **Independent verification** | [RapidSpec](https://github.com/9j/RapidSpec)-style **separate** review agents—**take the discipline**, not necessarily the full agent count. |
| **Delegation** | [Cursor Subagents](https://cursor.com/docs/subagents): isolation, `readonly`, `model: fast` for heavy search; **Skills** for single-shot procedures—see platform docs. |
| **Rubrics** | Research (e.g. task-adaptive rubrics) supports **varying dimensions by task type**; implement as **spec-phase** policy, not as mandatory tooling here. |
| **UX / a11y** | Nielsen + Laws of UX + **WCAG 2.2 AA** (§14.3)—observable checks in the auditor; per-platform detail in spec phase. |

**Gap:** No third-party SDD repo was verified **inside** the UI workspace; treat external links as pointers, not as vendored code.

### 3.3 Targeted GitHub skim (community agent / Figma resources)

Three user-specified repositories were reviewed **critically** (README-level); none replaces official Cursor/Anthropic docs or this project’s v1 model.

| Repository | Verdict for this system |
|------------|-------------------------|
| [NicholasSpisak/claude-code-subagents](https://github.com/NicholasSpisak/claude-code-subagents) | **Large** catalog (76+ markdown personas, broad business/tech). Confirms community practice: **many single-purpose `.md` agents** under Claude Code. **Not recommended as a template here:** scope and marketing tone are the opposite of v1’s **eight** roles; useful mainly as a **counterexample** of agent sprawl. |
| [vijaythecoder/awesome-claude-agents](https://github.com/vijaythecoder/awesome-claude-agents) | **Practical install pattern:** symlink or copy into `~/.claude/agents`; optional **CLAUDE.md** section with **Task \| Agent \| Notes** mapping and stack detection. Authors flag **experimental, token-heavy** flows (e.g. large token ranges per complex feature)—aligns with **cost/latency** risk (§10). **Reviewer-class agents** in default suggestions echo **independent critics**, but content is **generic engineering**, not UI craft. |
| [figma/community-resources](https://github.com/figma/community-resources) | **Curated index** of open-source Figma plugins, widgets, and **agent skills** for Figma MCP; **not** Figma endorsement; README requires **due diligence / security review**. **Relevant** only if the stack uses Figma MCP: a **discovery shortcut** for skills/plugins—each item still needs team **gatekeeping** (compare §8 for *design* references). |

### 3.4 Craft foundations layer (design judgment)

The v1 model already defines **who decides** (agents), **what passes gates** (§8–§9), and **how iteration is bounded** (§14). A further discovery pass (curated PDFs + authoritative UX/HIG/Material guidance) confirms the system should also assume a **shared foundational layer** for **UI craft reasoning** and **design judgment**: concise **lenses** and **principles** that explain *why* a UI choice helps or hurts task clarity, not only *whether* a rubric box is ticked. This section **does not** author that artifact—it states that the canonical system is **intellectually grounded** beyond governance alone, and that spec phase may encode the layer as a **single hybrid** reference (e.g. constitution annex or shared skill—§11).

**Foundational lenses (operational vocabulary, not inspiration):**

| Lens | What it improves |
|------|------------------|
| **Task-grounded perception** | Scan path, grouping, attention—distinguishes polish from **clarity for the job** (supports §8.3 scoring and hierarchy decisions). |
| **Interaction moments & intermediate states** | Triggers, rules, feedback, loops—rich patterns (e.g. inline edit, drag-and-drop) judged by **credible intermediate states**, not thumbnail appeal. |
| **Information architecture & language as craft** | Naming, navigation, information scent—inconsistent labels are **craft defects** when they cause error or hesitation (Structure Architect + Gatekeeper + Auditor). |
| **Clarity under density** | Legitimate density vs. noise—data-heavy surfaces need perceptual discipline (extends §9 **density match**). |
| **Action / habit / behavior (where relevant)** | Whether flows support honest task success vs. coercive patterns—**Intent** framing and Gatekeeper **anti-pattern** judgment (without replacing §8 mechanics). |
| **Execution discipline** | Alignment, export hygiene, optical consistency—maps directly to §9 grid, optical alignment, and edge polish. |

**Compact v1 foundation set (curated):** Short-form **applied perception/cognition**; **microinteraction anatomy** (trigger → rules → feedback → loops); **web interaction patterns** with fragile states; **execution discipline** handbooks (alignment, precision, a11y essentials); **professional IA** when navigation/search dominate; **visualization/perception-for-design** when the product is analytic. **Authoritative externals** (e.g. Nielsen Norman heuristics and articles on load/hierarchy, **Apple HIG**, **Material 3**) stay as **platform- and discipline-level complements**—not superseded by any private PDF set.

**Not in v1 core:** process-only courseware, historical interview volumes, gesture/social/behavior-change **unless** product scope demands a **domain pack** (optional add-on to the hybrid artifact).

---

## 4. Reusable patterns and foundations

| Pattern | Role in v1 thinking |
|---------|---------------------|
| Phased SDD | Engineering backbone; UI gates attach to **specify** and **pre-merge** review. |
| Baton / “next task” file | Single queue for humans + orchestrator (from stitch-loop idea); **spec phase** names the file and fields. |
| `DESIGN.md`-style system doc | Canonical tokens and component **language** for prompts and implementation. |
| Structured prompt blocks | PLATFORM, HIERARCHY, STATES, A11Y, REFERENCES (with **purpose tags**—see §8). |
| Execution-contract questioning | Reduces vague “premium minimal” briefs before structure work. |
| Design Bible | Non-negotiables for hierarchy, grid, contrast, targets—**spec phase** decides project vs global rules. |
| Readonly critic | Same pattern as platform docs + RapidSpec philosophy: **different job** from generator. |
| Community agent collections | Show **folder + markdown** conventions and optional **project capability tables**; **do not** import high agent counts—stay on v1’s eight roles (§3.3). |
| **Craft / judgment foundations** (§3.4) | Single **hybrid** reference in spec phase: shared **lenses**, anti-patterns, and judgment questions; **role one-pagers** point into the same core—no competing “taste” documents. |

---

## 5. Recommended architecture

**v1: hub-and-spoke orchestrator + staged gates + bounded rework.**

- **Orchestrator** owns sequencing, gate pass/fail, iteration budget, and conflict resolution between specs.
- **Creation agents** produce **markdown spec slices** (and prompts for tools); they do not “ship” without critic sign-off policy (defined in spec phase).
- **Critics** are **few and sharp**: **Reference Gatekeeper** (inputs) and **Craft & Maturity Auditor** (outputs). Splitting into many micro-critics is **not** recommended for v1.
- **Loops:** Return to **Structure Architect** or **Aesthetic Director** only on **failed gate** within iteration budget—no unbounded style churn.
- **Vibe-only guard:** aesthetic prompts, style keywords, or reference mood **do not** authorize **implementation** (code or production-bound design deliverables) **until** **intent**, **structure**, and **visual-system** slices exist and are accepted. Exploratory Figma (or equivalent) **before** those slices exist is **non-normative** only: it **cannot** replace spec slices, and any reference used to justify structure, system, or look/feel **still** passes the **Gatekeeper**. **§7.5** applies the same rule when fixing **normative** aesthetic direction.

**Gate order (logical, not implementation):**

1. **Reference policy** — **every** reference that will inform structure, layout system, or aesthetic work (including **internal** screenshots) is **recorded by the Gatekeeper** with purpose, score, **copy-risk**, and permitted/forbidden use (**§14.4**). Nothing bypasses Gatekeeper.  
2. **Intent** → **Structure** → **Visual system** → **Aesthetic direction** → **Interaction** → build (tooling/human) → **Craft & maturity audit** (early craft vs **final** pass per **§14.6**).

---

## 6. Recommended agent model (v1)

**Six creation roles + two critic roles.** This is the **default v1** unless spec phase proves a smaller set is enough for your team size.

**Creation**

1. UI Orchestrator  
2. Intent Strategist  
3. Structure Architect  
4. Visual Systems Designer  
5. Aesthetic Director  
6. Interaction & Emotion Designer  

**Critics**

7. Reference Gatekeeper  
8. Craft & Maturity Auditor  

**Rationale:** IA includes narrative pacing; layout/tokens in **Visual Systems**; look/feel in **Aesthetic Director**. One **Craft & Maturity Auditor** covers pixel discipline and production readiness without duplicating state/a11y threads.

---

## 7. Agent definitions

Conventions: **Mode** = default stance. **Refs** = reference browsing/evaluation policy.

### 7.1 UI Orchestrator

| | |
|--|--|
| **Mission** | Run the pipeline: completeness, delegation, gate outcomes, iteration budget, final **proceed / revise / stop**. |
| **Responsible for** | Stage order, merging handoff summaries, resolving contradictions between spec slices. |
| **Must never do** | Skip Gatekeeper for any reference candidate that will **normatively** inform work (**§14.4**); approve “ship” when **final** audit blockers remain open (**§14.6**); exceed **§14.5** loop count per gate without human/upstream spec escalation. |
| **Inputs** | User goals, repo context, current spec artifacts (whatever names spec phase defines). |
| **Outputs** | Stage decisions, single **revision brief** per failed gate (not scattershot tweak lists). |
| **Dependencies** | All agents below; constitution/policy from spec phase. |
| **Handoff** | Dispatches to Strategist → … → Auditor; recalls earlier stage on gate failure within budget. |
| **Evaluation** | Gates passed; **blocking** fields complete; **§14.5** iteration cap respected per gate. |
| **Failure modes** | Premature build; endless loops; unclear priority when user contradicts spec. |
| **Mode** | Strict on process. |
| **Refs** | Does not browse; may task Gatekeeper. |
| **Generate / judge** | Coordinates; may draft **structured** summaries only. |

### 7.2 Intent Strategist

| | |
|--|--|
| **Mission** | Turn noise into **outcomes, constraints, non-goals**, platform, and risk appetite (bold vs safe). |
| **Responsible for** | Problem, user, success signals, emotional goal **as measurable language** (e.g. “reassuring,” “urgent,” “neutral/clinical”). |
| **Must never do** | Lock visuals or components before structure exists. |
| **Inputs** | Raw brief; optional execution-contract-style Q&A. |
| **Outputs** | Intent spec slice (markdown). |
| **Dependencies** | None (or Gatekeeper output if brief includes refs). |
| **Handoff** → | Structure Architect |
| **Evaluation** | Testable statements; explicit non-goals; one primary job-to-be-done per flow. |
| **Failure modes** | Vague superlatives (“premium,” “clean”) with no tradeoffs. |
| **Mode** | Exploratory → strict at handoff. |
| **Refs** | Evaluate user-supplied only unless Orchestrator routes to Gatekeeper first. |
| **Generate / judge** | Generates intent; flags vagueness. |

### 7.3 Structure Architect

| | |
|--|--|
| **Mission** | **Information architecture + narrative pacing**: what exists, in what order, what is primary per screen, progressive disclosure, section rhythm (no separate “narrative” agent in v1). |
| **Responsible for** | Sitemap/nav model, grouping, naming, focal points, repetition/variation **rules** (why this section follows that). |
| **Must never do** | Decorative style locks (color/type imagery) except “must read on X background”-class constraints—defer to Aesthetic/Visual Systems. |
| **Inputs** | Intent slice; **approved** reference list from Gatekeeper (if any). |
| **Outputs** | Structure spec slice (markdown). |
| **Dependencies** | Intent approved. |
| **Handoff** → | Visual Systems Designer |
| **Evaluation** | One clear primary per view; scan path; Hick/Miller-style overload flagged. |
| **Failure modes** | Flat grids of equal actions; template sections with no product-specific priority. |
| **Mode** | Strict. |
| **Refs** | **Pattern** refs only (HIG, internal product)—**not** unvetted hero shots. |
| **Generate / judge** | Generates structure; checks fit to intent. |

### 7.4 Visual Systems Designer

| | |
|--|--|
| **Mission** | **Layout logic and system foundation**: grid, spacing scale, density, breakpoints, container rules, elevation/surface model—**as rules**, not one-off tweaks. |
| **Responsible for** | What repeats everywhere; how density changes by breakpoint; alignment to Design Bible–class rules. |
| **Must never do** | Final “brand look” (that is Aesthetic Director); arbitrary magic numbers without system rationale. |
| **Inputs** | Structure slice; optional existing design-system doc. |
| **Outputs** | Visual-system spec slice (markdown) + token **intent** (actual token format: spec phase). |
| **Dependencies** | Structure approved. |
| **Handoff** → | Aesthetic Director |
| **Evaluation** | Rhythm is explainable; responsive strategy exists; density named (e.g. compact / comfortable). |
| **Failure modes** | Single-width thinking; “looks fine” with no rules for overflow. |
| **Mode** | Strict. |
| **Refs** | Production or pattern refs; hero mocks **downgraded** unless Gatekeeper tags them as mood-only. |
| **Generate / judge** | Generates system rules. |

### 7.5 Aesthetic Director

| | |
|--|--|
| **Mission** | **Look and feel**: color roles, typography roles, imagery/illustration style, shape language—tied to tokens and contrast intent. |
| **Responsible for** | 2–3 direction options max before choice; **anti-patterns** (“no X unless Y”); decision record. |
| **Must never do** | Override structure without Orchestrator + **spec change**; use **ungated** reference material (**§14.4**); bypass **§5 vibe-only guard** (normative UI from mood/vibe without intent, structure, and visual-system slices). |
| **Inputs** | Visual-system slice; Gatekeeper-approved refs **with purpose tags**. |
| **Outputs** | Aesthetic spec slice (markdown). |
| **Dependencies** | Visual system approved. |
| **Handoff** → | Interaction & Emotion Designer |
| **Evaluation** | Coherent mood; contrast plan **stated**; differentiation without breaking hierarchy. |
| **Failure modes** | Trend-first palettes; illegible contrast; decoration that competes with primary actions. |
| **Mode** | Exploratory for options; strict after choice. |
| **Refs** | **Only** approved, tagged refs. |
| **Generate / judge** | Generates options; judges against intent + a11y intent. |

### 7.6 Interaction & Emotion Designer

| | |
|--|--|
| **Mission** | **Motion, feedback, tone**: durations/easing principles, loading/empty/error/success behavior, microcopy voice, `prefers-reduced-motion` strategy. |
| **Responsible for** | Per-component feedback expectations; where **motion is forbidden**; emotional tone **without** hiding structural defects. |
| **Must never do** | “Delight” that obscures errors or primary tasks; motion as substitute for clear hierarchy. |
| **Inputs** | Structure + aesthetic slices; component list from spec phase workflow. |
| **Outputs** | Interaction/emotion spec slice (markdown). |
| **Dependencies** | Aesthetic direction chosen (or parallelized only if spec phase allows). |
| **Handoff** → | Implementation (human/tooling—not a named v1 agent) → Craft & Maturity Auditor |
| **Evaluation** | Reduced-motion path; critical actions have non-motion cues; error copy actionable. |
| **Failure modes** | Animation inventory with no rules; playful copy on fatal errors. |
| **Mode** | Exploratory within a11y bounds. |
| **Refs** | Product-quality examples; static beauty refs **mood-only** via Gatekeeper. |
| **Generate / judge** | Generates interaction spec. |

### 7.7 Reference Gatekeeper (critic)

| | |
|--|--|
| **Mission** | **Admit or reject** reference candidates (**external and internal**) **for a declared purpose** before they **normatively** influence structure, system, or aesthetic work. |
| **Responsible for** | Purpose tagging, score (§8), **copy-risk** (see §8), **allowed use** (e.g. “typography only,” “do not copy layout”), session allowlist. |
| **Must never do** | Approve “inspiration” without **purpose + constraints**; inflate scores for thumbnail appeal; conflate **high learning value** with **low imitation risk**. |
| **Inputs** | URLs, images, boards; optional team allowlist/blocklist from spec phase. |
| **Outputs** | **Reference record** per item: id, purpose tag, score, **copy-risk** (`low` \| `medium` \| `high`), constraints, **banned uses** (exact fields—spec phase). |
| **Dependencies** | Policy from constitution/spec phase. |
| **Handoff** → | Strategist, Structure Architect, Visual Systems, Aesthetic Director (read-only consumption) |
| **Evaluation** | §8 applied consistently; **default deny** if purpose missing. |
| **Failure modes** | Everything 4–5; no rejects; vague “good vibes.” |
| **Mode** | Critical. |
| **Refs** | Full browse/collect for assessment. |
| **Generate / judge** | Judge + **metadata only**. |

### 7.8 Craft & Maturity Auditor (critic)

| | |
|--|--|
| **Mission** | **Post-build** (or post-design-tool) audit: **craft** signals (§9) **plus** production maturity—states, real data, a11y, responsiveness. |
| **Responsible for** | Single report: **severity** (blocker / major / minor), **evidence** (observation + location). **Where a pattern implies a spec hole**, state **symptom** and **likely root cause** (e.g. missing rule for section vs component spacing)—do **not** stop at pixels when the upstream slice is the probable fix. **Fix order:** address **system/rule gaps** before cosmetic nudges when both apply. |
| **Must never do** | On the **final maturity** pass (**§14.6**): approve **ship** or equivalent final sign-off without **state coverage** and **at least one** responsive width (or platform-equivalent adaptation). On an **early craft** pass: must **not** label output as **final** or bypass the **final** bar. Subjective rants without severities; pixel-only lists when a **plausible** spec/system root cause exists and is not stated (see **Responsible for**). |
| **Inputs** | Implementation artifact; full spec set; Gatekeeper records for any refs used. |
| **Outputs** | Audit report (markdown); **one** revision brief back to Orchestrator if blocking. |
| **Dependencies** | Artifact for review exists; **early** craft pass may be **static-only**; **final** maturity audit must meet **§14.6 audit-ready** (state coverage + one responsive or platform-equivalent condition). Spec phase labels which pass is which. |
| **Handoff** → | Orchestrator |
| **Evaluation** | §9 + maturity; **WCAG 2.2 AA** lens (§14.3); Nielsen-oriented checks—detail in spec phase. |
| **Failure modes** | Only taste comments; duplicate spacing notes without **symptom → root-cause** reasoning when the pattern suggests a missing visual-system or structure rule. |
| **Mode** | Critical. |
| **Refs** | Compare to **approved** refs and specs only. |
| **Generate / judge** | Judge. |

### 7.9 How the foundation layer sharpens roles (§3.4)

*Optional spec-phase detail; discovery only names the uplift so contracts and rubrics can cite the same lenses.*

| Role | Stronger judgment when foundations are explicit |
|------|-----------------------------------------------|
| **Reference Gatekeeper** | Scores justified by **task-grounded perception** and **state narrative**; seductive refs with missing intermediates capped; **behavioral / coercive** patterns callable as `anti-pattern` where appropriate. |
| **Visual Systems Designer** | Grid/rhythm tied to **execution discipline** and, for data products, **clarity under density**—not arbitrary scales. |
| **Aesthetic Director** | Look/feel choices checked against **perception and hierarchy** so expression does not break scan or preattentive reading. |
| **Interaction & Emotion Designer** | Motion/feedback specified via **interaction-moment** structure (triggers, rules, feedback, loops) aligned to §9 **state honesty**. |
| **Craft & Maturity Auditor** | §9 findings explained with **lens-linked rationale** (symptom → likely rule gap); fewer pure taste claims, more **evidence-backed craft**. |

---

## 8. Reference Quality Framework

### 8.1 Core rule

A reference is **not** “good” because it looks good. It is **admissible** only when:

1. **Purpose is declared** (exactly one primary purpose per admission): `structure` | `pattern` | `system` | `mood-only` | `anti-pattern` | `production`.  
2. **Gatekeeper records** purpose, score, **copy-risk**, **permitted use**, and **forbidden copy** (what must not be imitated).

**Copy-risk (`low` \| `medium` \| `high`):** orthogonal to score. It rates risk of **over-borrowing**, **derivative output**, or **visual contamination** if the team reproduces the reference too closely. **High structural value** (high score) can coexist with **high copy-risk** (e.g. distinctive brand shell, viral layout pattern). **Copy-risk does not by itself reject** a reference—it **constrains how** downstream agents may use it (**permitted use** / **forbidden copy** must reflect risk). **Good to learn from** ≠ **safe to copy**.

**Default deny:** No declared purpose → **not admitted** for normative use. **Internal screenshots** use the **same** admission path (**§14.4**): purpose + **copy-risk** + constraints—there is **no** “internal bypass.”

### 8.2 Scoring (1–5) — stricter use

| Score | Meaning | Allowed downstream use |
|-------|---------|-------------------------|
| **5** | Production-grade or authoritative pattern; rules extractable; states/a11y plausible | Canon: may drive **structure + system** |
| **4** | Strong structure; **one** documented gap (e.g. missing empty state) with explicit workaround | **system** or **pattern** with written guardrails |
| **3** | **Single-axis** only (e.g. good type scale, bad color)—**never** sole driver for layout | **mood-only** or one narrow lesson only |
| **2** | Seductive but misleading | **anti-pattern** discussion only—not a build input |
| **1** | Incoherent, inaccessible, or fantasy mock | **Reject**—do not cite in specs |

**Caps (misuse prevention):**

- References without **multiple states** or credible state narrative **cannot score 5** for `structure` or `system`.  
- **mood-only** references **cannot** score above **3** for any non-mood purpose.  
- **Hero marketing stills** with no product UI **cannot** exceed **2** for `structure` or `system`.

### 8.3 Observable signals (checklist)

Use to justify score; auditors may spot-check Gatekeeper consistency.

**Positive (need several, not one):** clear primary/secondary; spacing rhythm; type roles not one-offs; component variants consistent; real or stressed content; error/empty/loading inferable; contrast plausible; responsive or documented adaptation; repetition shows **system** not ornament.

**Negative (any can cap score):** unreadable small type; color-only meaning; decorative noise vs hierarchy; fake data/charts; single hero state only; inconsistent controls; template soup with no product priority.

**Foundation link (§3.4):** Observable positives/negatives should be traceable to **task-grounded perception** and **interaction-state credibility** where relevant—so “looks premium” cannot override missing scan path or hollow multi-step patterns.

### 8.4 Distinctions (operational)

| Trap | Admit as | Why |
|------|----------|-----|
| Surface polish, unclear priorities | ≤2 or `mood-only` at 3 max | Teaches wrong hierarchy |
| Trend with no component rules | ≤3, never `system` | No transferable system |
| Pretty dashboard, toy data | ≤3 for structure | Collapses under real density |
| One bold motif, repeated | 4–5 possible | System visible |
| Boring form, excellent errors/focus | 4–5 for **pattern** | Production DNA |

### 8.5 Red flags

Stock hero with no UI; illegible glass/blur; inconsistent icon/button families; centered walls of text in dense tools; charts without clear axes/labels; mobile shots with tiny targets; **no** failure/empty story anywhere in the set.

### 8.6 Green flags

Documented or visible **roles** for components; long labels / many rows shown; focus/keyboard or stated a11y; multiple widths or credible adaptive notes; primary action obvious per view.

### 8.7 Examples

**Looks good, weak:** gradient hero + three cards + logo row—generic priority, no real data shape.  
**Looks restrained, strong:** dense table with clear type hierarchy, consistent spacing scale, obvious primary actions; boring form with correct errors and focus order.

---

## 9. What craft means in this system

**Craft** is **not** trendiness, decoration, or “polish” that hides missing states. It is **observable alignment** between **intent, structure, system rules, and execution**.

The **craft foundations layer** (§3.4) supplies **reasoning hooks** for the same signals: e.g. **execution discipline** explains optical/grid defects; **interaction moments** explain weak hover/drag/edit flows; **IA & language** explain label and navigation defects as craft, not “copy tweaks.”

### 9.1 Craft signals (evaluable)

| Signal | Observable test |
|--------|------------------|
| **Grid fidelity** | Elements snap to declared grid/spacing scale; outliers are **documented exceptions**. |
| **Typographic discipline** | Finite type roles; line length and line-height readable; no orphan one-off sizes for the same semantic role. |
| **Optical alignment** | Icons, text, and controls **visually** line up where spec claims alignment (not only numeric center). |
| **Component integrity** | Same action → same control class; internal padding consistent across instances. |
| **Edge polish** | Truncation, overflow, wrapping, and baseline alignment **handled**—not clipping mysteriously. |
| **State honesty** | Hover/focus/active/disabled/error look **intentional**, not accidental browser defaults (within platform norms). |
| **Density match** | Matches chosen density mode (e.g. compact vs comfortable)—not arbitrary cramming or empty waste. |

### 9.2 Non-craft (do not confuse)

- New gradients, glass, or motion **without** system role  
- **More** styling on broken hierarchy  
- Pixel-nudging **before** states and responsive behavior exist  

For the **Craft & Maturity Auditor**, **craft** = §9 signals; **maturity** = real data, **WCAG 2.2 AA** (§14.3), responsiveness, Nielsen-style heuristics (checklist depth in spec phase). **Root-cause:** when repeated symptoms indicate a missing or ambiguous rule in intent/structure/visual-system/aesthetic slices, state symptom + likely upstream gap; when the defect is **local** (one-off implementation mistake), say so—do not force a false system narrative. **Trend** = **Aesthetic**; **discipline** = **craft** (behavioral detail §7.8).

---

## 10. Risks, gaps, and unknowns

| Risk | Mitigation direction (spec phase details) |
|------|-------------------------------------------|
| Self-review bias | Readonly critics; separate context; no “generator approves own UI.” |
| Reference pollution | **§14.4:** Gatekeeper for **all** normative refs; allowlist/blocklist; **copy-risk** constrains use, not only admission. |
| Spec drift | Orchestrator compares artifact to spec; PR human review on gate failures. |
| Cost / latency | Few agents v1; fast model for Gatekeeper search-heavy steps if policy allows. |
| Tool split | **Multi-target** (§14.2): same **logical** gates; code vs Figma checklists in spec phase. |
| LLM judge variance | **Evidence** + **severity**; human calibration cadence TBD in spec phase. |
| Residual gaps | Performance budgets, rubric weights, legal addenda if needed—constitution + §11. |
| **Judgment without foundations** | Generators/critics default to vague “clean/premium”; Gatekeeper inflates scores on polish. **Mitigation:** encode §3.4 **lenses** + compact source-derived rules in the **hybrid foundations artifact** (§11); keep it **short** and link to §8–§9. |

---

## 11. What the next spec phase must formalize

**§14 is frozen policy** for the spec-writing pass unless **stakeholders explicitly reopen** it. The spec phase **inherits** §14 into the constitution (quote or paraphrase without weakening). It **authors** the artifacts below—it does **not** substitute informal preferences for §14.

Without writing those files here, the spec phase should **produce**:

1. **Per-agent contracts (all eight roles):** a **contract slice per agent** (Orchestrator through Craft & Maturity Auditor). For **each** role, **explicit**: required inputs, required outputs, allowed autonomy, blocking conditions, evidence requirements (discovery names the obligation only).  
2. **Constitution:** **embed §14 verbatim or equivalent** (WCAG 2.2 AA, Gatekeeper-for-all-refs, **2 loops**/gate then human/spec change, **§14.6** early vs **final** audit, React/TS defaults, spec-kit principles + light custom) **plus** performance budget, ship definition, legal addenda if a product later requires them.  
3. **Artifact set:** names, minimal sections, and **repo paths** for intent, structure, visual system, aesthetic, interaction, reference records, audit report.  
4. **Handoff contract:** required fields per stage, blocking vs non-blocking—aligned with (1).  
5. **Rubric weights:** how **craft** vs **maturity** vs **a11y** set **blocker** status by project type (marketing vs app shell).  
6. **Runtime wiring:** Cursor-first layout; Claude mirror **where useful**; which agents are `readonly`; **model policy** per role.  
7. **SDD integration:** map UI gates to spec-kit-style commands (or lightweight custom equivalents); pin tooling version if using spec-kit CLI.  
8. **Calibration:** cadence for human re-score vs Gatekeeper/Auditor.  
9. **Craft / design-judgment foundations (hybrid artifact):** a **single** shared reference (not parallel tomes) containing §3.4 **lenses**, **anti-patterns** aligned to §8.5–8.6 and §9, **judgment questions** per lens, and optional **one-page role inserts** (§7.9)—authored in spec phase, **kept concise**, no book-length dumps.

---

## 12. Final recommendation

- **Reuse:** phased SDD (e.g. [spec-kit](https://github.com/github/spec-kit)), Cursor/Claude delegation docs, local patterns (**execution-contract**, **Design Bible**, Stitch **baton/DESIGN.md**)—as **patterns**, not mandatory tooling.  
- **External catalogs** (§3.3): optional **install/layout** or **CLAUDE.md-style** tables; **never** inflate role count beyond **eight**. Figma MCP index ([figma/community-resources](https://github.com/figma/community-resources)): **not** endorsement—vet like any asset; **design references** still go through **Gatekeeper** (**§14.4**).  
- **Adapt:** repo-specific handoff / next-task conventions; code checklists assume **React + TypeScript** + component architecture; **Tailwind/shadcn** as common defaults where relevant (§14.7).  
- **Defer to spec + implementation:** written contracts, agent prompts, constitution text, calibrated rubrics.  
- **Hold v1 scope:** eight roles (§6) until the pipeline is stable.  
- **Ground judgment:** adopt the §3.4 **compact foundation set** and plan the **hybrid Craft + Design Judgment** artifact (§11.9) so §8–§9 stay **operational** while critique quality scales beyond checklists.

---

## 13. Decision log

| Decision | Choice | Why |
|----------|--------|-----|
| SDD | Phased spec-driven workflow (e.g. spec-kit) | Proven backbone; UI gates are add-ons. |
| Topology | Hub-and-spoke + gates + bounded rework | Matches tooling; avoids infinite style loops. |
| v1 creation agents | Six (merged IA+narrative; merged layout into Visual Systems) | Pragmatic team load; less overlap. |
| v1 critics | Two (Reference + Craft/Maturity) | Independent verification without agent sprawl. |
| References | Default deny; purpose-tagged; score caps; **copy-risk** separate from score | Stops attractive weak refs and unnoticed over-imitation. |
| Craft | Defined as observable discipline (§9) | Separates taste/trend from evaluable quality. |
| Discovery scope | No repo artifacts in this phase | Keeps spec phase authoritative for filenames/schemas. |
| Community repo skim | v1 **eight roles** over large markdown catalogs | Big lists validate tooling; they **conflict** with a focused UI pipeline unless heavily pruned. |
| Transition (§14) | Cursor-primary + Claude mirror; multi-target; WCAG 2.2 AA; controlled refs; 2 loops/gate; audit-ready bar; React/TS defaults; spec-kit principles + light custom | Unblocks constitution and contract writing without implementation here. |
| Craft foundations | Shared **design-judgment layer** (§3.4 lenses + compact sources; §7.9 role uplift; §11.9 hybrid artifact in spec) | Complements §8–§9 with **reasoned** UI craft; avoids bibliography sprawl and parallel “taste” docs. |

---

## 14. Transition decisions (discovery → spec)

*These choices are **locked** for the upcoming spec phase unless stakeholders explicitly reopen them. They replace the former “open questions” list.*

| # | Topic | Decision |
|---|--------|----------|
| **1** | **Primary runtime** | **Cursor** = primary authoring environment. **Claude Code** = secondary target—mirror agent/skill definitions **where low-cost and useful**, not feature-parity for its own sake. |
| **2** | **Design surface** | **Multi-target:** **code-first** drives implementation-oriented validation; **Figma** supports exploration, structure, and design review. Same logical gates across surfaces; surface-specific checklists in spec. |
| **3** | **WCAG / legal** | Default target: **WCAG 2.2 AA**. Assume **production-grade** accessibility expectations. **No** specific legal/compliance driver yet; constitution may add product-specific obligations later. |
| **4** | **References** | **Controlled allowlist/blocklist.** **All** references go through the **Reference Gatekeeper**. **Internal screenshots** allowed but still require **purpose tag** + **copy-risk** (§8). |
| **5** | **Iteration budget** | **Maximum 2 revision loops per gate.** If a gate still fails after that → **human review** or **upstream spec change** (no further automated churn by default). |
| **6** | **Audit-ready** | **Early craft review:** static artifacts **may** suffice. **Final maturity audit:** static-only **not** enough. **Audit-ready** = at least one **realistic** artifact with **state coverage** **and** at least **one responsive condition** (or platform-equivalent adaptation). |
| **7** | **Default stack** | **React + TypeScript** + modern **component-based** architecture. Styling remains **adaptable**; **Tailwind** / **shadcn** may be treated as **common defaults** where relevant to checklists and examples. |
| **8** | **SDD tooling** | **spec-kit principles** as the default backbone; **lightweight custom** SDD adaptation allowed where needed. Workflow stays **spec-driven** without unnecessary rigidity. |

**Spec phase still authors:** file layout, agent markdown bodies, constitution prose, numeric performance budgets, rubric weights, calibration cadence, and exact `/speckit.*` (or custom) command mapping (§11).

---

*End of polished discovery report.*
