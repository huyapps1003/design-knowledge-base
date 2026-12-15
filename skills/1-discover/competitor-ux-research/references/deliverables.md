# Deliverables and phase-end package

Loaded by `SKILL.md` only when this step starts. Section numbers match the skill.

## 5. Deliverables

Build both every run, after the analysis is finished. Name them:
- `<Client> — Competitor Research Report — <YYYY-MM-DD>`
- `<Client> — Competitor Research Deck — <YYYY-MM-DD>`

These are private artifacts, so the real client name is fine. If there is no client, use "Market scan".

**Report doc:** use the Docs artifact type if available, otherwise a .docx file.
1. Cover: client, date, competitors, mode, and capture scope (public pages, captured on date X)
2. Executive summary: 5 bullets maximum
3. Method and limitations: public pages only, N/O policy, the text-only flag if it applies
4. Competitor profiles with annotated screenshots
5. Heuristic scorecard and key issues
6. Feature matrix
7. Positioning and pricing, including the 2×2 map
8. Recommendations
9. Appendix: pricing tables, the pages reviewed with URLs, the vocabulary list, and open questions

**Slide deck:** use the Slides artifact type if available, otherwise a .pptx file. Aim for 12–16 slides:
- Title
- Executive summary
- 2×2 landscape map
- One slide per competitor: annotated hero screenshot, 3 strengths and 3 weaknesses
- Heuristic heatmap
- Condensed feature matrix: the 10–12 rows that differentiate most
- Pricing comparison
- Recommendations: 2 slides, quick wins and strategic bets
- Next steps

**Annotating screenshots:** numbered callouts with captions underneath. Green for good practice, red for an issue, amber for a neutral observation. No more than 4 callouts per screenshot.

## 6. Phase-end package

When the run ends, don't write to the client repo yourself. Hand the orchestrator (or the user, if running standalone) a package containing:

- **Research file:** `research/YYYY-MM-DD-competitor-research.md` in the repo's research format:
  - file header with Status, Owner and Cites lines
  - scope, method and capture date
  - **numbered findings `RES-Fnn`**, continuing from the highest existing number; each has its evidence and confidence label
  - the heuristic scorecard
  - the feature matrix
  - the positioning and pricing summary
  - the vocabulary list
  - open questions
  - links to the doc and deck

  It contains **no recommendations**. Findings only.
- **Open questions:** anything the research surfaced that only the client can answer, written as OQ rows (question, why it matters for design, evidence, who can answer). Leave IDs as `OQ-new-1`, `OQ-new-2` and so on; the orchestrator numbers them.
- **Recommendation list:** carried separately, for the adopt-or-not step at phase end.
