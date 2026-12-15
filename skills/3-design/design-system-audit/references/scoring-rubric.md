# Scoring Rubric

Use this rubric to assign letter grades per audit category.

## Grade definitions

| Grade | Criteria |
|-------|----------|
| A | No critical findings. 0–1 warnings. Consistent, complete, well-documented. |
| A- | No critical findings. 2–3 warnings. Minor gaps that don't impact daily use. |
| B+ | No critical findings. 4–5 warnings. Some inconsistencies but generally solid. |
| B | 0–1 critical findings. Multiple warnings. Works but has clear improvement areas. |
| B- | 1–2 critical findings. Many warnings. Requires attention. |
| C | Multiple critical findings. Significant gaps in coverage or consistency. |
| D | Fundamental issues with structure, accessibility, or consistency. Major rework needed. |
| F | No real system in place, or actively harmful (e.g. fails basic accessibility). |

## Per-category criteria

### Tokens
- **A:** Consistent naming, complete coverage (color, spacing, typography, sizing, radius, shadow, z-index, breakpoints, motion), semantic layer, theming support.
- **B:** Mostly consistent, some categories covered, partial semantic layer.
- **C:** Inconsistent naming, major gaps, no semantic layer.
- **D/F:** Few or no tokens, raw values everywhere.

### Colors
- **A:** Consistent palette steps, all WCAG AA compliant, semantic colors defined, dark mode complete.
- **B:** Good palette, most contrast passes, some semantic colors.
- **C:** Inconsistent steps, several contrast failures, no semantic layer.
- **D/F:** Random hex values, major accessibility failures.

### Typography
- **A:** Clear scale with ratio, responsive, complete styles, proper font loading.
- **B:** Defined scale, most styles covered, some responsive handling.
- **C:** Ad-hoc sizing, missing styles, no responsive strategy.
- **D/F:** No type system, inline font declarations.

### Spacing & Layout
- **A:** Consistent base unit, all spacing tokenized, layout tokens defined.
- **B:** Base unit exists, mostly followed, some hardcoded spacing.
- **C:** Inconsistent spacing, frequent hardcoded values.
- **D/F:** No spacing system.

### Components
- **A:** 90%+ common UI patterns covered, full state/variant coverage, documented, accessible.
- **B:** 70–90% coverage, most states covered, some docs.
- **C:** 50–70% coverage, missing states, minimal docs.
- **D/F:** Under 50% coverage, inconsistent APIs.

### Code–Design Parity
- **A:** 95%+ alignment in tokens, components, naming and values.
- **B:** 80–95% alignment, minor drift.
- **C:** 60–80% alignment, significant naming or value mismatches.
- **D/F:** Under 60% alignment, separate systems with no sync.

### Accessibility
- **A:** Focus styles, ARIA patterns, motion preferences, touch targets all addressed.
- **B:** Most bases covered, minor gaps.
- **C:** Partial coverage, several WCAG failures.
- **D/F:** No systematic accessibility approach.

### Architecture & Governance
- **A:** Versioned package, deprecation strategy, contribution docs, CI enforcement.
- **B:** Published package, some process docs.
- **C:** Shared code but no formal package or process.
- **D/F:** Copy-paste distribution, no governance.
