---
name: usability-test-plan
description: Plan a usability test that validates the project's Assumed decisions and open questions: research questions, method, participants and screener, task scenarios from the user flows, metrics, moderator script and an observation sheet. Use for "plan a usability test", "test the prototype", "validate the design".
---

# Usability Test Plan

Plans a test that turns **Assumed** decisions into Confirmed (or overturned) ones. It is the first Validate step in **product-dev-workflow**, and also works on its own. Results are analysed afterwards with `research-synthesis`. Follow the workspace's `product-truth/CONVENTIONS.md`.

The test exists to answer specific questions. Every task traces back to a `DL` or `OQ`.

## 0. Read existing truth

Index first, then only what's needed:
- Decision log: every **Assumed** DL that affects the design.
- Open questions that a test could answer.
- Flows (`04-flows/`) and screen map (`05-structure/`).
- Personas (`02-users/`).
- The prototype: Figma link (use the Figma tools if connected) or a description of what exists.

## 1. Research questions

List what the test must answer, each linked to a `DL` or `OQ`. Prioritize to **3–6 questions**. Confirm them with the user before planning further (one AskUserQuestion round): a test that tries to answer everything answers nothing well.

## 2. Method

Recommend, with one line of reasoning each:
- **Moderated or unmoderated**, remote or in person
- **Prototype fidelity** needed for these questions
- **Number of participants:** 5 per persona segment for finding issues; more for comparing options or measuring
- **Session length:** 30–60 minutes

If a question needs a different method (tree test for navigation labels, A/B or survey for preference), say so and keep it out of this plan. If the question is whether the idea itself makes sense, use `concept-storyboard`.

## 3. Participants

- Criteria per persona: role, experience, context, devices.
- **Screener:** 5–8 questions with disqualifying answers marked.
- Recruitment notes: source, incentive, consent. Personal data stays out of the repo.

## 4. Tasks

For each research question, 1–2 tasks:
- **Scenario** in the participant's words, with a realistic reason ("Your class has a test on Friday…"). Never use UI labels that give away the answer.
- **Starting point** (screen `SCR` and state)
- **Success criteria:** what counts as complete, partial, or failed
- **Flow** (`FL`) and the `DL`/`OQ` it tests
- **What to watch:** specific hesitation points

Order tasks so earlier ones don't teach later ones. 5–8 tasks per session.

## 5. Metrics

Per task: completion (complete / partial / fail), time on task (if unmoderated or measuring), errors, Single Ease Question (1–7). Per session: SUS if comparing to a benchmark, plus open feedback. Define in advance what result **confirms**, **overturns** or leaves **inconclusive** each DL.

## 6. Script

Intro and consent, warm-up questions tied to the persona's context, tasks with neutral prompts ("What would you do next?"), probes to use and avoid, wrap-up questions, thanks.

## 7. Deliverables

- **Test plan doc** (Docs type; fallback .docx), named `<Client> — Usability Test Plan — <YYYY-MM-DD>`: goals and research questions, method, participants and screener, tasks, metrics and decision rules, script, schedule and roles.
- **Observation sheet** (Sheets type; fallback .xlsx): one row per participant × task with completion, time, SEQ, errors, quotes, and observer notes, in a format `research-synthesis` can read directly.

## 8. Phase-end package

- **Test mapping:** each `DL`/`OQ` → tasks → decision rule. Goes in `deliverables/` with the plan.
- **New OQs** found while planning.
- **Next step note:** after the sessions, run `research-synthesis` on the observation sheet. Its findings confirm or overturn the mapped DLs.

## 9. Final check

- Every task traces to a `DL` or `OQ`.
- No scenario leaks UI labels.
- Decision rules are written before testing.
- The screener has clear disqualifiers.
- No participant personal data in any file in the repo.
