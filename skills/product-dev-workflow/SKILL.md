---
name: product-dev-workflow
description: Orchestrate a client product design engagement: track phase in the client's private repo, check handoffs, route to the right design skill, and save each phase to the repo as a PR.
---

# Product Development Workflow (Orchestrator)

This skill runs a client design engagement from start to finish. It does not do the research or design work itself. It:
- knows which phase the engagement is in
- checks that each skill has the inputs it needs
- runs the right skill
- at the end of each phase, saves the results to the client's **private repo** as a pull request

Read `references/client-repo.md` before the first run. It covers the repo structure, the Known/Assumed/Open statuses, the ID system (RES-F, DL, OQ, OBJ) and the rule that research is evidence, not truth.

Use this skill when the user starts a new engagement, resumes one, asks "what's next?", or wants to run any skill in the workflow.

## 1. Phases and skills

| Phase | Skill | Status | Reads | Writes to the client repo (at phase end) |
|---|---|---|---|---|
| 1 Discover | `competitor-ux-research` | built | competitor URLs, client URL, glossary | `research/YYYY-MM-DD-competitor-research.md` (RES-F findings) |
| 1 Discover | research synthesis | planned | interview notes | `research/` findings |
| 2 Define | problem framing / PRD | planned | research, brief | `01-context/product-brief.md` |
| 2 Define | `conceptual-data-model` | built | brief, screens, notes, client URL, research, glossary, object registry | `03-domain/objects/`, `01-context/glossary.md`, DL and OQ entries |
| 2 Define | user flows | planned | objects, key tasks | flows |
| 3 Design | IA and navigation | planned | objects, flows | screen map |
| 3 Design | `design-system-audit` | built | Figma file, codebase | audit report (deliverable only) |
| 4 Validate & deliver | usability test plan | planned | flows, prototypes | test plan |
| 4 Validate & deliver | design handoff spec | planned | designs, objects | handoff spec |

When a skill is **planned** (not built yet), say so plainly. Offer two options: do that step by hand together in the chat, or create the skill first. Never pretend a planned skill exists.

## 2. Where the engagement lives

**Repo mode (default).** Each client has its own private GitHub repo, structured as in `references/client-repo.md`. `ENGAGEMENT.md` at the repo root tracks the engagement. Sections:
1. **Overview:** client, product, client URL, engagement goal, start date
2. **Phase status:** each skill marked not started, in progress, done, or skipped (with reason)
3. **Deliverables:** a link to every doc, deck, whiteboard and sheet, with the date. Artifact links are fine here even though they're private to the lead designer.
4. **Run log:** one line per run, giving the date, skill and pull request link

Product facts never go in `ENGAGEMENT.md`. Those go in `product-truth/` and `research/`.

**Hub mode (fallback).** If the client has no repo yet and the user doesn't want one now, keep an **Engagement Hub** doc (Docs artifact) with the same four sections plus Decisions and Open questions. Use DL and OQ IDs there too, so the hub can be moved into a repo later without renumbering.

**The public design-knowledge-base repo never receives client data.** Generic, reusable lessons can go to its `workflows/` or `patterns/` folders, and only when the user asks. The exception is a demo or practice engagement built from public sources: it can run in the toolkit's `projects/<name>/` folder, using the same structure as a client repo.

## 3. Starting a new engagement

1. Ask in one round:
   - client name and product
   - the engagement goal in one sentence
   - client URL (optional)
   - which inputs exist (brief, screens, interview notes, competitor list)
   - whether the client has a private repo yet
2. Set up the repo:
   - **Repo exists:** attach it, read `ENGAGEMENT.md` and `product-truth/CONVENTIONS.md` if they exist, and follow that repo's conventions.
   - **No repo:** offer to have the user create one: a new private repo per client, copied from the toolkit's `templates/project-workspace/`. Until it exists, use hub mode.
3. Recommend where to start, based on what exists:
   - Competitors named but little else → `competitor-ux-research`.
   - A PRD or screens exist → `conceptual-data-model` can run first, with competitor research alongside.
4. Ask whether to run it.

## 4. Resuming an engagement

1. Attach the client repo, or find the hub from a link or the user's artifacts.
2. Read `ENGAGEMENT.md`. Also read the open questions marked **Open**, and the DL entries since the last run.
3. Report in 3–5 lines:
   - the current phase
   - what's done
   - open questions that block the next step (with their OQ IDs)
   - the recommended next step
4. Wait for the user to pick, then run it.

## 5. Running a skill

1. **Check inputs.** Compare what the skill reads (table above) with what exists. If an upstream output is missing, say what's missing and what that costs. Warn the user, but never block them.
2. **Pass context.** Load the skill with the Skill tool, and give it:
   - the Overview
   - the paths of the glossary, object registry, decision log and open questions
   - links to upstream deliverables

   That way the skill reads existing truth instead of re-asking the user.
3. **Run it.** Follow that skill's instructions fully. The skill returns a **phase-end package**: the files and entries it wants written to the repo.
4. **Record the run.** Add the deliverable links and a run-log line to `ENGAGEMENT.md` (or the hub). Keep the package in the working folder until the phase ends.
5. **Recommend the next step.** One line on what came out of the run, then the next skill to run and why.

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
   - glossary terms
   - indexes and README tables the new files belong in
   - `ENGAGEMENT.md` phase status
4. **Open a pull request.** Its description lists the new IDs, the changed files, and any conflicts with existing Confirmed decisions. **Never push to the default branch.**
5. Give the user the pull request link and the next phase's first step.

**Phase gates:** before recommending the next phase, check these. Report gaps, but let the user override.
- **Discover → Define:** research findings exist, and the engagement goal is confirmed.
- **Define → Design:** core objects are in the registry, key tasks are named, and no Open question blocks Design.
- **Design → Validate:** flows and the screen map exist for the key tasks.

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

## 8. Quick commands

- "New engagement for X" → section 3
- "Where are we on X?" or "What's next?" → section 4
- "Run competitor research for X" → section 5, still checking inputs
- "Close the phase" or "Save to repo" → section 6
- "Skip X" → mark it skipped in `ENGAGEMENT.md`, with the reason
