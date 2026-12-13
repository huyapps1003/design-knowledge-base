---
name: competitor-ux-research
description: Senior-designer competitor research from 3–5 competitor URLs: Nielsen heuristic teardown, feature matrix, positioning/pricing, recommendations, as a doc and a deck.
---

# Competitor UX Research

This skill produces client-ready competitor research at senior product designer level. It reviews only public pages and always delivers two things in English: a shareable **report doc** and a **slide deck**.

It is part of **product-dev-workflow** (Discover phase), and also works on its own. When a client repo exists, it follows the conventions in `product-dev-workflow/references/client-repo.md`, or the repo's own `product-truth/CONVENTIONS.md`, which wins.

## 0. Read existing context

If the orchestrator passed in context, or the user points to a client repo or Engagement Hub, read these first:
- **`ENGAGEMENT.md` or the hub:** client, goal, client URL, competitor list. Don't ask again for anything it already holds.
- **`product-truth/01-context/glossary.md`:** use the client's own terms when you compare features.
- **Existing `research/` files:** don't repeat findings that already exist; cite them instead. Note the highest `RES-F` number.
- **Decision log and open questions:** respect Confirmed decisions. Note any open questions this research could inform.

If none of these exist, carry on standalone.

## 1. Intake

- **Competitor URLs (required):** 3–5 of them. With fewer than 3, ask for more. With more than 5, ask which 5 to keep.
- **Client URL (optional):** if there is one, read the client's site first so the recommendations are specific to the client.
- **Client name and engagement name (optional):** used on the cover of the doc and deck.

Ask nothing else, and nothing the context already holds. Start once you have the URLs.

**Recommendation mode:**
- With a client URL: recommendations are specific to the client.
- Without one: recommendations are framed as **"Market patterns to adopt or avoid"**. Say this on the cover and in the executive summary.

## 2. Capture (public pages only)

For each competitor, plus the client if given, visit these pages if they exist: home, product or features, pricing, the sign-up or get-started landing page, help or docs home, and one key use-case page.

Rules:
- **Never sign up, log in, submit forms or start a trial.**
- Use a browser when one is available (Claude in Chrome or the built-in browser) so you see the rendered page. Check desktop width, plus one mobile-width view of the home page.
- Capture a screenshot of each key page as evidence. If the tools can't save screenshots as files, describe each screen precisely and tell the user that screenshots will need to be added by hand.
- If no browser is available, fall back to WebFetch for text and mark the run **text-only**.
- Record the capture date. Pricing and features change often.
- Label every source's confidence: **vendor marketing** for competitors' own pages, **public claim** for third-party pages.

Keep raw notes per competitor in `notes/<competitor>.md` before analysing anything.

## 3. Analysis

### 3a. Nielsen heuristic evaluation

Score each competitor on Nielsen's 10 usability heuristics:
1. Visibility of system status
2. Match between system and the real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

Give each heuristic a score from **1 to 5** (5 = excellent), with one or two pieces of evidence tied to a specific page or screenshot.

If a heuristic can't be judged from public pages (often 3, 5 and 9), mark it **N/O (not observable)**. Never average N/O in as a number. Report the average across observable heuristics only, with the count (for example "3.8 avg, 7/10 observable").

Log notable issues with Nielsen's severity scale (0–4), linked to their screenshots.

### 3b. Feature matrix

One table: competitors as columns, features grouped by theme as rows. Use:
- ✓ — clearly offered
- ◐ — partial, limited, or only on a higher tier
- ✗ — clearly absent
- ? — not visible on public pages

Add a short note to every ◐ and ? cell.

Also keep a **vocabulary list**: the words each competitor uses for its main things (for example "Workspace" vs "Project" vs "Board"). The `conceptual-data-model` skill reads this list.

### 3c. Positioning and pricing

For each competitor, record:
- Headline and value proposition (paraphrased)
- Target audience and segment
- Main claimed differentiator
- Primary call to action
- Pricing model, tiers, entry price, free plan or trial, and whether there is an enterprise or "contact sales" option
- Tone and visual identity, in one line

Place the competitors on a 2×2 positioning map. Pick the two axes that best separate them and explain why.

## 4. Recommendations

Write **5 to 8 prioritized recommendations**. Each one includes:
- **What:** the design move
- **Why:** the evidence, citing the heuristic, feature-matrix row or positioning finding
- **Impact:** High, Medium or Low
- **Effort:** High, Medium or Low
- **Priority:** quick win, strategic bet, or avoid

Order them by impact, then by effort. Include at least one "avoid" item.

**Recommendations are not decisions.** They live in the doc and deck only. The orchestrator asks the lead designer which ones to adopt at phase end. Only adopted ones become DL entries.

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

## 7. Quality check

- Every score and every ✓/✗ is backed by a page you actually reviewed.
- No N/O heuristic was given a number.
- Prices and capture date match your notes.
- Every recommendation cites evidence.
- The research file has findings only, each with a confidence label.
- The doc and deck tell the same story with the same numbers.
- Open both deliverables and check they render.

When you deliver, give one line on what came out of the research, then both deliverables. Note any limitations (for example a site that blocked the browser, or a text-only run). Also say that the phase-end package is ready.
