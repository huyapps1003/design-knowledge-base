# Deliverables and phase-end package

Loaded by `SKILL.md` only when this step starts.

## Deliverables

Name them `<Client> — Concept Ideation — <YYYY-MM-DD>`. Use the same IDs and names in both.

### Whiteboard

Whiteboard type; fallback FigJam (via the Figma tools), or a rendered HTML page. Left to right:
1. The direction statement.
2. All ideas as stickies with `I` IDs, grouped by approach. One colour for the designer's ideas, another for the AI's.
3. A grid of need fit × newness with the surviving ideas placed on it. Put "unchecked" ideas in their own column. If every idea is unchecked, drop the newness axis: use columns for the groups and rows for need fit.
4. Concept cards, with lines back to the ideas they came from.
5. Parked ideas, greyed, with reasons.

### Doc

Docs type; fallback .docx.
1. Summary: the problem, the recommended concept and why, in one paragraph
2. Direction statement, with citations and limits
3. Concept cards
4. Side-by-side comparison and recommendation
5. What to test first: each riskiest assumption, its test and the question
6. All ideas: ID, idea, method, source, lever, need fit, newness, outcome (in a concept / kept / parked and why)
7. Open questions
8. Sources

## Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user) a package with:
- **Product brief update:** a `## Concept direction` section with the chosen concept's name, key function, persona and before → after, with status and `DL-new-n`. If several are going to test, list them all as Open.
- **Draft DL entries** (`DL-new-n`): the chosen concept, and any concept rejected for a reason worth remembering. Assumed, unless someone with authority agreed.
- **Draft OQs** (`OQ-new-n`): riskiest assumptions, feasibility and cost unknowns, uncited "surprises".
- **Requirement changes:** requirements the concept adds, changes or makes unnecessary, as proposals for the PRD. Don't edit the PRD silently.
- **For the next skills:** the chosen concept's card for `concept-storyboard`, likely new objects for `conceptual-data-model`, the before → after for `user-flows`, and the riskiest assumptions for `usability-test-plan`.

`I` and `C` IDs are local to these deliverables. In product truth, cite the DL instead.
