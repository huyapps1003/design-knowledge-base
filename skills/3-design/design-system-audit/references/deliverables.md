# Deliverables

Loaded by `SKILL.md` at step 6. Build both every run. Name them:
- `<Client> — Design System Audit — <YYYY-MM-DD>`
- `<Client> — Design System Scorecard — <YYYY-MM-DD>`

With no client, use the design system's name.

## Report doc

Docs type if available; otherwise a .docx file.

1. **Cover:** client, date, scope (Figma file, repo, live URL) and what was not audited
2. **Executive summary:** overall health in one paragraph, overall grade, top 3 priorities
3. **Scorecard:** one row per category: grade, and Critical / Warning / Info counts
4. **Findings by severity:** Critical, then Warning, then Info. Each with `RES-F` ID, category, title, evidence (paths, Figma links) and status
5. **Code–design parity map** (when both sources were audited): tokens and components, what exists on each side, and what has drifted
6. **Fit to this product:** objects, screens and states the project needs vs what the system offers
7. **Checklist:** pass / fail per check, by category
8. **Recommendations:** the prioritized list (quick wins first)
9. **Methodology:** sources, tools, limitations, link to the scoring rubric

## Scorecard page

A scannable page for the team: overall grade, category grades, severity counts, top findings with severity badges, and the checklist. Use the Dashboard type if available; otherwise publish a self-contained page as an artifact. If neither is available, include the scorecard in the report doc only.

## Raw data

Scripts and tallies stay in `notes/` in the project workspace so the audit can be rerun after fixes and compared.
