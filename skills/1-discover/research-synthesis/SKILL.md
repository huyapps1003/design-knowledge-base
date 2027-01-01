---
name: research-synthesis
description: Synthesize user research (interview notes or transcripts, surveys, support tickets, usability test notes) into evidence-backed RES-F findings, themes and insights. Outputs an affinity whiteboard and a synthesis doc. Use for "synthesize these interviews", "what did users say", "make sense of this research", or after a usability test.
---

# Research Synthesis

Turns raw user research into **findings** (what we observed, with evidence) and **insights** (what it means for design). It is part of **product-dev-workflow** (Discover phase, and again after usability tests), and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Research is evidence, not truth.** Findings carry evidence and confidence. Recommendations stay in the deliverables.

## 0. Read existing context

- `ENGAGEMENT.md`: goal, personas in play, open questions this research should answer.
- `research/README.md` index: earlier findings to build on. Note the highest `RES-F` number.
- Open questions (`OQ`) and **Assumed** decisions (`DL`): list the ones this research could answer or challenge.
- Glossary: use the client's terms when naming themes.

## 1. Inputs

Any mix of: interview notes or transcripts, survey exports, support tickets, analytics notes, usability test notes. Ask for the **research questions** if none exist; otherwise use the OQs from step 0.

**Privacy:** refer to participants as `P1`, `P2`… with role and segment only. Never copy names, emails or company names of participants into any file.

## 2. Extract observations

Work **one source at a time** and append to `notes/observations.md`, so you never hold every transcript in context:

| ID | Participant | Source | Observation (quote or behaviour) | Tag |
|---|---|---|---|---|

- Quotes stay verbatim and short (one or two sentences).
- Tag with the research question or topic it relates to.
- Separate what people **did** from what they **said**. Behaviour is stronger evidence. What they seemed to **think or feel** is your reading: mark it as interpretation unless they said it.
- Flag **surprises:** anything that goes against the brief, an Assumed DL or what the team expected.

**Note sheet from `interview-prep` or `concept-storyboard`?** Its Observations tab already has these columns: use the rows as they are, IDs included. Rows typed "Note-taker's read" are interpretation, so use them for context but never as the only evidence for a finding. Rows tagged `belief-about-users` are a stakeholder's hypothesis, not user evidence.

**Sheet from `media-scan`?** Same columns. People are `M1`, `M2`…: count them separately from interview participants, and keep findings that rest on them alone at low confidence, or medium if several unconnected people in different kinds of source agree. Paraphrase their quotes in the doc, whiteboard and research file.

**Token rule:** with more than 6 long transcripts, spawn one subagent per batch of 3 (`model: "sonnet"`), each writing its own observations file in the format above. Then merge.

## 3. Cluster into themes

Group observations into themes (affinity mapping). For each theme:
- a name in the client's language
- the observations in it (by ID) and how many participants they come from
- contradicting observations, kept visible rather than dropped

Merge themes that overlap. Aim for 5–12.

## 4. Write findings and insights

**Findings** (`RES-Fnn`, continuing numbering): one sentence stating what was observed, then:
- evidence: observation IDs and participant count (e.g. "6 of 8 participants")
- confidence: **high** (behaviour, most participants), **medium** (said by several, or behaviour by a few), **low** (one or two mentions)
- source type label from the conventions

**Insights:** for the strongest findings, what it means for design, as a "How might we…" question. Insights go in the deliverables, not the research file.

Map back: for each OQ or Assumed DL from step 0, say whether the research **answers**, **supports**, **challenges** or **doesn't cover** it.

**Surprises:** list the 2–3 findings that most change what the team believed, with what was expected and what was found. `concept-ideation` starts from these. No surprises? Say so; it may mean the questions only looked for confirmation.

**Did people react to a concept or design?** Keep two sets of findings apart: about the **problem** (do they have it?) and about the **idea or design** (does it help?). Someone can have the problem and still reject the idea.
- If a pass mark was agreed, count it participant by participant and give the result exactly ("3 of 5"). Don't change the rule or round it up.
- Leave out pilot sessions from the count.
- "I like it" is not a pass. Record it as said, and give more weight to what they'd do or did.
- Don't decide what happens to the concept: that's `concept-review`.

## 5. Deliverables

- **Affinity whiteboard** (Whiteboard type; fallback FigJam via `generate_diagram`, or a Mermaid page): one cluster per theme, sticky per observation (participant ID + short quote), findings as headers.
- **Synthesis doc** (Docs type; fallback .docx): summary (5 bullets), surprises, method and participants (anonymized), findings with evidence and confidence, insights and HMWs, OQ/DL map, limitations.

Name them `<Client> — Research Synthesis — <YYYY-MM-DD>`.

## 6. Phase-end package

Hand to the orchestrator (or the user):
- **Research file** `research/YYYY-MM-DD-<topic>-synthesis.md`: header, scope, method, participant table (anonymized), `RES-F` findings with evidence and confidence, the OQ/DL map. **No recommendations.**
- **Answered OQs:** proposed `Answered → DL-new-n` entries, citing findings.
- **Challenged DLs:** each Assumed DL the research contradicts, with evidence, for the lead designer to review.
- **New OQs** as `OQ-new-n`.
- **Insights list** for the adopt-or-not step.
- **Next skill:** `concept-review` when people reacted to a concept; otherwise `journey-map` or `problem-framing`.

## 7. Final check

- Every finding cites observations and a participant count.
- No participant can be identified.
- Contradicting evidence is shown, not dropped.
- Findings contain no solutions.
- Findings about the problem and about the idea are separate, and any agreed pass mark is counted as written.
- Every OQ and Assumed DL from step 0 is mapped.

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Persona Report, Test Note and Test Tracking.
