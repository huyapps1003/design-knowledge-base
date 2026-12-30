# Lenses, review page and package

Loaded by `SKILL.md` sections 3 and 6.

## Lenses

| Lens | Question | Strong needs | Usual source |
|---|---|---|---|
| **Newness** | Do competitors already do this, for these people? | A teardown that covers this function | Feature matrix |
| **Business value** | Does it move a goal in the brief? | A named goal and a believable link to it | Brief, stakeholder notes |
| **Effort** | Can we build and run it with what we have? | A view from someone who'd build it | Engineering notes |
| **Limits** | Does it respect the brief's limits, privacy and Confirmed DLs? | Each limit checked, one by one | Brief, decision log |

- **Don't guess.** No teardown means newness is unknown. No engineer means effort is unknown. Never invent costs, dates or market size.
- Not new isn't fatal. Ask whether it's better for these people, or simply expected.
- Say which unknowns **matter for this decision**. Leave the others for later.
- **Several reviewers:** collect ratings and reasons separately, then discuss only where they differ. Record the disagreement; don't average it away.

## Review page

One page. Docs type; fallback .docx. Name: `<Client> — Concept Review: <concept> — <YYYY-MM-DD>`.

1. **Recommendation:** continue, change, pause or stop, in one sentence with the main reason
2. **Problem and idea:** result, evidence, how many people
3. **Other lenses:** small table with ratings, reasons and sources
4. **The case against,** and what would change our mind
5. **If changing:** what stays, what changes, why
6. **Next step:** one, with who does it (by role)
7. **Decision:** what was chosen, by which role, and why if it differs. Empty until decided

Comparing? Use one table with a column per concept, and still one recommendation.

If you haven't seen the page rendered, say so.

## Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user) a package with:
- **Link** to the review for `ENGAGEMENT.md`.
- **Draft DL** for the decision, with its reason and citations. **Continue** can mean the concept DL is Confirmed only when someone with authority decides it. **Change** and **stop** mean a new DL, with the old one Superseded or Withdrawn, never deleted.
- **Draft OQs** (`OQ-new-n`) for each unknown that matters.
- **Next skill:** `conceptual-data-model` or `stakeholder-pitch` (continue), `concept-ideation` or `concept-storyboard` (change), `problem-framing` (stop), the named test (pause).

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Test Tracking, Business Lens and Pivoting.
