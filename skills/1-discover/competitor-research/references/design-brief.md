# Design brief mode

Loaded by `SKILL.md` only when the user asks for the design brief. Follow the token budget in `SKILL.md`.

## Phase 2 — Design brief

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
