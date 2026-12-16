# Deliverables and phase-end package

Loaded by `SKILL.md` at steps 6 and 7. Section numbers match the skill.

## 6. Deliverables

Build both every run. Name them:
- `<Client> — Design System Audit — <YYYY-MM-DD>`
- `<Client> — Design System Maturity Profile — <YYYY-MM-DD>`

With no client, use the design system's name.

### 6.1 Report doc

Docs type if available; otherwise a .docx file.

1. **Cover:** client, date, scope (Figma file, repo, live URL) and what was not audited
2. **Executive summary:** the one-line headline, overall health in one paragraph, top 3 priorities
3. **Maturity profile:** the six areas on a hexagon radar, then a table with one row per area: level (or *not assessed*, with why), what it means, one line of evidence, and Blocker / Major / Minor / Cosmetic counts
4. **Change since last audit** (re-audits only): level per area then and now, overlaid on the radar; findings fixed; new findings
5. **Findings by severity:** Blocker, Major, Minor, then Cosmetic, each labelled with when to fix. Each with `RES-F` ID, area and category, title, evidence (paths, Figma links, page URLs), confidence, and whether a second designer has confirmed it. Not-a-problem items go in an appendix
6. **Code–design parity map** (when both sources were audited): tokens and components, what exists on each side, and what has drifted
7. **Fit to this product:** objects, flow states and (if it exists) screens the project needs vs what the system offers; say what wasn't checked yet
8. **Checklist:** pass / fail per check, by category
9. **Recommendations:** the prioritized list (quick wins first)
10. **Methodology:** sources, tools, limitations, the rating scales (adapted from NN/g's design-system maturity rubric and Nielsen's severity ratings), and who confirmed severities

### 6.2 Maturity profile page

A scannable page for the team: the headline, the six-area hexagon radar (with the previous audit overlaid on re-audits), each area's level and what it means, severity counts, top findings with severity badges and when to fix, and the checklist. Use the Dashboard type if available; otherwise publish a self-contained page as an artifact. If neither is available, include the profile in the report doc only.

### 6.3 Raw data

Scripts, tallies and the discovery inventory go in `research/YYYY-MM-DD-design-system-audit/` in the project workspace, next to the research file, so the audit can be rerun after fixes and compared. Add an `INDEX.md` listing each file.

## 7. Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user):
- **Research file** `research/YYYY-MM-DD-design-system-audit.md`: header, scope, sources audited, maturity profile (level and evidence per area), change since last audit (re-audits), findings as `RES-Fnn` (continuing numbering) with severity, evidence, confidence and confirmation status. **No recommendations.** It ends with a fixed section:
  - **`## Design system summary`**: system name, where the source of truth lives, token naming convention, component inventory (name, variants, Figma/code parity), components flagged missing or drifted, and what wasn't checked yet (e.g. screen coverage). `ia-navigation` and `design-handoff-spec` read this section.
- **Raw data folder** `research/YYYY-MM-DD-design-system-audit/` with `INDEX.md`.
- **Draft DL entries** (`DL-new-n`) for conventions settled in step 4.
- **Draft OQs** (`OQ-new-n`): question, why it matters, evidence, who can answer.
- **Recommendation list** for the adopt-or-not step.
- **Deliverable links.**
