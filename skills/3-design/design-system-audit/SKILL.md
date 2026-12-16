---
name: design-system-audit
description: Audit a client's design system in code (tokens, CSS, components) and Figma (libraries, styles, variables) for consistency, completeness, accessibility and code–design drift, and check it covers what this product's objects, flows and screens need. Outputs RES-F findings, a scored report and a scorecard page. Use for "audit the design system", "review our component library", "token health check", code–design drift, or naming and accessibility gaps in a design system.
---

# Design System Audit

Gives an evidence-based, scored picture of a design system: what's solid, what's inconsistent, what's missing, and whether it can carry **this** product. It is part of **product-dev-workflow** (Design phase), and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**When to run it:** whenever the client already has a design system or component library, ideally before IA and UI design, so screens are designed with what exists. Without an existing system, skip it.

**Be specific.** Not "naming is inconsistent" but "14 of 38 color tokens use `color-blue-500`, 24 use `blue/500`." Numbers and paths make findings actionable.

## 0. Read existing truth

Index first, then only what's needed:
- `ENGAGEMENT.md`: Figma file link, codebase location, goal. Don't re-ask what it holds.
- Glossary: use the client's terms in findings.
- Decision log: respect Confirmed decisions (e.g. a naming convention already chosen). Note Open questions this audit could answer.
- Object registry (`03-domain/objects/`), flows (`04-flows/`) and screen map (`05-structure/`), if they exist: used for the product-fit check.
- `research/README.md` index: earlier audit findings to build on. Note the highest `RES-F` number.

## 1. Intake

At least one of: **Figma file** (library or design system file) or **codebase** (path or repo). Optional: the live product URL, and a scope (default: everything available). If neither source is given, ask.

## 2. Discovery: map before judging

- **Code:** find token files, CSS custom properties, preprocessor variables, component directories (framework and conventions), style utilities (Tailwind config, theme files), Storybook or docs, lint rules. Use search and counts; don't read whole files to inventory them.
- **Figma:** follow the Figma tools' own skill instructions. `create_session`, then `get_libraries`, `get_variable_defs` and `search_design_system`. Read metadata first; open full design context only for components you need to inspect.
- **Relationship:** which side is the source of truth, and how values sync (token pipeline, plugin, manual, none).

Write counts and paths to `notes/discovery.md`. Save any scripts (token tallies, contrast calculations) in `notes/` so the team can rerun them.

**Token budget:** with both a large codebase and a large Figma library, spawn one subagent per source (`model: "sonnet"`, inventory only, max 1,200 words each). You do the scoring.

## 3. Audit

Read `references/audit-checks.md` and work through each category in scope: tokens, color, typography, spacing and layout, components, code–design parity, accessibility, architecture and governance, and **fit to this product** (objects, screens and states the project needs).

For every finding record: **what** (with numbers), **where** (file path or Figma node), **severity** (Critical / Warning / Info) and **status** (Known with source, Assumed, Open). Calculate contrast ratios; grep for every hardcoded value you flag.

Grade each category with `references/scoring-rubric.md`.

## 4. Resolve conflicts with the user

Stop and ask before scoring (AskUserQuestion, up to 4 per round, with evidence) when:
- two naming conventions have near-equal use
- something looks inconsistent but may be deliberate
- the system contradicts a Confirmed DL
- it's unclear whether something is design system or app code

Settled → draft DL (Confirmed if the person has authority, else Assumed). Unknown → draft OQ; score that area conservatively and mark it Open.

## 5. Recommendations

5–10, each with what, why (citing findings), impact, effort, and type: **quick win**, **strategic bet** or **housekeeping**. At least one quick win. Recommendations live in the deliverables only; the lead designer decides which to adopt.

## 6. Deliverables

Read `references/deliverables.md` and build the **report doc** and the **scorecard page**.

## 7. Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user):
- **Research file** `research/YYYY-MM-DD-design-system-audit.md`: header, scope, sources audited, scorecard, findings as `RES-Fnn` (continuing numbering) with severity, evidence and status. **No recommendations.**
- **Design system summary** for later steps: system name, component inventory, token naming convention, where the source of truth lives. `ia-navigation` and `design-handoff-spec` use it.
- **Draft DL entries** (`DL-new-n`) for conventions settled in step 4.
- **Draft OQs** (`OQ-new-n`): question, why it matters, evidence, who can answer.
- **Recommendation list** for the adopt-or-not step.
- **Deliverable links.**

## 8. Final check

- Every finding cites a file, token, component or Figma node you actually reviewed.
- Every hardcoded value flagged was found by search; contrast ratios were calculated.
- Grades match the rubric.
- No Confirmed DL is contradicted without being raised.
- Report, scorecard and research file use the same numbers.
- Findings contain no solutions.

Deliver with one line on overall health (e.g. "B+ overall: strong tokens, real code–design drift in components"), the two deliverables, and the most important quick win or open question.
