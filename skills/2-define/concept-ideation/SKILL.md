---
name: concept-ideation
description: Turn a framed problem into many ideas, then 1–3 distinct concepts worth testing. Sets a cited direction, generates ideas with contrasting methods, screens them with the designer and writes concept cards. Outputs an ideation whiteboard and a concepts doc. Use for "brainstorm ideas", "ideate", "how might we solve X", "give me concepts", "I'm stuck", or after problem framing.
---

# Concept Ideation

Goes wide on **how** to solve an agreed problem, then narrows to a few concepts. It runs in Define, after `problem-framing` and before the data model and flows, because the chosen concept decides which objects and flows are needed. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Ideas are not evidence.** Ideas and scores are proposals. Never present an idea as something users asked for unless a finding says so.

## 0. Read existing truth

Index first, then only what's needed:
- Product brief: problem, scope, constraints. PRD requirements (Must and Should) if they exist.
- Personas, jobs and journey focus moments in `02-users/`.
- `research/README.md`: open the findings behind the problem, the "How might we" insights and the teardown's feature matrix (what's already common in the market).
- Decision log and open questions. Confirmed DLs are limits; Assumed DLs can be challenged.

No UX teardown (`competitor-ux-research`)? Say now that newness can't be judged, and offer to run it first or go on without.

No agreed problem? Recommend `problem-framing` first. If the user wants to continue, write a one-line problem with them and mark it Assumed.

## 1. Set the direction

Write one **direction statement** per problem, at most 3:

> **We met** <persona, in context>. **We were surprised that** <finding, cited>. **We wonder if this means** <insight>. **It would be game-changing to** <outcome for the persona>.

- "Surprised" must cite a `RES-F` or a client source. With neither, mark it Assumed and draft an OQ.
- "Game-changing" names an outcome, **not a feature**. "Report a fault without knowing the product details", not "add a photo upload".
- The four parts must follow logically from each other.

In one AskUserQuestion round, confirm:
- which direction to work on (recommend one)
- the limits: must keep, can't change, how bold to go
- whether they have ideas already. **Collect the user's ideas before showing yours**, so yours don't narrow their thinking.

## 2. Diverge

Read `references/methods.md`. Start with **direct ideas** and **reverse brainstorming**, then add **trigger combinations** or **mash-up** where the pool looks thin. If the user is stuck, start with triggers.

- Aim for **20–30 ideas**, the user's included. Each is one full sentence saying who does what and what changes for them.
- Number them `I-01`… and record the method and source (designer or AI).
- **Don't judge yet.** Keep odd ideas; they seed mash-ups.
- **Check the spread.** Tag each idea with its main lever: remove a step, automate, change who does it, change when or where, change what's shown, connect people, change the rules or service. If over a third share a lever, or most would fit any product, run another method on the missing levers.

Work in the main session; don't spawn subagents.

## 3. Screen

1. Merge duplicates and group ideas by the approach they share. Name each group by its approach ("The system already knows"), not a topic ("Forms").
2. Rate each surviving idea, with a short reason:
   - **Need fit:** strong (delivers the game-changing outcome on its own) / partial (helps, but needs other ideas) / weak. If over half are strong, you're being generous; rate again
   - **Newness:** exists in this market / new here / new to the market. Cite the feature matrix. If it doesn't cover the idea, or doesn't exist, write "unchecked"; never guess.
3. Drop ideas that break a Confirmed DL or a stated constraint. List them as **parked**, with the reason.
4. Show the groups and your suggested 3–5 strongest ideas. **The user picks.** Include at least one bold idea and one safe one.
5. **Check the picks before shaping.** If they're all from one family, all safe or all bold, say so now and suggest one contrasting idea. Then do what the user decides.

## 4. Shape concepts

Turn the picks into **1–3 concepts**, combining ideas where they strengthen each other. Each needs a different core bet: if two would be tested with the same question, merge them. Write a card (`C-01`…) for each:

| Field | Rule |
|---|---|
| Name | Short and plain |
| One key function | One only. Ask: "Could this alone change the problem?" |
| For | A persona from `02-users/` |
| Before → after | What the persona does today, and with this concept |
| Why it could work | Citations |
| Built from | `I-nn` IDs |
| Riskiest assumption | The belief that sinks the concept if it's wrong |
| Cheapest test | Mock-up, storyboard, role-play or poster, and the question it answers |
| Cost of choosing it | What gets harder, or what we give up |

Don't invent metrics, feasibility or cost figures. Unknowns become OQs.

## 5. Choose

Compare the concepts side by side, recommend one with reasons, and ask the user: go with one, test two or three, or go back to section 2 with a new method. The choice becomes a draft DL, **Assumed** until tested or agreed by someone with authority.

## 6. Deliverables and phase-end package

Read `references/deliverables.md`, build the whiteboard and doc, and hand over the package.

**Partial reruns:** "more ideas" reruns section 2 with an unused method and continues the `I` numbering. "Rework C-02" reruns section 4 for that card only.

## 7. Final check

- The direction statement is cited, or marked Assumed, and names no feature.
- Ideas span at least 4 levers, and the user's own ideas are in the pool.
- Every concept has one key function, a riskiest assumption and a test.
- Every concept traces to `I` IDs; every dropped idea has a reason.
- The user made the picks, not the AI.
- Whiteboard and doc use the same IDs and names.
