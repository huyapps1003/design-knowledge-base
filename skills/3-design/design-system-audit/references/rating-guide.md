# Rating guide

Loaded by `SKILL.md` at steps 3 and 6. Two scales, both adapted from Nielsen Norman Group:

- **Maturity level** for each area of the system, adapted from NN/g's design-system maturity rubric (1–5, Absent → Exceptional)
- **Severity** for each finding, adapted from Nielsen's severity ratings for usability problems (0–4)

Use the words, not just the numbers. A reader should understand a rating without a legend.

## 1. Maturity levels

| Level | Name | What it means | What to do |
|---|---|---|---|
| 1 | **Absent** | No intentional structure or ownership | Start from basics |
| 2 | **Emerging** | Some early effort, but inconsistent or hard to sustain | Make it consistent before scaling |
| 3 | **Functional** | A defined approach covers routine needs, but it's fragile under change | Strengthen the weak spots |
| 4 | **Strong** | Consistent, clearly owned and reliably applied | Maintain and refine |
| 5 | **Exceptional** | Mature, continuously improving and resilient through major change | Keep it there |

**Not assessed:** use when an area's source wasn't available (e.g. consistency with only Figma or only code, or product fit before Define). Never rate something you couldn't see as Absent.

## 2. The six areas

The nine check categories in `audit-checks.md` roll up into six areas, so the result can be shown as one hexagon profile.

| Area | Check categories |
|---|---|
| **Foundations** | A. Tokens · B. Color · C. Typography · D. Spacing & layout |
| **Components** | E. Components |
| **Accessibility** | G. Accessibility, plus contrast checks from B |
| **Consistency** | F. Code–design parity and shipped drift |
| **Governance** | H. Architecture & governance |
| **Product fit** | I. Fit to this product |

## 3. Rating an area

1. **Blockers cap the level.** Any Blocker finding caps the area at **Emerging**. Two or more Majors cap it at **Functional**.
2. **Then match the description** below. Pick the highest level whose description is fully true.
3. **Write one line of evidence** for the level, citing findings (e.g. "Functional: 4-step spacing scale used in 80% of components; 19 hardcoded values (RES-F12)").

### Foundations
- **Emerging:** Some tokens exist, naming is mixed, raw values are common.
- **Functional:** Tokens cover the main categories with one naming style; no semantic layer, or gaps in scales.
- **Strong:** Complete token set with a semantic layer, consistent scales, few hardcoded values.
- **Exceptional:** Plus theming, lint enforcement, and tokens used everywhere.

### Components
- **Emerging:** Under half of common patterns exist; states and APIs vary.
- **Functional:** Most common patterns exist; some states, sizes or docs missing.
- **Strong:** 90%+ coverage, full states and variants, consistent APIs, documented.
- **Exceptional:** Plus composition patterns, usage guidance and examples kept current.

### Accessibility
- **Emerging:** Contrast failures in core pairings, focus styles missing or invisible.
- **Functional:** Text contrast passes AA; gaps in non-text contrast, focus, ARIA or motion.
- **Strong:** Contrast (text and non-text), focus, ARIA patterns, motion preferences and target sizes all meet WCAG 2.2 AA.
- **Exceptional:** Plus accessibility built into components by default and checked in CI.

### Consistency
- **Emerging:** Figma and code are effectively separate systems.
- **Functional:** Same core tokens and components, with noticeable naming or value drift.
- **Strong:** 95%+ alignment; live product uses the system with little drift.
- **Exceptional:** Plus automated sync between Figma and code.

### Governance
- **Emerging:** Shared code or files, no versioning or ownership.
- **Functional:** Versioned package or library; contribution and deprecation informal.
- **Strong:** Clear owners, contribution model, deprecation and migration guides.
- **Exceptional:** Plus enforced in CI and measured over time.

### Product fit
- **Emerging:** Most of this product's objects and states need new components.
- **Functional:** Main objects covered; several states (empty, error, permission) or object views need new components.
- **Strong:** Nearly every object, flow state and screen type can be built from existing components.
- **Exceptional:** Plus names align with the glossary and patterns match the product's domain.

## 4. The headline (no overall grade)

Don't average areas into one score: the shape of the profile is the result. Lead with a one-line headline instead:

> **{Typical level} overall: {strongest area} is {level}; {weakest area} is {level}, so start there.**

- **Typical level** is the median of assessed areas, but if **Accessibility**, **Components** or **Product fit** is two or more levels below it, the headline leads with that area instead (e.g. "Accessibility is Emerging: fix that before anything else").
- Show the six levels as a hexagon radar on the profile page and in the report. Read it for valleys (where to invest) and spikes (what to protect).

## 5. Severity of findings

| Rating | Name | What it means | When to fix |
|---|---|---|---|
| 4 | **Blocker** | Breaks accessibility, causes visible bugs, or stops teams using the system | Before release |
| 3 | **Major** | Causes confusion, rework or inconsistent UI | Next |
| 2 | **Minor** | Small inconsistency or gap with low impact | When convenient |
| 1 | **Cosmetic** | Tidy-up only | If time allows |
| 0 | **Not a problem** | Looked like an issue but is intentional or acceptable | Keep for the record, don't count |

Severity weighs how often teams hit the problem, how much it hurts when they do, and whether it keeps coming back.

**Second opinion:** Nielsen found severity ratings from a single evaluator too unreliable to trust. Mark every Blocker and Major as **to confirm**; a second designer confirms or changes them during the review before the report goes out.
