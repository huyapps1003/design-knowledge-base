---
name: design-system-audit
description: >
  Audit a client's design system across code (tokens, CSS, components) and
  Figma (libraries, styles, variables) for consistency, completeness and best
  practices. Produces a scored report doc, a shareable artifact page with
  pass/fail checklist, and a phase-end package with open questions. Use this
  skill when anyone mentions auditing, reviewing, evaluating or health-checking
  a design system, component library, style guide or design tokens — even if
  they don't say "audit." Also trigger on questions about code–design drift,
  missing tokens or components, naming inconsistencies, or accessibility gaps
  in a design system.
---

# Design System Audit

This skill produces a professional, evidence-based audit of a design system.
It reviews what the team has in code, in Figma, or both, and delivers a clear
picture of what's working, what's inconsistent, and what's missing — scored
and prioritized so the team can act on it.

It is part of **product-dev-workflow** (Design phase), and also works on its
own. When a client repo exists, it follows the conventions in
`product-dev-workflow/references/client-repo.md`, or the repo's own
`product-truth/CONVENTIONS.md`, which wins.

A good audit is specific and evidence-based. Rather than "naming is
inconsistent," say "14 of 38 color tokens use `color-blue-500` while 24 use
`blue/500` — pick one convention." Numbers and examples make findings
actionable.

## 0. Read existing truth first

If the orchestrator passed in context, or the user points to a client repo or
Engagement Hub, read these before auditing:

- **`ENGAGEMENT.md` or the hub:** client, goal, Figma file link, codebase
  location. Don't re-ask what it already holds.
- **`product-truth/01-context/glossary.md`:** use the client's own terms when
  naming tokens or components in findings.
- **`product-truth/03-domain/objects/`:** the object registry. Core objects
  should map to component coverage — if the model has an Enrollment object,
  the design system should have enrollment-related components.
- **Decision log:** respect Confirmed decisions. If the team decided on
  kebab-case naming (`DL-12`), don't flag kebab-case as an issue.
- **Open questions:** note any that touch the design system. This audit may
  answer some.
- **`research/` files:** competitor vocabulary and feature matrices inform
  what the design system should cover.

If none of these exist, carry on standalone.

## 1. Intake

- **Figma file link (optional):** the component library or design system file.
- **Codebase path or repo (optional):** where tokens, components and styles
  live in code.
- **Client URL (optional):** the live product, to compare what's shipped
  against what's in the system.
- **Scope (optional):** full audit or focused on specific categories.
  Default: audit everything available.

At least one of Figma file or codebase is required. If neither is provided,
ask. Start once you have one.

## 2. Discovery

Before scoring anything, map what exists. This step is about understanding
the system's shape, not judging it.

### In code

Search for:
- **Token files:** JSON, YAML, JS/TS files with `tokens`, `theme`,
  `design-tokens`, `variables` in filenames or paths
- **CSS custom properties:** `--color-*`, `--spacing-*`, `--font-*`
- **Preprocessor variables:** `$color-*`, `$spacing-*` (Sass/Less)
- **Component directories:** React, Vue, Svelte, Web Components — note the
  framework and file conventions
- **Style utilities:** Tailwind config, Styled System themes, Stitches, etc.
- **Documentation:** Storybook config, MDX files, component READMEs
- **Lint rules:** Stylelint, ESLint plugins enforcing token usage

Record what you find in `notes/discovery.md` with file paths and counts.

### In Figma

Use the Figma MCP tools:
1. `create_session` with the file key
2. `get_libraries` — published components and styles
3. `get_variable_defs` — variable collections and modes
4. `search_design_system` — component inventory

Record the component count, style count, variable collections and their modes.

### Establish the relationship

Note which side is the source of truth, how values sync (manual, tokens
pipeline, Style Dictionary, Figma plugin, etc.), and whether a sync process
exists at all.

## 3. Audit

Work through each category. For every finding, record:
- **What:** the specific issue, with numbers and examples
- **Where:** file paths, Figma node names, or both
- **Severity:** Critical, Warning, or Info (see definitions below)
- **Status:** Known (citing the source), Assumed, or Open

Severity definitions:
- **Critical** — breaks accessibility, causes visual bugs, or blocks adoption
- **Warning** — inconsistency or gap that causes confusion or extra work
- **Info** — improvement opportunity, nice-to-have cleanup

### A. Design Tokens

| Check | What to look for |
|-------|-----------------|
| Naming convention | Are tokens named consistently? Count how many follow each pattern. |
| Completeness | Are all categories covered? Color, spacing, typography, sizing, border-radius, shadows, z-index, breakpoints, motion/duration. |
| Semantic layer | Are there semantic aliases? (`color.text.primary` → `color.neutral.900`) A system with only raw values forces every consumer to interpret. |
| Scale consistency | Do numeric scales follow a pattern? (4px spacing, type scale ratio, consistent color steps) |
| Theming | If multiple themes exist, do all semantic tokens have values for each? |
| Unused tokens | Tokens defined but never referenced in components. |
| Hardcoded values | Raw hex colors, pixel values, font stacks used in components instead of tokens. Grep for them. |

### B. Color System

| Check | What to look for |
|-------|-----------------|
| Contrast ratios | Do text/background pairings meet WCAG AA (4.5:1 normal, 3:1 large)? Check primary pairings. |
| Palette structure | Consistent step system (50–900 or similar)? Steps evenly distributed? |
| Semantic colors | Functional colors defined? (success, warning, error, info) Accessible text pairings for each? |
| Color count | Total unique colors in use vs. defined. A big gap means off-system usage. |

### C. Typography

| Check | What to look for |
|-------|-----------------|
| Type scale | Defined scale? Follows a ratio? |
| Font loading | Fonts declared with fallbacks? `font-display` set? |
| Responsive sizing | Type adapts across breakpoints? |
| Line height / letter spacing | Defined per scale step or ad-hoc? |
| Text styles coverage | Headings, body, caption, label, code, etc. all covered? |

### D. Spacing & Layout

| Check | What to look for |
|-------|-----------------|
| Spacing scale | Base unit exists? (4px, 8px) All values derive from it? |
| Layout tokens | Container widths, gutters, breakpoints tokenized? |
| Component consistency | Similar components use the same internal spacing? |

### E. Components

| Check | What to look for |
|-------|-----------------|
| Coverage | Which common patterns exist? (Button, Input, Select, Checkbox, Radio, Toggle, Modal, Toast, Tooltip, Card, Badge, Avatar, etc.) Which are missing? |
| Variant completeness | States covered? (default, hover, active, focus, disabled, loading, error) Sizes? (sm, md, lg) |
| Prop/API consistency | Similar components use similar prop names? (`size` vs `sz`, `variant` vs `type`, `disabled` vs `isDisabled`) |
| Composition | Components compose cleanly? Compound components where needed? |
| Documentation | Usage guidelines, examples, do's and don'ts? |

### F. Code–Design Parity

This is often where the most impactful findings are. Run this section whenever
both Figma and code are available.

| Check | What to look for |
|-------|-----------------|
| Token parity | Same tokens in both? Same names, same values? |
| Component parity | Same components in Figma and code? Same variants and states? |
| Naming alignment | Does `Button/Primary/Large` in Figma map to `<Button variant="primary" size="lg" />`? |
| Value drift | Any values out of sync? (`#1a73e8` in Figma, `#1a74e8` in code) |
| One-sided gaps | Things that exist in code but not Figma, or vice versa. |

### G. Accessibility

| Check | What to look for |
|-------|-----------------|
| Focus indicators | Focus styles defined and visible? Meet 3:1 contrast? |
| ARIA patterns | Interactive components follow WAI-ARIA authoring practices? |
| Motion | `prefers-reduced-motion` respected? Animation durations tokenized? |
| Touch targets | Interactive elements at least 44×44px on touch? |

### H. Architecture & Governance

| Check | What to look for |
|-------|-----------------|
| Package structure | Published as a consumable package? Versioned? |
| Breaking changes | Deprecation strategy? Migration guides? |
| Contribution model | Clear how to propose new components or tokens? |
| Automation | Lint rules or CI checks enforcing token usage? |

Read `references/scoring-rubric.md` for the letter-grade criteria per
category.

## 4. Resolve conflicts with the user (mid-run)

Whenever findings contradict existing decisions or are ambiguous, **stop and
ask before scoring**. Never guess.

Conflicts to raise:
- **Naming convention split:** two patterns with near-equal usage — which is
  the target?
- **Intentional exceptions:** something that looks inconsistent but may be
  deliberate (a one-off component with a unique API)
- **Contradiction with a Confirmed DL entry:** the design system does
  something a decision says it shouldn't, or vice versa
- **Scope ambiguity:** not clear whether something is part of the design
  system or application-specific code

How to ask:
- Use AskUserQuestion when available; otherwise ask in plain text.
- Group up to 4 conflicts per round.
- Show the evidence (file path, Figma node, exact values).

How to record the answer:
- **Settled:** draft a DL entry. Use **Confirmed (name, date)** if the person
  has authority, otherwise **Assumed**.
- **Can't answer yet:** draft an OQ entry. The audit marks that area **Open**
  and scores conservatively.

## 5. Recommendations

Write **5–10 prioritized recommendations**. Each includes:
- **What:** the specific change
- **Why:** the evidence, citing the category, check and finding
- **Impact:** High, Medium or Low
- **Effort:** High, Medium or Low
- **Priority:** quick win (high impact, low effort), strategic bet (high
  impact, high effort), or housekeeping (low impact, low effort)

Order by impact, then by effort. Include at least one quick win.

**Recommendations are not decisions.** They live in the deliverables only. The
orchestrator asks the lead designer which ones to adopt at phase end.

## 6. Deliverables

Build both every run. Name them:
- `<Client> — Design System Audit — <YYYY-MM-DD>`
- `<Client> — Design System Audit Checklist — <YYYY-MM-DD>`

If there is no client, use the design system's name, or "Design System Audit".

### Report doc

Use the Docs artifact type if available, otherwise a .docx file.

1. **Cover:** client, date, scope (what was audited: Figma file name, repo,
   live URL), and what was not audited
2. **Executive summary:** overall health in one paragraph, the top 3
   priorities, and the overall grade
3. **Scorecard:** one row per category with letter grade, critical/warning/info
   counts
4. **Findings by severity:** Critical first, then Warning, then Info. Each
   finding has the category, a title, description with evidence (file paths,
   Figma links, screenshots), and a recommendation
5. **Code–design parity map** (when both sources were audited): a table of
   tokens and components showing what exists in each side and what's drifted
6. **Checklist:** pass/fail per check, organized by category
7. **Recommendations:** the prioritized list from section 5
8. **Methodology:** what was audited, tools used, limitations, the scoring
   rubric reference

### Artifact page

Publish a shareable artifact with the scorecard, findings and checklist,
formatted as a clean, scannable page with color-coded severity badges. Use the
`guide` tool before your first publish if you haven't already this session.

### Raw data

If the audit produced scripts or data (token counts, contrast calculations,
naming pattern tallies), save them in `notes/` so the team can re-run them.

## 7. Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user,
if running standalone) a package containing:

- **Open questions:** gaps the audit surfaced that only the team can answer
  (e.g. "Is the 2px border-radius on Badge intentional, or should it follow
  the 4px system?"). Written as OQ rows: question, why it matters, evidence,
  who can answer. Use `OQ-new-1`, `OQ-new-2`; the orchestrator assigns real
  numbers.
- **Draft DL entries:** any naming or convention decisions settled during the
  audit (section 4), using `DL-new-1`, `DL-new-2`.
- **Recommendation list:** carried separately, for the adopt-or-not step at
  phase end.
- **Deliverable links:** links to the report doc and artifact page.

This skill does not produce research findings (no `RES-F` entries) or object
cards. Its output is a deliverable and open questions only.

## 8. Quality check

- Every score and finding is backed by a specific file, token, component or
  Figma node you actually reviewed.
- Every hardcoded value you flagged is real (you grepped for it).
- Contrast ratios were calculated, not guessed.
- No Confirmed DL entry is contradicted without being raised as a conflict.
- The scorecard grades match the rubric in `references/scoring-rubric.md`.
- The doc, artifact and checklist tell the same story with the same numbers.
- Open both deliverables and check they render.

When you deliver, give one line on the system's overall health (e.g. "B+
overall — strong tokens and color system, but significant code–design drift
in components"), then both deliverables, then the most important open question
or quick-win recommendation, then a note that the phase-end package is ready.
