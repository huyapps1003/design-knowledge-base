---
name: concept-storyboard
description: Turn a chosen concept into a six-frame storyboard that shows one person, one moment and one key function, then find the gaps in the story and plan a short session to get reactions. Outputs a storyboard whiteboard and a session guide. Use for "storyboard this concept", "show the concept as a story", "make something to show users", "test the concept before designing", or after concept ideation.
---

# Concept Storyboard

Shows a concept as a short story, so people can react to **the idea** before anyone designs screens. It runs in Define, after `concept-ideation` and before the data model and flows. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**A storyboard is a question, not proof.** Everything after the concept appears is imagined. Never present it as something that happened or that users asked for.

**Not a usability test.** For whether a design works, use `usability-test-plan`.

## 0. Read existing context

Index first, then only what's needed:
- Product brief: the concept direction and its limits.
- The concept's DL, and its card in the ideation doc: key function, before → after, riskiest assumption.
- `02-users/`: the persona and `<persona>-journey.md`. Known steps make the first frames believable.
- Open questions linked to the concept, and the glossary.

No concept chosen? Recommend `concept-ideation`. If the user already has an idea, write its key function and riskiest assumption with them, and mark both Assumed.

## 1. Set the purpose

In one AskUserQuestion round, confirm:
- **which concept.** One storyboard per concept
- **who will see it:**

| Audience | What it's for | Tone |
|---|---|---|
| **Users** (default) | Learning whether the problem is real and the idea makes sense | Neutral. Never sells |
| **Stakeholders** | Agreeing on the direction | Clear about what's still Assumed |
| **The team** | Finding holes in the concept | Rough is fine |

- **the one question it must answer**, taken from the riskiest assumption
- **the moment:** when and where the story happens

**Discovery interviews still to come?** Say so. Showing a concept first steers people's answers. Build it now if the user wants, but show it only after a person's interview questions are finished.

## 2. Write the story first

Read `references/frames.md`. Write six frames, each with a **title**, **what we see** and a **caption** of up to 20 words:

1. Who, and when
2. The problem
3. What they want
4. The concept appears
5. How it works
6. What happens next

- One person, one moment, **one key function**. Cut the rest.
- Frames 1–3 don't mention the product. Mark each Known (cited) or Assumed.
- Use believable example details, labelled as made up. No real people, schools or companies.
- No invented numbers or benefits ("saves 3 hours").

**Show the six captions in chat and get the user's changes before drawing.** Text is quick to fix; drawings aren't.

## 3. Look for holes

Walk from each frame to the next and ask **"What must be true for this to happen?"** Check:
- **Data:** where does the information come from, and is it there in time?
- **Reach:** how does it get to the person at that moment?
- **When it's wrong:** what if it's late, empty or mistaken?
- **Control:** what does the person decide, and what does the product decide?
- **Limits:** does any frame break one from the brief?

List each hole with its frame. Fix it in the story, or draft an OQ. If the story only works by skipping a hole, tell the user before drawing.

## 4. Draw

Follow the drawing rules in `references/frames.md`. Keep it rough: polish makes people comment on looks and hold back criticism.

## 5. Check before showing

1. Does it address the persona's core problem?
2. Is there only one key function?
3. Would someone understand it without us explaining?
4. Is there room to disagree? Remove anything that tells people how to feel.

Fix any "no", then ask the user to approve it.

## 6. Deliverables and phase-end package

Read `references/deliverables.md`, build the storyboard and session guide, and hand over the package.

**Partial reruns:** "change frame 4" reruns that frame and the checks in section 3 on either side of it. "Make a stakeholder version" keeps the frames and changes the captions and guide.

## 7. Final check

- One concept, one key function, one question.
- Frames 1–3 are cited or marked Assumed, and nothing imagined is presented as fact.
- The user version has no praise, happy quotes or promised benefits.
- Every hole is fixed or has an OQ.
- What counts as a good or bad result was agreed before showing it.
