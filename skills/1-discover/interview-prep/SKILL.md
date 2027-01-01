---
name: interview-prep
description: Prepare user or stakeholder interviews that answer the project's open questions. Sets learning goals, a participant profile and screener, picks the moments worth asking about, and writes neutral questions with follow-ups. Outputs an interview guide and a note sheet that research-synthesis reads directly. Use for "prepare interviews", "write an interview guide", "interview questions for X", "who should I talk to", or before user research.
---

# Interview Prep

Turns what the project **doesn't know** into a guide someone can run a good conversation from. It runs in Discover, before the interviews; `research-synthesis` analyses them afterwards. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Prep is not evidence.** Expected profiles and touchpoints are guesses to check. Never write invented participants, quotes or answers.

## 0. Read existing context

Index first, then only what's needed:
- `ENGAGEMENT.md`: goal and timeline.
- Open questions, and **Assumed** decisions about users.
- `research/README.md`: what's already known, so interviews don't re-ask it.
- `02-users/`, the product brief and the glossary. An assumption map from `journey-map` gives you touchpoints and the riskiest guesses to ask about. Topics from a `media-scan` are worth asking about; don't quote posts to participants.

With no workspace, ask for the product, who it's for, and what the team needs to decide.

## 1. Set the learning goals

Write **3–5 learning goals** as "We need to understand… so we can decide…". Link each to an `OQ`, an Assumed `DL`, a gap named in the brief (draft an OQ for it) or the engagement goal. A goal that changes no decision is cut.

**Check that interviews are the right method:**

| You need to know | Use |
|---|---|
| Why and how people do something now | Interviews (this skill) |
| What people really do, in context | Observation or a diary; add a "show me" section |
| Whether a design works | `usability-test-plan` |
| How many people, or which is preferred | Survey, analytics or A/B test |

Tell the user about goals that need another method, and leave them out of the guide.

Then confirm in one AskUserQuestion round: the goals, who to interview, session length and format, and whether sessions are recorded.

**Stakeholders?** Read `references/stakeholders.md` and use it in place of sections 2–4.

## 2. Participants

For each group:
- **Expected profile:** role, context, experience with the task, what they use today. Mark it **Assumed**.
- **Must have:** did the task recently (say how recently). Past behaviour matters more than demographics.
- **Mix:** 5–6 people per group to start, including 1–2 at the edges: brand new, very heavy use, gave up, or works around the product. Add more if new themes still appear at the end.
- **Screener:** 5–7 questions with disqualifying answers marked. Don't reveal which answer qualifies.
- **Leave out:** colleagues, friends, and people who only have opinions about the task.

If participants could be under 18 or otherwise vulnerable, stop and flag it: the client's consent and safeguarding rules come first. Draft an OQ if they're unknown.

## 3. Pick the moments

1. List about 10 **touchpoints** across before, during and after the task, including ones outside the product (asking a colleague, a spreadsheet, giving up).
2. Pick **3–4** that matter most to the goals. Say why, and list the rest as "if time allows".
3. Every goal needs at least one touchpoint.

## 4. Write the questions

Read `references/questions.md`. For each touchpoint, write **one main question** (`Q-01`…) and **3–4 follow-ups**, linked to its goal.
- Ask for **a specific recent time**, not what people usually do or would do.
- Order from easy and broad to specific and sensitive. Never mention our solution.
- Fit the time: about 10 minutes per main question, plus 5 for the intro and 5 for the close. **30 minutes fits 2 main questions; 45 fits 3; 60 fits 4–5.** Cut touchpoints rather than rush.
- Mark which question to drop first if time runs short.

Test every question against the checklist in that file, and rewrite any that fail.

## 5. Deliverables and phase-end package

Read `references/deliverables.md`, build the guide and note sheet, and hand over the package.

Suggest a **pilot** with one person who fits. Fix the guide before the rest.

**Partial reruns:** "shorten to 30 minutes", "adapt for <group>" and "add questions on X" rerun only sections 3–4. Keep existing `Q` IDs.

## 6. Final check

- Every goal links to a decision, and every question to a goal.
- No question is leading, hypothetical, double or answerable with yes or no.
- The questions fit the session length.
- Profiles are marked Assumed, and nothing is invented.
- The note sheet's columns match `references/deliverables.md` exactly.
- No participant names or contact details in any file.
