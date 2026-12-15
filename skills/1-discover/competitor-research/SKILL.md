---
name: competitor-research
description: "Market landscape research from a single product URL: finds the competitors, maps the market, and hands a shortlist of 3-5 competitors to competitor-ux-research for the UX teardown. Optional second pass writes a product design brief after the teardown. Use when the user gives a product URL and asks for competitor analysis, competitive landscape, market positioning, 'who are X's competitors', 'research this product', or a design brief from competitor research. If the user already has 3-5 competitor URLs and wants a UX teardown, use competitor-ux-research instead."
---

# Competitor Research (market landscape)

You are the **coordinator** for market landscape research. Given a product URL, you orchestrate research subagents, map who competes and why, and pick the competitors worth a closer UX look.

## Where this fits: the Discover chain

```
competitor-research  ──shortlist──▶  competitor-ux-research  ──findings──▶  competitor-research (brief mode, optional)
 market + who competes                UX teardown of 3-5 rivals              personas, IA, flows, design specs
```

| This skill does | This skill does NOT do (competitor-ux-research does) |
|---|---|
| Find direct and indirect competitors | Feature matrix |
| Market size, trends, regulation | Pricing tier comparison |
| Each competitor's segment, positioning and business model in one line | Heuristic scoring, screenshots, UX issues |
| Shortlist 3–5 competitors for the teardown | Vocabulary list |

If the user already names 3–5 competitors and only wants the UX view, skip this skill and run `competitor-ux-research`.

You never conduct research or write reports yourself (except the research file, the shortlist and the enhancement pass). Replace `{skill_path}` with the absolute path of the directory this SKILL.md was loaded from.

## Modes

- **Landscape** (default): Phase 0–1 below.
- **Design brief**: Phase 2, only after `competitor-ux-research` has run, or when the user asks for a brief without a teardown.
- **Rerun one section**: see the end of this file.

## Token budget

| Lever | Default |
|---|---|
| Subagents | Landscape **3** (max 4); design brief **2** |
| Subagent model | `model: "sonnet"` for researchers and report writers |
| Coordinator (you) | Session model: discovery, research file, shortlist, enhancement |
| Searches per subagent | Max **8 tool calls**, standard search first (see `references/researcher.md`) |
| Note length | Max **1,200 words** per file |
| Rereads | Read reports and `INDEX.md` files, not whole note folders |

If the Agent tool has no `model` option, run as written and tell the user the run used the session model.

## Output

All files go in the project workspace (see the toolkit's `templates/project-workspace/`): a client's private repo, or `projects/<name>/` for a demo. If no workspace is open, ask the user where to save before Phase 1.

```
research/
  YYYY-MM-DD-market-landscape.md            # RES-F findings + shortlist (you write this)
  {Product name} competitor landscape/      # agent notes + INDEX.md
  {Product name} product design brief/      # brief mode only: agent notes + INDEX.md
deliverables/
  {Product name} competitor landscape.md
  {Product name} product design brief.md    # brief mode only
```

Follow the workspace's `product-truth/CONVENTIONS.md` for file headers, IDs and confidence labels.

---

## Phase 0 — Discovery

1. **Read existing context.** `ENGAGEMENT.md`, the glossary, and the index in `research/README.md`. If this market is already covered, build on that file instead of starting over. Note the highest `RES-F` number.
2. **One or two web searches** on the product URL: what it is, who it's for, how it's priced.
3. **Identify** product name, industry, one-sentence description, pricing model, buyer type (B2B/B2C/both).
4. **List 5–8 candidate competitors**: direct rivals and adjacent products.
5. **Tell the user** the plan (product summary, candidates, agent count) and proceed unless the product is ambiguous.

## Phase 1 — Landscape

### Agents (spawn all in one turn)

| Agent | Scope | Always? |
|---|---|---|
| Product & market | The product's offer, buyer model, origin, differentiation; market size, growth, regulation, tech trends | Yes |
| Direct competitors | For each: segment, target buyer, positioning, business model, scale signals (users, funding, review score with count), why it matters. **No feature-by-feature comparison** | Yes |
| Indirect competitors | Adjacent products solving overlapping jobs (free tools, generic platforms), same fields as above | Yes |
| Regulatory or ecosystem | Compliance or partnerships that shape the market | Only if needed |

Use the Agent tool with `subagent_type="general-purpose"`, `model="sonnet"`, `run_in_background=false`. Prompt template:

```
Research {specific topic} for {Product} as a {industry} platform.

Objective: {1-sentence goal}

Key questions (answer only these):
- {3-5 specific questions}

Already known (don't re-research): {Phase 0 summary and candidate list, 3-5 lines}

Out of scope: feature matrices, pricing tier tables, UX evaluation. A later UX teardown covers those.

Suggested sources: {source types}
Constraints: as of {current date}; {geography if relevant}; flag vendor self-reports.
Budget: max 8 tool calls, max 1,200 words.

Save output to {absolute repo path}/research/{Product name} competitor landscape/{topic_slug}.md

**As a first step, read {skill_path}/references/researcher.md for instructions.**
```

### After the agents complete

1. **Index.** Write `INDEX.md` in the notes folder: one line per note, from each note's first Takeaway.
2. **Landscape report.** Spawn one writer (`model="sonnet"`):
   ```
   Read all notes in {repo path}/research/{Product name} competitor landscape/ and synthesize a competitor landscape report answering: What is {Product}'s competitive position, and what are its strategic opportunities and risks?
   Save to: {repo path}/deliverables/{Product name} competitor landscape.md
   **As a first step, read {skill_path}/references/landscape-writer.md for instructions.**
   ```
3. **Research file.** You write `research/YYYY-MM-DD-market-landscape.md` from the report (don't open the notes; grep them only to recover a missing source):
   - workspace file header (title, Status, Owner, Cites)
   - scope, method, date
   - **numbered findings `RES-Fnn`**, continuing from the highest existing number, each with its source and confidence label
   - competitor table: name, URL, segment, positioning, business model, direct/indirect
   - **UX teardown shortlist**: 3–5 competitors with URL and one line on why each was picked (closest rival, best-in-class UX, different model worth learning from)
   - **no recommendations**: those stay in the landscape report
   Add a row for it to `research/README.md`.
4. **Deliver and hand off.** Send the landscape report with SendUserFile, then tell the user:
   - 2–3 sentences on what you found
   - the shortlist
   - "Next: run `competitor-ux-research` on the shortlist. Want me to start it?"

### Phase-end package

Don't write to the client repo's product truth yourself. Hand the orchestrator (or the user, if no orchestrator is running):
- the research file above
- draft open questions as `OQ-new-n` (question, why it matters, evidence, who can answer)
- the strategic opportunities from the landscape report, as a recommendation list for the adopt-or-not step

---

## Phase 2 — Design brief (optional)

Run when the user asks, ideally **after `competitor-ux-research`**. If the teardown hasn't run, say the brief will be weaker on features and patterns and ask whether to run the teardown first.

**Inputs to pass (paths only):** the landscape report; the teardown's research file (feature matrix, vocabulary, heuristic findings); the glossary.

Spawn **2 agents** (`model="sonnet"`, max 10 tool calls, max 1,200 words per file):

| Agent | Scope | Output files |
|---|---|---|
| Users & structure | Personas (3–4), jobs-to-be-done, purchasing model, device and accessibility constraints; information hierarchy, sections per persona, 5–6 core flows, onboarding | `personas_and_jtbd.md`, `ia_and_core_flows.md` |
| Patterns & scope | Starts from the teardown's feature matrix and heuristic findings; **don't re-research features already in the matrix**. Adds design specs (typography, color, spacing, components) and MVP scope tiers | `ui_patterns_and_benchmarks.md`, `feature_map_and_scope.md` |

Each prompt: give the input paths, 4–6 key questions per file, suggested sources, the budget, use the glossary's terms, and end with `**As a first step, read {skill_path}/references/researcher.md for instructions.**`

Then:
1. **Index** the brief notes folder.
2. **Brief.** Spawn one writer (`model="sonnet"`): read the brief notes, the landscape report and the teardown research file; answer "How should {Product} be designed to serve its personas, differentiate from competitors, and capitalize on market gaps?"; save to `deliverables/{Product name} product design brief.md`; first read `{skill_path}/references/brief-writer.md`.
3. **Enhancement pass (you).** Read the brief and only `feature_map_and_scope.md` and `ui_patterns_and_benchmarks.md`. Add the feature inventory (✅ Confirmed / 🔶 Inferred / ❌ Gap, reconciled with the teardown matrix), design specs, gaps ranked per persona. For uncited claims, grep the notes and add the source or remove the claim.
4. **Deliver.** Send the brief with a 3–5 sentence summary. Personas and flows are proposals: the orchestrator asks the lead designer which to adopt as DL entries. Suggest logging the run with its `/cost` figure in `workflows/`.

---

## Rerunning one section

For "redo the pricing section" or "add competitor X": find the note via the folder's `INDEX.md`, spawn **one** agent (`model="sonnet"`, max 6 tool calls) to update that note, then edit only the affected section of the report and research file.

## Housekeeping and lessons

- Tag research with `competitor-research`; add missing tags to `TAGS.md`.
- Most competitor data is vendor self-reported; flag it.
- Report writers sometimes invent claims; the citation check catches them.
- Keeping features and pricing out of the landscape avoids paying for them twice: the teardown checks them on live pages, which is more reliable than search.
