# Deliverables and phase-end package

Loaded by `SKILL.md` section 5.

## Interview guide

Docs type; fallback .docx. Name: `<Client> — Interview Guide — <YYYY-MM-DD>`. One guide per participant group if the questions differ. It must be easy to glance at mid-conversation: one touchpoint per section, main question in bold, follow-ups as bullets, minutes in the heading.

1. **Page one:** learning goals, session length, who does what (one person asks, one takes notes)
2. **Participants:** expected profile (Assumed), mix, screener
3. **Intro (5 min), read aloud:**
   - who we are, and what this is about in general terms
   - "We're learning from your experience. There are no right answers, and critical comments help."
   - what we record, who sees it and how long we keep it
   - "You can skip a question or stop at any time."
   - ask for consent, **then** start recording
   - one easy warm-up about their role or day
4. **Main questions** with `Q` ID, goal, follow-ups and minutes; "drop first" marked
5. **Close (5 min):** "What should I have asked that I didn't?", their questions, next steps, incentive, thanks
6. **If time allows:** spare touchpoints
7. **Interviewer tips** from `questions.md`
8. **After each session (10 min):** fill gaps in the notes, write the three biggest surprises, note any question to change

Leave retention, incentive and recording details as `_TBD_` if the user hasn't given them. Don't invent a policy.

## Note sheet

Sheets type; fallback .xlsx. Name: `<Client> — Interview Notes — <YYYY-MM-DD>`.

**Tab 1, Observations.** One row per observation. The first five columns match `research-synthesis`, so keep their names and order:

| ID | Participant | Source | Observation (quote or behaviour) | Tag | Type | Question | Mood |
|---|---|---|---|---|---|---|---|
| P1-01 | P1 | Interview | | | Said / Did / Note-taker's read | Q-01 | up / down / – |

- **Said:** their exact words. **Did:** what we saw them do. **Note-taker's read:** what we think they felt or meant. Keep it separate; it's not evidence on its own.
- **Tag:** the `OQ`, `DL` or goal it relates to.

**Tab 2, Sessions:** Participant ID, group, relevant context (no names), date, length, consent given, three surprises.

Leave both tabs empty apart from headers and dropdowns. Label any example row "EXAMPLE, delete".

Names, contact details, consent forms and recordings stay in the client's approved storage, **never in the repo**, along with the list that matches names to P IDs.

## Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user) a package with:
- **Links** to the guide and note sheet for `ENGAGEMENT.md`. The guide is a deliverable; nothing goes in `research/` until there are findings.
- **Coverage map:** each `OQ` / Assumed `DL` → goal → `Q` IDs, plus those that need another method.
- **Draft OQs** (`OQ-new-n`): new questions, and missing consent, recording or safeguarding rules.
- **Next step:** after the sessions, run `research-synthesis` on the note sheet. For stakeholder interviews, `problem-framing` can also read it.

Expected profiles stay in the guide. They don't go in `02-users/` until research supports them.

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Customer Profile, Interview Tips, Question Builder, Journey Map and Persona Report.
