---
name: competitor-ux-research
description: Senior-designer UX teardown of 3–5 competitor URLs - Nielsen heuristic scoring, feature matrix, positioning/pricing, recommendations, as a doc and a deck. Usually runs after competitor-research, using its shortlist. If the user only has a product URL and needs to find competitors first, run competitor-research instead.
---

# Competitor UX Research

This skill produces client-ready competitor research at senior product designer level. It reviews only public pages and always delivers two things in English: a shareable **report doc** and a **slide deck**.

It is part of **product-dev-workflow** (Discover phase) and is the second link in the Discover chain: `competitor-research` maps the market and shortlists competitors, then this skill tears down their UX. It also works on its own. When a client repo exists, it follows the conventions in `product-dev-workflow/references/client-repo.md`, or the repo's own `product-truth/CONVENTIONS.md`, which wins.

## 0. Read existing context

If the orchestrator passed in context, or the user points to a client repo or Engagement Hub, read these first:
- **`ENGAGEMENT.md` or the hub:** client, goal, client URL, competitor list. Don't ask again for anything it already holds.
- **`product-truth/01-context/glossary.md`:** use the client's own terms when you compare features.
- **Market landscape:** if a `research/*-market-landscape.md` file exists (from `competitor-research`), read it first. Take its **UX teardown shortlist** as your competitor URLs, reuse its market context and positioning lines, and cite its `RES-F` findings instead of re-researching them. Spend your effort on what it leaves out: live-page UX, features and pricing tiers.
- **Existing `research/` files:** read the index in `research/README.md` first and open only the files about these competitors. Don't repeat findings that already exist; cite them instead. Note the highest `RES-F` number.
- **Decision log and open questions:** respect Confirmed decisions. Note any open questions this research could inform.

If none of these exist, carry on standalone.

## 1. Intake

- **Competitor URLs (required):** 3–5 of them, from the landscape shortlist if one exists. With no shortlist and fewer than 3 URLs, offer to run `competitor-research` first, or ask for more. With more than 5, ask which 5 to keep.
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

Once the analysis is finished, read `references/deliverables.md` for the report doc and slide deck specs and build both.

## 6. Phase-end package

At the end of the run, follow section 6 of `references/deliverables.md`. Don't write to the client repo yourself.

## 7. Quality check

- Every score and every ✓/✗ is backed by a page you actually reviewed.
- No N/O heuristic was given a number.
- Prices and capture date match your notes.
- Every recommendation cites evidence.
- The research file has findings only, each with a confidence label.
- The doc and deck tell the same story with the same numbers.
- Open both deliverables and check they render.

When you deliver, give one line on what came out of the research, then both deliverables. Note any limitations (for example a site that blocked the browser, or a text-only run). Also say that the phase-end package is ready.
