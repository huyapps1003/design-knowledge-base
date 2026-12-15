---
name: competitor-research
description: "Run end-to-end competitor research from a single product URL. Produces a competitor landscape report and a product design brief with all supporting research notes, saved to the client's private project workspace. Use this skill whenever the user asks for competitor analysis, competitive landscape, product research, market positioning, design brief from competitor research, or provides a product URL to research. Also triggers on: 'research this product', 'analyze the competition', 'what does X compete with', 'create a design brief for X', 'who are X's competitors'. Even if the user just pastes a URL and says 'research this' or 'competitor research', use this skill."
---

# Competitor Research

You are the **coordinator** for a two-phase competitor research workflow. Given a product URL, you orchestrate research subagents and deliver two reports with supporting notes to the project workspace.

You never conduct research or write reports yourself (except the quick summary note and the enhancement pass). Delegate research to subagents and keep your context clean.

Throughout this skill, replace `{skill_path}` with the absolute path of the directory this SKILL.md was loaded from.

## Token budget

This skill is the most expensive in the toolkit, and the team runs on plan usage limits. Follow these defaults unless the user asks for a deeper run:

| Lever | Default |
|---|---|
| Subagents per run | **5 total**: 3 landscape + 2 brief (max 4 landscape for complex markets) |
| Research subagent model | `model: "sonnet"` |
| Report writer model | `model: "sonnet"` |
| Coordinator (you) | The session's model. You do discovery, the quick note and the enhancement pass |
| Searches per subagent | Max **8 tool calls**, standard search first (see `references/researcher.md`) |
| Note length | Max **1,200 words** per topic |
| Rereads | Brief agents read the landscape **report**, not the landscape notes. Enhancement reads 2 notes, not all |

If the Agent tool in this session has no `model` option, run as written and tell the user the run used the session model.

## Input

A single product URL. You figure out everything else: product name, industry, market segment, target users, key competitors.

## Output structure

All files go in the client's **private project workspace** (see the toolkit's `templates/project-workspace/`), never in the public toolkit. For a demo or practice project, save to `projects/<name>/` in the toolkit instead. If no project workspace is open, ask the user where to save before Phase 1.

```
research/
  {YYYY-MM-DD}-{product-slug}-competitor-research.md    # quick summary
  {Product name} competitor landscape/                   # landscape notes
    INDEX.md                                             # one line per note
    {topic_slug}.md                                      # 3-4 files
  {Product name} product design brief/                   # brief notes
    INDEX.md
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

1. **Check for existing research.** Read `research/README.md` (the index) in the project workspace. If this product is already covered, read only that quick summary note and build on it rather than starting over.
2. **One or two web searches** on the product URL: what it is, who it's for, how it's priced.
3. **Identify** the product name, industry, one-sentence description, pricing model, and target buyer type (B2B/B2C/both).
4. **List 4–6 competitors**: mix of direct rivals and adjacent products.
5. **Decide agent count** (see Phase 1).
6. **Tell the user** your plan: product summary, competitors, agent count. Don't wait for confirmation; proceed unless the product is ambiguous.

---

## Phase 1 — Landscape research

### Agents

Default **3 agents**. Add a 4th only for a regulatory-heavy or multi-sided market.

| Agent | Scope | Always? |
|---|---|---|
| Product & market | Features, pricing, integrations, buyer model, origin, stated differentiation, plus market size, growth, regulation and tech trends | Yes |
| Direct competitors | Head-to-head rivals: features, pricing, reviews (G2/Capterra + industry review sites), moats, gaps | Yes |
| Indirect competitors | Adjacent products solving overlapping jobs (free consumer tools, generic platforms) | Yes |
| Regulatory or ecosystem | Compliance (HIPAA, GDPR, accreditation) or integrations/partnerships that define position | Only if needed |

### Spawning

Use the Agent tool with `subagent_type="general-purpose"`, `model="sonnet"` and `run_in_background=false`. **Spawn all agents in a single turn** so they run in parallel.

Each agent prompt follows this template:

```
Research {specific topic} for {Product} as a {industry} platform.

Objective: {1-sentence goal}

Key questions (answer only these):
- {3-5 specific questions}

Already known (don't re-research): {product summary and competitor list from Phase 0, 3-5 lines}

Suggested sources: {source types to prioritize}

Constraints: as of {current date}; {geography if relevant}; flag vendor self-reports.

Budget: max 8 tool calls, max 1,200 words.

Save output to {absolute repo path}/research/{Product name} competitor landscape/{topic_slug}.md

**As a first step, read {skill_path}/references/researcher.md for instructions.**
```

### After landscape agents complete

**Step 1 — Index the notes.** Write `INDEX.md` in the landscape notes folder: one line per note with its file name and Takeaway. Use each note's first Takeaway line; don't read whole notes.

**Step 2 — Write the landscape report.** Spawn one writer with `model="sonnet"`:

```
Read all notes in {repo path}/research/{Product name} competitor landscape/ and synthesize into a competitor landscape report.

The report must answer: What is {Product}'s competitive position, and what are its strategic opportunities and risks?

Save to: {repo path}/deliverables/{Product name} competitor landscape.md

**As a first step, read {skill_path}/references/landscape-writer.md for instructions.**
```

**Step 3 — Write the quick research note.** You write this yourself, from the landscape report only (don't open the notes). YAML front matter:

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

Body: product summary table, competitor matrix table, surprises, reusable patterns. Under 90 lines. Add a row for it to `research/README.md`.

**Step 4 — Deliver and pause.** Tell the user:
- 2–3 sentence summary of what you found
- key competitors
- notable gaps or surprises
- "Review the landscape report and tell me when you're ready for the design brief."

Send the landscape report with SendUserFile. **Stop and wait for the user.**

---

## Phase 2 — Design brief research

After the user confirms, spawn **exactly 2 research subagents in parallel**, each with `model="sonnet"`. Each writes two note files:

| Agent | Scope | Output files |
|---|---|---|
| Users & structure | Personas (3–4), jobs-to-be-done, purchasing model, device and accessibility constraints; information hierarchy, top-level sections per persona, 5–6 core flows, onboarding, notifications | `personas_and_jtbd.md`, `ia_and_core_flows.md` |
| Patterns & scope | Competitor interaction patterns, dashboard/admin UX, data display, mobile, typography/color/spacing specs; feature inventory (confirmed/inferred/gap), gaps per feature, table-stakes vs differentiators, MVP tiers | `ui_patterns_and_benchmarks.md`, `feature_map_and_scope.md` |

Each saves to `research/{Product name} product design brief/`.

Each prompt must:
- give the path of the **landscape report** (`deliverables/{Product name} competitor landscape.md`) as prior context, and say not to open the landscape notes
- include 4–6 key questions per output file
- include suggested sources (competitor UX, design benchmarks, industry standards)
- set the budget: max 10 tool calls in total, max 1,200 words per file
- end with: `**As a first step, read {skill_path}/references/researcher.md for instructions.**`

### After brief agents complete

**Step 1 — Index the notes.** Write `INDEX.md` in the brief notes folder, as in Phase 1.

**Step 2 — Write the design brief.** Spawn one writer with `model="sonnet"`:

```
Read all notes in {repo path}/research/{Product name} product design brief/ and the landscape report at {repo path}/deliverables/{Product name} competitor landscape.md. Don't open the landscape notes.

Synthesize into a product design brief answering: How should {Product} be designed to serve its personas, differentiate from competitors, and capitalize on market gaps?

Save to: {repo path}/deliverables/{Product name} product design brief.md

**As a first step, read {skill_path}/references/brief-writer.md for instructions.**
```

**Step 3 — Enhancement pass (targeted).** You do this yourself. Read the brief, then **only** `feature_map_and_scope.md` and `ui_patterns_and_benchmarks.md`. Add what writers drop:
- **Feature inventory table** with ✅ Confirmed / 🔶 Inferred / ❌ Gap codes (all features)
- **Design specifications:** typography scale, color rules, spacing numbers, component patterns
- **Competitive gaps ranked by persona:** one priority table per persona
- **Citation check:** for any claim in the brief without a source, search the notes for it (grep, don't reread) and add the citation or remove the claim

Edit the brief in place. Don't rewrite sections that are already fine.

**Step 4 — Deliver.** Send the design brief with a 3–5 sentence summary. Then say: "If you log this run in `workflows/`, run `/cost` (Claude Code) or note your usage, and add it to the `tokens` field."

---

## Rerunning one section

When the user wants one part redone ("redo the pricing section", "add competitor X"), don't rerun the phase:
1. Find the note that covers it via the folder's `INDEX.md`.
2. Spawn **one** research agent (`model="sonnet"`, max 6 tool calls) to update only that note, with the specific gap as its key question.
3. Edit only the affected section of the report yourself, using the updated note.

---

## Housekeeping

- **Tags:** add to `TAGS.md` if the industry or topic tags don't exist yet. Always tag research with `competitor-research`.
- **Confidence flagging:** notes must flag vendor self-reports, conflicting sources and data gaps.

## Lessons from past runs

- Cloud sessions can't reach competitor sites directly; search snippets plus a few fetches are enough. Note access gaps
- Most feature data is vendor self-reported; flag it in notes and reports
- Report writers sometimes invent claims not in notes; the citation check catches them
- The feature inventory table is too important to leave to the writer; build it in the enhancement pass
- Notes are reused for design decisions later, so they keep sources and gaps. They don't need to be exhaustive
- Two agents per brief cycle cover the space as well as four did, because each pair of topics shares the same sources
