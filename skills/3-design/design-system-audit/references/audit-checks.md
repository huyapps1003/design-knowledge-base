# Audit checks

Loaded by `SKILL.md` at step 3. Work through each category that the scope covers. Record every finding with what, where, severity and status.

## Severity
- **Critical** — breaks accessibility, causes visual bugs, or blocks adoption
- **Warning** — inconsistency or gap that causes confusion or extra work
- **Info** — improvement opportunity, nice-to-have cleanup

## A. Design Tokens

| Check | What to look for |
|-------|-----------------|
| Naming convention | Are tokens named consistently? Count how many follow each pattern. |
| Completeness | Are all categories covered? Color, spacing, typography, sizing, border-radius, shadows, z-index, breakpoints, motion/duration. |
| Semantic layer | Are there semantic aliases? (`color.text.primary` → `color.neutral.900`) A system with only raw values forces every consumer to interpret. |
| Scale consistency | Do numeric scales follow a pattern? (4px spacing, type scale ratio, consistent color steps) |
| Theming | If multiple themes exist, do all semantic tokens have values for each? |
| Unused tokens | Tokens defined but never referenced in components. |
| Hardcoded values | Raw hex colors, pixel values, font stacks used in components instead of tokens. Grep for them. |

## B. Color System

| Check | What to look for |
|-------|-----------------|
| Contrast ratios | Do text/background pairings meet WCAG AA (4.5:1 normal, 3:1 large)? Check primary pairings. |
| Palette structure | Consistent step system (50–900 or similar)? Steps evenly distributed? |
| Semantic colors | Functional colors defined? (success, warning, error, info) Accessible text pairings for each? |
| Color count | Total unique colors in use vs. defined. A big gap means off-system usage. |

## C. Typography

| Check | What to look for |
|-------|-----------------|
| Type scale | Defined scale? Follows a ratio? |
| Font loading | Fonts declared with fallbacks? `font-display` set? |
| Responsive sizing | Type adapts across breakpoints? |
| Line height / letter spacing | Defined per scale step or ad-hoc? |
| Text styles coverage | Headings, body, caption, label, code, etc. all covered? |

## D. Spacing & Layout

| Check | What to look for |
|-------|-----------------|
| Spacing scale | Base unit exists? (4px, 8px) All values derive from it? |
| Layout tokens | Container widths, gutters, breakpoints tokenized? |
| Component consistency | Similar components use the same internal spacing? |

## E. Components

| Check | What to look for |
|-------|-----------------|
| Coverage | Which common patterns exist? (Button, Input, Select, Checkbox, Radio, Toggle, Modal, Toast, Tooltip, Card, Badge, Avatar, etc.) Which are missing? |
| Variant completeness | States covered? (default, hover, active, focus, disabled, loading, error) Sizes? (sm, md, lg) |
| Prop/API consistency | Similar components use similar prop names? (`size` vs `sz`, `variant` vs `type`, `disabled` vs `isDisabled`) |
| Composition | Components compose cleanly? Compound components where needed? |
| Documentation | Usage guidelines, examples, do's and don'ts? |

## F. Code–Design Parity

This is often where the most impactful findings are. Run this section whenever
both Figma and code are available.

| Check | What to look for |
|-------|-----------------|
| Token parity | Same tokens in both? Same names, same values? |
| Component parity | Same components in Figma and code? Same variants and states? |
| Naming alignment | Does `Button/Primary/Large` in Figma map to `<Button variant="primary" size="lg" />`? |
| Value drift | Any values out of sync? (`#1a73e8` in Figma, `#1a74e8` in code) |
| One-sided gaps | Things that exist in code but not Figma, or vice versa. |

## G. Accessibility

| Check | What to look for |
|-------|-----------------|
| Focus indicators | Focus styles defined and visible? Meet 3:1 contrast? |
| ARIA patterns | Interactive components follow WAI-ARIA authoring practices? |
| Motion | `prefers-reduced-motion` respected? Animation durations tokenized? |
| Touch targets | Interactive elements at least 44×44px on touch? |

## H. Architecture & Governance

| Check | What to look for |
|-------|-----------------|
| Package structure | Published as a consumable package? Versioned? |
| Breaking changes | Deprecation strategy? Migration guides? |
| Contribution model | Clear how to propose new components or tokens? |
| Automation | Lint rules or CI checks enforcing token usage? |

## I. Fit to this product

Run when the project workspace has an object registry, flows or a screen map.

| Check | What to look for |
|-------|-----------------|
| Object coverage | Each core object (`OBJ`) has the components it needs to be listed, shown, created and edited |
| Screen coverage | Each screen type in `05-structure/screen-map.md` can be built from existing components |
| State coverage | Empty, error, loading and permission states that the flows (`FL`) need have components or patterns |
| Vocabulary | Component and token names don't clash with glossary terms (e.g. a `Card` component vs a "card" domain object) |

## Grading

Grade each category with `references/scoring-rubric.md`.
