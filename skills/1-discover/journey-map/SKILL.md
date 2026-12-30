---
name: journey-map
description: Map how one persona gets something done today, from first trigger to aftermath, including what happens outside the product. Shows steps, touchpoints, mood, pain points and evidence gaps, then picks the moments worth designing for. Outputs a journey whiteboard and a journey file. Use for "journey map", "customer journey", "experience map", "where do users struggle", or after research synthesis.
---

# Journey Map

Shows **what a persona goes through today**, over time, so the team can agree where it hurts most. It runs at the end of Discover, after `research-synthesis` and before `problem-framing`. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Not a user flow.** A journey is today's experience, including phone calls, spreadsheets and waiting. `user-flows` maps steps through the product we're designing. If the user wants that, send them there.

**Never invent a feeling, step or quote.** A gap in the map is a result.

## 0. Read existing context

Index first, then only what's needed:
- `ENGAGEMENT.md`: goal.
- `research/README.md`: open the synthesis findings about this persona.
- Filled note sheet or `notes/observations.md`: order of events, the `Type` and `Mood` columns, and any experience lines participants drew.
- `02-users/`: the persona, and an existing `<persona>-journey.md`. Extend it; don't start a second one.
- Open questions, Assumed DLs and the glossary.

**Pick the mode, and say which:**

| Evidence | Mode | What it's for |
|---|---|---|
| Interviews, observation or diaries covering this journey | **Evidence map** | Choosing what to design for |
| Only desk research, stakeholders or our own guesses | **Assumption map** | Finding what to ask; it feeds `interview-prep` |

An assumption map says so in its title and has **no mood line**. Offer to run `interview-prep` first.

## 1. Set the scope

One persona, one goal, one journey. In one AskUserQuestion round, confirm:
- **who** (a persona, or a group from the research if none exists yet)
- **what they're trying to get done**, in their words, not the product's
- **where it starts and ends.** Start at the trigger, before they open any product. End when the result is used, not when a button is pressed

Two personas means two maps. Do the one closest to the engagement goal first.

## 2. Lay out the steps

**Evidence map:** lay out each participant's journey first, in the order it happened, then merge.
- Keep a step in the shared map if **two or more** participants had it. Show a step only one had as a side note with their `P` ID.
- If participants split into clearly different paths, show both paths. Don't average them. Ask whether they're really two personas.
- **Fewer than three participants?** There's no shared path yet. Label every step with its `P` ID and call the map early evidence.

**Assumption map:** start with what the sources say, then ask the user to fill in or correct the rest. Label each step desk research, stakeholder or team guess. Five steps are fine; don't pad.

**Both modes:** group the steps (`J-01`…, usually 8–15 with evidence) into **3–6 stages** named for what the person is doing ("Working out who's stuck"), not product areas ("Dashboard").

Read `references/map-format.md` and fill the rows for each step. Every cell is Known (cited), Assumed or Open.

Work in the main session; don't spawn subagents.

## 3. Mood (evidence map only)

Mark each step **up**, **down**, **mixed** or **unknown**:
- Use what people said, did or drew. A "Note-taker's read" alone isn't enough: mark it unknown.
- When participants disagree, mark it mixed and show both. Don't average.
- **Leave a gap in the line** at unknown steps. Don't draw through it.
- For each clear high and low, say **what caused it**, with a short quote or behaviour and its ID.

No scores out of ten: the evidence isn't that precise.

## 4. Pick the moments that matter

List the pain points, then suggest **2–3 focus moments**. For each:
- what happens, and the step IDs
- how many participants, and how bad: **stops them** / **slows them down** / **annoys them**
- why it matters to the engagement goal
- whether we can influence it. If it's outside our reach, say so and keep it visible

Consider the handoffs and waits **between** steps too; they often have no owner. Name one high worth protecting, if there is one.

Write each focus moment as a need ("know who's stuck before the lesson"), **not a solution**. **The user picks.**

In an assumption map, pick the **3–5 riskiest guesses** instead: the ones that would change the most if wrong. Number them `Guess 1`, `Guess 2`…, so they don't clash with other IDs. If an interview guide exists, check that each picked guess has a question that isn't first to be dropped, and suggest changes. Don't ask about a guess directly; that leads the participant.

## 5. Deliverables and phase-end package

Read `references/deliverables.md`, build the whiteboard, and hand over the package.

**Partial reruns:** "add the new interviews", "change where it starts" and "check stage 2" update only the affected steps. Keep existing `J` IDs. New evidence can turn an assumption map into an evidence map, step by step; list what changed.

## 6. Final check

- The mode is in the title, and an assumption map has no mood line.
- The journey starts before the product and ends after it.
- Every Known cell cites a source, and every mood mark has a cause or evidence.
- Disagreements, single-person steps and gaps are visible.
- Focus moments are needs, not features, and the user picked them.
- No participant can be identified.
