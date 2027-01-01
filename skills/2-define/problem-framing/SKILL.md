---
name: problem-framing
description: Frame the product problem and write a lean PRD from research, the client brief and stakeholder notes - problem statement, personas and jobs-to-be-done, goals and success measures, scope, assumptions and prioritized requirements, all cited. Use for "write the PRD", "frame the problem", "product brief", or after Discover.
---

# Problem Framing / PRD

Turns Discover outputs into an agreed definition of **what problem we solve, for whom, and what's in scope**. It is the first Define step in **product-dev-workflow**, and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Never invent goals, metrics or constraints.** If the client hasn't stated them, they become open questions.

## 0. Read existing truth

Index first, then only what's needed:
- `product-truth/01-context/product-brief.md` and glossary: extend, don't rewrite.
- `research/README.md`: findings from `competitor-research`, `competitor-ux-research`, `research-synthesis`. Open the research files, not the notes folders behind them.
- `product-truth/02-users/`: existing personas and journeys. Focus moments in an evidence map show where the problem is; an assumption map is only a guess.
- Decision log and open questions.
- If a `competitor-research` design brief exists in `deliverables/`, treat its personas and flows as **proposals**, not truth.

## 1. Inputs

Client brief, stakeholder interview or kickoff notes, research findings. In a stakeholder note sheet, rows tagged `belief-about-users` are hypotheses, not evidence about users. If there's no client brief and no stakeholder input, say the PRD will be mostly Assumed and ask how far to go:
- **Frame only** (recommend this with no user or client input): sections 2, 3 and 5–7 without requirements. Name the doc `<Client> — Problem Frame — <YYYY-MM-DD>`.
- **Full PRD,** with requirements marked Assumed.
- **Gather input first.**

## 2. Frame the problem

Draft, each with a status (Known / Assumed / Open) and citations:
1. **Problem statement:** one or two sentences: who struggles with what, and why it matters now. Check it as described below.
2. **Who:** 2–4 personas. Reuse `02-users/` files where they exist. Each: role, context, top 2–3 jobs-to-be-done ("When…, I want to…, so I can…"), current workaround, evidence.
3. **Goals:** business goals and user goals, separately.
4. **Success measures:** how we'll know it worked. Client-stated only; otherwise `OQ`.
5. **Scope:** in, out, and later.
6. **Constraints:** technical, legal, timeline, budget. Client-stated only.
7. **Assumptions and risks:** what must be true for this to work, and what happens if it isn't.

**Check the problem statement** before building on it:
- **Theirs, not ours.** Would these people say it themselves? "Too few teachers use the dashboard" is our problem; "I can't tell what to go back over" is theirs. Rewrite ours by asking why it matters to them. Business problems belong under goals.
- **No solution hidden inside.** "Teachers need an alert" is an idea; move it to `concept-ideation`.
- **The right size.** Write one version wider ("why does this matter?") and one narrower ("what's stopping them?"). Beside each, show **how strong its evidence is** and **what it affects**: concepts, Assumed DLs, interview guides or pitches that would no longer fit. Recommend the one this project can really change, and have the user choose.
- **Trace the main claim.** Follow it to its source before showing the options. Summaries often turn our own inference, a vendor's claim, or a finding about someone else into a fact about these people.

**Compare what people expect.** If stakeholders want different results, list each one by role, side by side. Don't blend them into one vague goal; settle it in section 3.

## 3. Resolve conflicts with the user

Stop and ask (AskUserQuestion, up to 4 per round, with evidence and options) when:
- research contradicts the client brief
- personas or scope are unclear or disputed
- a statement would contradict a Confirmed DL

Settled → draft DL (Confirmed if the person has authority, else Assumed). Unknown → draft OQ.

## 4. Requirements

Write requirements as **capabilities** ("A teacher can assign a reading to a class"), not UI. For each:
- ID `R-nn` (local to the PRD), persona, the job it serves
- priority: **Must / Should / Could / Won't (now)**
- evidence: `RES-F`, client brief section, or `DL`
- objects it touches, using glossary terms (feeds `conceptual-data-model`)

Keep Musts to what the first release can't work without. Flag any Must without evidence.

## 5. Deliverable

**PRD doc** (Docs type; fallback .docx), named `<Client> — PRD — <YYYY-MM-DD>`:
1. Summary (one paragraph)
2. Problem statement
3. Personas and jobs
4. Goals and success measures
5. Scope (in / out / later)
6. Requirements table
7. Constraints, assumptions, risks
8. Open questions
9. Sources

Every line shows its status. Open items are visible, not hidden in an appendix.

## 6. Phase-end package

- **`product-truth/01-context/product-brief.md`:** updated with problem, goals, scope, constraints, each with status and citations.
- **`product-truth/02-users/<persona>.md`:** one file per persona, standard header.
- **Glossary entries** for new terms.
- **Draft DL entries** (`DL-new-n`) for scope and persona decisions; **draft OQs** (`OQ-new-n`), especially for success measures and constraints.
- **Requirements list** for the PRD deliverable and for `user-flows`.

**Partial reruns:** when `concept-review` finds the problem challenged, rerun sections 2–3 with the new findings. Keep what still holds, and draft a DL that supersedes the old problem statement. Check whether requirements built on it still make sense.

## 7. Final check

- The problem is one these people would recognise, with no solution in it, and the user chose its size.
- The main claim is traced to its source, and work that no longer fits is listed for the user.
- Every goal, metric and constraint is client-stated, or marked Open.
- Every requirement cites evidence and names its persona.
- Personas match the `02-users/` files exactly.
- Glossary terms are used consistently.
- Nothing contradicts a Confirmed DL without being raised.

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Project Brief and Finding Polaris.
