---
type: ai-workflow
title: Competitor research to product design brief
date: 2026-12-13
tool: claude
task: research-synthesis
industry: [education]
tags: [competitor-research, deep-research, design-brief, product-strategy]
rating: 4
status: final
related:
  - reports/GrowHall IBDP competitor landscape.md
  - reports/GrowHall product design brief.md
---

# Workflow: Competitor research → product design brief

Turn a product URL and industry context into a designer-ready product brief through two sequential deep-research cycles — first the competitive landscape, then the design brief — using Claude's `deep-research` skill with parallel subagents.

## When to use it

- Starting a new client project where you need to understand the product, its competitors, and the market before designing
- The product exists (has a website or app) but you haven't used it and can't get a demo
- You need a deliverable a product designer can use to design or redesign the entire product
- Research needs to cover multiple angles: product architecture, competitor UX, personas, information architecture, UI patterns, and feature scope

Not suitable for: products with no public presence, internal tools with no competitors, or when you already have deep domain knowledge and just need wireframes.

## Inputs

What to give the AI before starting:

1. **Product URL** — the main website of the product to research (e.g., `https://www.growhall.com/`)
2. **Industry context** — what space it's in, who the users are (e.g., "IBDP digital content platform for schools")
3. **What you need** — landscape report, design brief, or both
4. **Known competitors** (optional) — any competitors you already know about to seed the research
5. **Constraints** (optional) — specific personas to focus on, geographic scope, feature areas to prioritize

## Steps

### Phase 1: Competitive landscape (deep-research cycle 1)

**Goal:** Understand the product, its market position, and what competitors do well or poorly.

**Step 1.** Invoke the `deep-research` skill with a prompt like:

```
Research [product name] and its competitive landscape.
Understand the product architecture, pricing, features, and integrations.
Map the competitor ecosystem: who are the direct competitors, what do they
offer, and where are the gaps?
```

**Step 2.** The skill decomposes into 4 parallel research subagents:

| Subagent | Focus | Key questions |
|---|---|---|
| Product architecture | The product itself | What does it do? Pricing? Features? Integrations? Who buys it? |
| School/institutional competitors | B2B competitors | Who competes for the same buyer? Features, pricing, reviews, strengths/weaknesses? |
| Consumer/direct competitors | B2C competitors | Who competes for the same end user? What UX patterns do they use? |
| Market context & trends | Industry dynamics | Market size, growth, regulatory changes, technology shifts (e.g., AI, digital exams)? |

**Step 3.** A report writer subagent synthesizes all 4 research notes into a single landscape report.

**Output:** `reports/{Product} competitor landscape.md` + 4 research notes in `research/{Product} competitor landscape/`

### Phase 2: Product design brief (deep-research cycle 2)

**Goal:** Turn the landscape understanding into actionable design guidance.

**Step 4.** Invoke `deep-research` again, this time referencing the landscape:

```
Based on the competitor landscape research already in this repo, create a
product design brief that a product designer can use to design [product name]
from scratch. Cover personas with JTBD, information architecture, core user
flows, UI pattern recommendations, feature prioritization, and design principles.
```

**Step 5.** The skill decomposes into 4 parallel research subagents:

| Subagent | Focus | Key questions |
|---|---|---|
| Personas & JTBD | Who uses the product | Who are the personas? What are their jobs-to-be-done? How do they buy? Device constraints? |
| IA & core flows | Product structure | What's the content hierarchy? What are the top-level sections per persona? What are the 5-6 core user flows? |
| UI patterns & benchmarks | Design specifics | What reading/assessment/progress/dashboard/AI/mobile patterns do competitors use? Typography, color, spacing specs? |
| Feature map & scope | What to build when | Complete feature inventory, what's confirmed vs. gap, table-stakes vs. differentiators, MVP scope tiers? |

**Step 6.** A report writer synthesizes into the design brief.

**Output:** `reports/{Product} product design brief.md` + 4 research notes in `research/{Product} product design brief/`

### Phase 3: Enhancement pass

**Step 7.** Read all 8 research notes and identify specific data points, citations, and design specs that the report writer left out. Manually enhance the design brief with:

- Concrete design specifications (typography scale, color system, spacing, component patterns)
- Complete feature inventory table with status codes
- Competitive gaps ranked by persona and priority
- Additional research citations that strengthen recommendations
- Device and accessibility constraints for target markets

**Step 8.** Commit, push, and create PR.

## Prompt templates

### Landscape research subagent prompt (example)

```
Research [product name]'s product architecture as an [industry] platform.

Objective: Document the product's features, pricing, content scope,
integrations, AI capabilities, target buyer, and origin story.

Key questions:
- What subjects/features does it cover and at what depth?
- What is the exact pricing structure?
- What AI features does it offer?
- What integrations does it support?
- Who buys it and who uses it?
- What is its stated differentiation vs. competitors?

Suggested sources:
- The product's own website and pricing page
- Review sites (G2, Capterra, EdTech Impact)
- Crunchbase, LinkedIn for company background
- Industry comparison blogs

Constraints:
- Note when claims are vendor self-reported vs. independently verified
- Flag when a source could not be directly accessed

Save your output notes to [path]/research_notes/[title]/[topic].md

**As a first step, you must read [skill path]/references/researcher.md
for instructions on how to conduct research.**
```

### Design brief subagent prompt (example)

```
Research UI/UX patterns and design benchmarks for [product type] platforms.

Objective: Identify concrete design patterns for content reading, assessment
interfaces, progress visualization, teacher dashboards, AI assistants, and
mobile/responsive design — with specific measurements and specifications
a designer can use directly.

Key questions:
- What content reading patterns work for digital textbooks? (column width,
  annotation, math rendering)
- What assessment interface patterns are research-backed? (question flow,
  feedback timing, question types)
- How should progress be visualized in an academic context?
- What makes teacher dashboards actionable vs. just informational?
- How should an AI assistant be designed within a learning context?
- What are the mobile vs. tablet vs. laptop design considerations?

Suggested sources:
- Competitor help centers and feature documentation
- Academic HCI/education research (arxiv, Frontiers in Education)
- UX analysis sites (NN/g, lazarev.agency, Baymard)
- Platform design guidelines (W3C WCAG, Apple HIG)
- Edtech UX case studies

Save your output notes to [path]/research_notes/[title]/[topic].md

**As a first step, you must read [skill path]/references/researcher.md
for instructions on how to conduct research.**
```

## Example output

The GrowHall research produced:

- **Competitor landscape report** (43 lines) — product overview, 4 competitor categories, market dynamics, strategic implications
- **Product design brief** (214 lines) — 3 personas with JTBD, 5-level content hierarchy, sitemap per persona, 6 core user flows, UI pattern specs with citations, design specifications (typography/color/spacing), complete feature inventory table, competitive gaps ranked by persona, 3-tier feature roadmap, 7 design principles, open design challenges
- **8 research notes** (total ~1,800 lines) — each with cited findings, inferences, and gaps sections

See `reports/GrowHall product design brief.md` for the full example.

## What worked

- **Two sequential cycles beat one big one.** The design brief subagents produced much better output because the landscape research was already in the repo as context. Personas, IA decisions, and feature prioritization all reference competitive findings.
- **4 subagents per cycle is the sweet spot for product research.** Enough parallelism to cover the space, not so many that findings fragment.
- **The enhancement pass is essential.** Report writers compress aggressively — concrete specs (typography tables, color rules, spacing numbers), feature inventory tables, and ranked gap analyses consistently get left out of the synthesized report and need to be added manually.
- **Cited findings + inferences + gaps structure** in research notes makes it easy to distinguish fact from interpretation later.
- **Research notes as a durable asset.** The 8 notes contain ~4x the detail of the reports and are reusable when the brief needs updating or when design decisions need justification.

## What to watch out for

- **Network restrictions block direct site access.** In cloud environments, competitor websites are often unreachable. Web search with extended mode compensates well — search result snippets, help center articles, and review sites often contain the needed details. Always note when a source couldn't be directly accessed.
- **Vendor self-reported claims dominate.** Most product feature information comes from the vendor's own marketing. Flag this explicitly — "self-reported" vs. "independently verified" — so the designer knows which claims need validation.
- **No independent reviews for newer products.** Small or recently launched products may have zero G2/Capterra/EdTech Impact reviews. This is a gap, not a research failure — note it and move on.
- **The report writer may invent structure not in the notes.** Cross-check the final report against research notes. If a claim doesn't trace back to a note, it may be hallucinated or over-inferred.
- **Don't skip the feature inventory table.** Designers need a scannable overview of "what exists vs. what's missing vs. who has it." The report writer almost never produces this unprompted — build it in the enhancement pass from the feature map research note.
- **Research notes accumulate — organize early.** Use `research/{report title}/` folders from the start to keep notes grouped by the report they support. Otherwise the research folder becomes unnavigable fast.
