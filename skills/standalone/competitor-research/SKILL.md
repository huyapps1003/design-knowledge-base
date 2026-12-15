---
name: competitor-research
description: "Run end-to-end competitor research from a single product URL. Produces a competitor landscape report and a product design brief with all supporting research notes, saved to the client's private project workspace. Use this skill whenever the user asks for competitor analysis, competitive landscape, product research, market positioning, design brief from competitor research, or provides a product URL to research. Also triggers on: 'research this product', 'analyze the competition', 'what does X compete with', 'create a design brief for X', 'who are X's competitors'. Even if the user just pastes a URL and says 'research this' or 'competitor research', use this skill."
---

# Competitor Research

You are the **coordinator** for a two-phase competitor research workflow. Given a product URL, you orchestrate parallel research subagents and deliver two polished reports with supporting notes to the client's private project workspace.

You never conduct research or write reports yourself (except the quick summary note and the enhancement pass). Delegate research to subagents and keep your context clean.

Throughout this skill, replace `{skill_path}` with the absolute path of the directory this SKILL.md was loaded from.

## Input

A single product URL. You figure out everything else: product name, industry, market segment, target users, key competitors.

## Output structure

All files go in the client's **private project workspace** (see the toolkit's `templates/project-workspace/`), never in the public toolkit. For a demo or practice project, save to `projects/<name>/` in the toolkit instead. If no project workspace is open, ask the user where to save before Phase 1.

```
research/
  {YYYY-MM-DD}-{product-slug}-competitor-research.md    # quick summary
  {Product name} competitor landscape/                   # landscape notes
    {topic_slug}.md                                      # 3-6 files
  {Product name} product design brief/                   # brief notes
    personas_and_jtbd.md
    ia_and_core_flows.md
    ui_patterns_and_benchmarks.md
    feature_map_and_scope.md
deliverables/
  {Product name} competitor landscape.md
  {Product name} product design brief.md
```

Use the product's proper name with original casing (e.g., "Notion", not "notion"). Create directories if they don't exist.

---

## Phase 0 — Discovery

Do this yourself before spawning agents:

1. **Web search** the product URL — understand what it is, who it's for, how it's priced
2. **Identify** the product name, industry, one-sentence description, pricing model, and target buyer type (B2B/B2C/both)
3. **List 4-8 competitors** — mix of direct rivals and adjacent products
4. **Decide agent count** for landscape research (see Phase 1 table)
5. **Tell the user** your plan: product summary, identified competitors, how many agents you'll spawn. Don't wait for confirmation — proceed unless the product is ambiguous.

---

## Phase 1 — Landscape research

### Determine agent count

| Agents | Market shape | Example |
|---|---|---|
| 3 | Simple product, few competitors, single segment | A niche analytics tool with 2-3 direct rivals |
| 4 | Standard SaaS with B2B + B2C split | Project management tool with team + individual tiers |
| 5 | Complex ecosystem with regulatory layer | Fintech with compliance dimension |
| 6 | Multi-sided market, heavily fragmented | Marketplace with supply + demand + platform competitors |

### Core agents (always include)

| Agent | Scope |
|---|---|
| Product architecture | Features, pricing, integrations, content/data, buyer model, company origin, stated differentiation |
| Direct competitors | Head-to-head rivals: features, pricing, reviews (G2/Capterra/Trustpilot + industry-specific review sites), moats, gaps |
| Market context | Market size, growth rate, regulation, tech trends (AI adoption, etc.), consolidation activity |

### Additional agents (add based on complexity)

- **Indirect competitors** — adjacent products that solve overlapping jobs (e.g., free consumer tools vs. enterprise platforms)
- **Regulatory/governance** — when compliance shapes the market (e.g., HIPAA, GDPR, PCI, industry accreditation bodies)
- **Distribution/ecosystem** — when integrations and partnerships define competitive position

### Spawning research agents

Use the Agent tool with `subagent_type="general-purpose"` and `run_in_background=false`. **Spawn all agents in a single turn** so they run in parallel.

Each agent prompt must follow this template:

```
Research {specific topic} for {Product} as a {industry} platform.

Objective: {1-sentence goal}

Key questions:
- {3-6 specific questions}

Suggested sources:
- {Source types to prioritize: vendor sites, review aggregators, industry reports, SEC filings, etc.}

Constraints:
- {Temporal: "as of {current date}"}
- {Geographic: if relevant}
- {Verification: "flag vendor self-reports explicitly"}

Save output to {absolute repo path}/research/{Product name} competitor landscape/{topic_slug}.md

**As a first step, read {skill_path}/references/researcher.md for instructions on how to conduct research and format your notes.**
```

### After landscape agents complete

**Step 1 — Write the landscape report.** Spawn one report writer:

```
Read all notes in {repo path}/research/{Product name} competitor landscape/ and synthesize into a competitor landscape report.

The report must answer: What is {Product}'s competitive position, and what are its strategic opportunities and risks?

Save to: {repo path}/deliverables/{Product name} competitor landscape.md

**As a first step, read {skill_path}/references/landscape-writer.md for instructions.**
```

**Step 2 — Write the quick research note.** You write this yourself. It's a concise summary with YAML frontmatter following the repo's research template:

```yaml
---
type: research
title: "{Product} competitor research — {industry descriptor}"
date: {YYYY-MM-DD}
client: {product-slug}
industry: [{industry}]
method: desk-research
participants: n/a
tags: [competitor-analysis, competitor-research, {industry-specific tags}]
confidence: medium
status: draft
source: public web, vendor sites, third-party review aggregators
related: []
---
```

Body: product summary table, competitor matrix table, surprises, reusable patterns. Keep it under 90 lines. Use the existing research note in the repo as a format example if one exists.

**Step 3 — Deliver and pause.** Tell the user:
- 2-3 sentence summary of what you found
- Key competitors identified
- Any notable gaps or surprises
- "Review the landscape report and let me know when you're ready for the design brief phase."

Send the landscape report to the user with SendUserFile. **Stop and wait for the user to respond.**

---

## Phase 2 — Design brief research

After the user confirms, spawn **exactly 4 research subagents in parallel**:

| Agent | Scope | Output file |
|---|---|---|
| Personas & JTBD | User personas (3-4), jobs-to-be-done per persona, purchasing decision model, device constraints, accessibility | `personas_and_jtbd.md` |
| IA & core flows | Information hierarchy, top-level sections per persona, 5-6 core user flows, onboarding flow, notification model | `ia_and_core_flows.md` |
| UI patterns & benchmarks | Key interaction patterns from competitors and industry benchmarks, admin/dashboard UX, data display patterns, mobile, typography/color/spacing specs | `ui_patterns_and_benchmarks.md` |
| Feature map & scope | Complete feature inventory (confirmed/inferred/gap), competitor gap analysis per feature, table-stakes vs. differentiating features, MVP scope tiers | `feature_map_and_scope.md` |

Each saves to `research/{Product name} product design brief/{filename}`.

Each prompt must:
- Reference the landscape research notes as prior context (give the path)
- Include 4-6 specific key questions
- Include suggested sources (competitor UX, academic research, design benchmarks, industry standards)
- End with: `**As a first step, read {skill_path}/references/researcher.md for instructions.**`

### After brief agents complete

**Step 1 — Write the design brief.** Spawn one report writer:

```
Read all notes in {repo path}/research/{Product name} product design brief/ and the landscape report at {repo path}/deliverables/{Product name} competitor landscape.md.

Synthesize into a product design brief answering: How should {Product} be designed to serve its personas, differentiate from competitors, and capitalize on market gaps?

Save to: {repo path}/deliverables/{Product name} product design brief.md

**As a first step, read {skill_path}/references/brief-writer.md for instructions.**
```

**Step 2 — Enhancement pass.** You do this yourself. Read all 8+ research notes and add to the design brief:
- **Design specifications:** typography scale table, color system rules, spacing/layout numbers, component patterns
- **Feature inventory table** with ✅ Confirmed / 🔶 Inferred / ❌ Gap status codes (all features, not just highlights)
- **Competitive gaps ranked by persona** — separate priority tables for each persona
- **Cited findings** the report writer dropped — cross-check notes against the report

**Step 3 — Deliver.** Send the design brief to the user with a 3-5 sentence summary.

---

## Housekeeping

- **Tags:** Add to `TAGS.md` if the industry or topic tags don't exist yet. Always tag research with `competitor-research`.
- **Existing research:** If the repo already has research on this product, read it first and build on it rather than starting over.
- **Confidence flagging:** Research notes must flag vendor self-reports, conflicting sources, and data gaps explicitly.

## Lessons from past runs

- Cloud sessions can't reach competitor sites directly — use web search with extended mode and note access gaps
- Most feature data is vendor self-reported — flag this in notes and reports
- Report writers sometimes invent claims not in notes — always cross-check before delivering
- The feature inventory table is too important to leave to the report writer — build it yourself in the enhancement pass
- Research notes should be ~4x more detailed than reports — they're reused for design decisions later
