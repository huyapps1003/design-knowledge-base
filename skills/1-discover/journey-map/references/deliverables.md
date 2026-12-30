# Deliverables and phase-end package

Loaded by `SKILL.md` section 5.

## Journey whiteboard

Whiteboard type; fallback FigJam (via the Figma tools), or a rendered HTML page. Name: `<Client> — Journey Map: <persona> — <YYYY-MM-DD>`, or `Assumption Map` in assumption mode.

1. **Title and one-line takeaway:** who, what they're trying to do, and where it hurts most. In assumption mode, say "Not yet checked with users".
2. **Stages** across the top, left to right in time order.
3. **Rows** from `map-format.md`, one column per step.
4. **Mood line** (evidence map only): up, middle and down, with a gap at unknown steps, and a quote or cause beside each high and low.
5. **Status:** mark Assumed and Open cells in words as well as colour.
6. **Focus moments** highlighted in the one strong colour. In assumption mode, highlight the riskiest guesses.
7. **Below the map:** single-person steps, alternative paths and open questions.

With more than about 10 steps, run the stages over two rows so the text stays readable.

A separate doc isn't needed. Write one (Docs type; fallback .docx) only if the user asks, or if there's no workspace to hold the journey file.

## Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user) a package with:

- **Journey file** `product-truth/02-users/<persona>-journey.md`, with the standard header, then:
  1. Mode, scope (goal, start, end), and sources with participant count
  2. Step table: `J` ID, stage, step, touchpoint, mood, pain or workaround, status, cites
  3. Focus moments the user picked, as needs, with step IDs
  4. Gaps and disagreements
- **Row for the `02-users/README.md` index.**
- **Draft DL entries** (`DL-new-n`): the focus moments chosen, Assumed unless someone with authority agreed. In assumption mode, one DL to work from the assumed journey until research checks it.
- **Draft OQs** (`OQ-new-n`): each Open step, empty before / during / after, and risky guess.
- **For the next skills:**
  - evidence map: focus moments for `problem-framing`, and later `concept-ideation`
  - assumption map: riskiest guesses and touchpoints for `interview-prep`, plus any changes to an existing guide

`J` IDs are local to one journey file. Elsewhere, cite the file with the ID (`<persona>-journey J-04`).

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Journey Map and X Diary.
