---
name: design-system-audit
description: Audit a client's design system in code (tokens, CSS, components) and Figma (libraries, styles, variables) for consistency, completeness, accessibility and code–design drift, and check it covers what this product's objects, flows and screens need. Outputs RES-F findings, a six-area maturity profile, a report doc and a profile page. Use for "audit the design system", "review our component library", "token health check", code–design drift, or naming and accessibility gaps in a design system.
---

# Design System Audit

Gives an evidence-based picture of a design system's maturity: what's solid, what's inconsistent, what's missing, and whether it can carry **this** product. It is part of **product-dev-workflow** (Design phase), and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**When to run it:** whenever the client already has a design system or component library, ideally before IA and UI design, so screens are designed with what exists. Without an existing system, skip it.

**Be specific.** Not "naming is inconsistent" but "14 of 38 color tokens use `color-blue-500`, 24 use `blue/500`." Numbers and paths make findings actionable.

## 0. Read existing truth

Index first, then only what's needed:
- `ENGAGEMENT.md`: Figma file link, codebase location, goal. Don't re-ask what it holds.
- Glossary: use the client's terms in findings.
- Decision log: respect Confirmed decisions (e.g. a naming convention already chosen). Note Open questions this audit could answer.
- Object registry (`03-domain/objects/`), flows (`04-flows/`) and screen map (`05-structure/`), if they exist: used for the product-fit check.
- `research/README.md` index: note the highest `RES-F` number. If an earlier audit exists, read its research file: this run is a **re-audit** and reports what changed.

## 1. Intake

At least one of: **Figma file** (library or design system file) or **codebase** (path or repo). Optional: the **live product URL** (used for the shipped-drift check on 3–5 key pages) and a scope (default: everything available). If neither source is given, ask.

## 2. Discovery: map before judging

- **Code:** find token files, CSS custom properties, preprocessor variables, component directories (framework and conventions), style utilities (Tailwind config, theme files), Storybook or docs, lint rules. Use search and counts; don't read whole files to inventory them.
- **Figma:** follow the Figma tools' own skill instructions. `create_session`, then `get_libraries`, `get_variable_defs` and `search_design_system`. Read metadata first; open full design context only for components you need to inspect.
- **Relationship:** which side is the source of truth, and how values sync (token pipeline, plugin, manual, none).

Write counts and paths to `research/YYYY-MM-DD-design-system-audit/discovery.md`, and save scripts (token tallies, contrast calculations) in the same folder so the team can rerun them.

**Token budget:** with both a large codebase and a large Figma library, spawn one subagent per source (`model: "sonnet"`, inventory only, max 1,200 words each). You do the rating.

## 3. Audit

Read `references/audit-checks.md` and work through each category in scope: tokens, color, typography, spacing and layout, components, code–design parity (and shipped drift), accessibility, architecture and governance, and **fit to this product**.

**Fit to this product** checks against what exists now: objects and flow states always; screens only if `ia-navigation` has already produced the screen map. Otherwise mark screen coverage *not yet checked*. `design-handoff-spec` checks it later.

For every finding record: **what** (with numbers), **where** (file path, Figma node or page URL), **severity** and **confidence**: **high** (measured or counted), **medium** (sampled, e.g. a few pages), **low** (inferred, e.g. from docs only). Source label: internal primary. Calculate contrast ratios; grep for every hardcoded value you flag.

Rate with `references/rating-guide.md` (both scales adapted from Nielsen Norman Group):
- **Findings:** Blocker, Major, Minor or Cosmetic. Mark Blockers and Majors **to confirm** for a second designer.
- **Six areas** (Foundations, Components, Accessibility, Consistency, Governance, Product fit): Absent, Emerging, Functional, Strong or Exceptional, each with a line of evidence. No source → **not assessed**, never Absent.
- **No overall grade:** write the one-line headline the guide describes.

## 4. Resolve conflicts with the user

Stop and ask before rating (AskUserQuestion, up to 4 per round, with evidence) when:
- two naming conventions have near-equal use
- something looks inconsistent but may be deliberate
- the system contradicts a Confirmed DL
- it's unclear whether something is design system or app code

Settled → draft DL (Confirmed if the person has authority, else Assumed). Unknown → draft OQ; rate that area conservatively and mark the finding Open.

## 5. Recommendations

5–10, each with what, why (citing findings), impact, effort, and type: **quick win**, **strategic bet** or **housekeeping**. At least one quick win. Recommendations live in the deliverables only; the lead designer decides which to adopt.

## 6. Deliverables

Read `references/deliverables.md` and build the **report doc** and the **maturity profile page** (sections 6.1–6.3).

## 7. Phase-end package

Read section 7 of `references/deliverables.md` and hand that package to the orchestrator (or the user). Don't write to the client repo yourself. The research file must end with the `## Design system summary` section: `ia-navigation` and `design-handoff-spec` read it.

## 8. Final check

- Every finding cites a file, token, component or Figma node you actually reviewed.
- Every hardcoded value flagged was found by search; contrast ratios were calculated.
- Levels and severities follow the rating guide; each level has a line of evidence; not-assessed areas say why.
- Blockers and Majors are marked **to confirm** for a second designer.
- The `Design system summary` section exists and is complete.
- No Confirmed DL is contradicted without being raised.
- Report, profile page and research file use the same levels and counts.
- Findings contain no solutions.

Deliver with the headline (e.g. "Functional overall: Foundations are Strong; Consistency is Emerging, so start there"), the two deliverables, and the most important quick win or open question.
