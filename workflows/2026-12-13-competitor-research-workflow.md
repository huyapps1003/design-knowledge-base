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
  - skills/1-discover/competitor-research/SKILL.md
  - projects/growhall/
  - projects/toddle/
---

# Competitor research → product design brief

Two-cycle `deep-research` workflow: landscape first, design brief second, manual enhancement third. This run used 4 parallel subagents → 1 report writer per cycle.

> **Updated 2026-12-15:** the skill now runs 3 + 2 subagents on Sonnet with search budgets, and is chained with `competitor-ux-research`: the landscape hands a shortlist to the UX teardown, and the design brief is an optional pass after it. See `skills/1-discover/competitor-research/SKILL.md`. This note records the original run.

## When to use

- New client product with public website, no demo access
- Need both competitive landscape and designer-ready brief
- Skip if: no public presence, no competitors, or domain already known

## Inputs

| Input | Required | Example |
|---|---|---|
| Product URL | Yes | `https://www.example-product.com/` |
| Industry context | Yes | "K-12 digital content platform for schools" |
| Deliverable type | Yes | landscape / design brief / both |
| Known competitors | No | 2–3 named rivals |
| Constraints | No | Focus personas, geographic scope |

## Process

### Cycle 1 — Competitive landscape

Prompt: `Research [product] and its competitive landscape. Map product architecture, pricing, features, integrations, and competitor ecosystem.`

4 subagents:

| Agent | Scope |
|---|---|
| Product architecture | Features, pricing, integrations, buyer, origin |
| B2B competitors | School-licensed rivals — features, pricing, reviews, gaps |
| B2C competitors | Student-direct rivals — UX patterns, AI features, engagement |
| Market context | Size, growth, regulation, tech shifts |

→ Output: `deliverables/{Product} competitor landscape.md` + `research/{Product} competitor landscape/` (4 notes)

### Cycle 2 — Product design brief

Prompt: `Based on competitor landscape research in this repo, create a product design brief covering personas/JTBD, IA, core flows, UI patterns, feature map, and design principles.`

4 subagents:

| Agent | Scope |
|---|---|
| Personas & JTBD | Users, jobs-to-be-done, purchasing model, device constraints |
| IA & core flows | Content hierarchy, sitemap per persona, 5-6 core flows |
| UI patterns | Reading/assessment/progress/dashboard/AI/mobile patterns with specs |
| Feature map | Inventory table, confirmed vs. gap, table-stakes vs. differentiators, MVP tiers |

→ Output: `deliverables/{Product} product design brief.md` + `research/{Product} product design brief/` (4 notes)

### Cycle 3 — Enhancement pass

Read all 8 notes. Add what report writers drop:

- Design specs: typography scale table, color system, spacing, components
- Feature inventory table with ✅/🔶/❌ status codes
- Competitive gaps ranked by persona priority
- Missing citations from research notes

## Prompt template (subagent)

```
Research [specific topic] for [product] as a [industry] platform.
Objective: [1-sentence goal]
Key questions: [3-6 bullets]
Suggested sources: [source types to prioritize]
Constraints: [temporal, geographic, verification requirements]
Save output to [absolute path]/research_notes/[title]/[topic].md
**First read [skill path]/references/researcher.md for instructions.**
```

## Output structure

```
deliverables/
  {Product} competitor landscape.md    # landscape synthesis
  {Product} product design brief.md    # main deliverable
research/
  {Product} competitor landscape/      # 4 landscape notes
  {Product} product design brief/      # 4 brief notes
```

## Lessons

**What works:**
- Two sequential cycles > one large — brief subagents leverage landscape context
- 4 subagents per cycle — covers space without fragmenting
- Enhancement pass is essential — report writers drop specs, tables, ranked gaps
- `cited findings / inferences / gaps` note structure — separates fact from interpretation
- Research notes hold ~4x report detail — reusable for design decisions later

**Watch out for:**
- Cloud sessions can't reach competitor sites — use web search extended mode, note access gaps
- Most feature data is vendor self-reported — flag confidence explicitly
- Report writers may invent claims not in notes — cross-check before shipping
- Always build feature inventory table manually — report writers skip it
- Organize `research/` by report title from the start; everything goes in the project workspace, not the toolkit
