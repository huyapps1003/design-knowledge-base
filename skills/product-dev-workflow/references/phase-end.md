# Ending a phase and the engagement

Loaded by `SKILL.md` only when this step starts. Section numbers match the skill.

## 6. Ending a phase: save to the repo

When every skill in a phase is done or skipped, and the user agrees the phase is finished:

1. **Gather all phase-end packages from this phase.** Check them against the repo:
   - continue ID numbering from the highest existing RES-F, DL, OQ and OBJ numbers
   - don't duplicate an entry that already exists
   - flag anything that contradicts a Confirmed DL entry instead of overwriting it
2. **Ask the user which recommendations to adopt.** Each adopted one becomes a DL entry (Assumed, or Confirmed if the client agreed) that cites its evidence. Ones that aren't adopted stay in the deliverables only.
3. **Write the changes on a new branch** `phase-<n>-<yyyy-mm-dd>`:
   - research files
   - DL and OQ entries
   - OBJ cards
   - persona and journey files
   - glossary terms
   - indexes and README tables the new files belong in
   - `ENGAGEMENT.md` phase status
4. **Open a pull request.** Its description lists the new IDs, the changed files, and any conflicts with existing Confirmed decisions. **Never push to the default branch.**
5. Give the user the pull request link and the next phase's first step.

**Phase gates:** before recommending the next phase, check these. Report gaps, but let the user override.
- **Discover → Define:** research findings exist, and the engagement goal is confirmed.
- **Define → Design:** the product brief and personas exist, a concept direction is chosen (or `concept-ideation` was skipped with a reason), core objects are in the registry, every Must requirement is covered by a flow in `04-flows/`, and no Open question blocks Design.
- **Design → Validate:** the screen map in `05-structure/` covers every key flow, and the Assumed DLs to test are listed.
- **Validate → close:** test findings are synthesized, tested DLs are Confirmed or Superseded, and the handoff spec covers every screen in the release.

## 7. Ending the engagement: case study

When the last phase is done, draft `case-study/YYYY-MM-DD-<project>.md` in the client repo, on a branch with a pull request. Sections:
- brief
- the real problem
- approach
- what we shipped
- outcome
- brief vs outcome
- lessons
- **Conceptual data model:** a summary of the core objects and key relationships, linking to the object registry

Take facts from product truth and cite their IDs. Leave the outcome as `_TBD_` if it isn't known yet. Never invent metrics.
