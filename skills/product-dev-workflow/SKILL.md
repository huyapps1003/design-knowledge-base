---
name: product-dev-workflow
description: Orchestrate a client product design engagement - track phase in the client's private repo, check handoffs, route to the right design skill, and save each phase to the repo as a PR.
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
| 1 Discover | `competitor-research` (landscape) | built | client URL, glossary | `research/YYYY-MM-DD-market-landscape.md` (RES-F findings + teardown shortlist) |
| 1 Discover | `competitor-ux-research` | built | landscape shortlist or competitor URLs, client URL, glossary | `research/YYYY-MM-DD-competitor-research.md` (RES-F findings, feature matrix, vocabulary) |
| 1 Discover | `competitor-research` (design brief, optional) | built | landscape report, teardown findings, glossary | brief notes in `research/`; personas and flows adopted as DL entries |
| 1 Discover | `media-scan` | built | OQs, Assumed DLs, persona, problem | scan sheet link, OQ entries, topics for `interview-prep`; the sheet goes to `research-synthesis` |
| 1 Discover | `interview-prep` | built | OQs, Assumed DLs, product brief, personas, research index | interview guide and note sheet links, coverage map, OQ entries; filled notes go to `research-synthesis` |
| 1 Discover | `research-synthesis` | built | interview notes, transcripts, surveys, test observations | `research/YYYY-MM-DD-<topic>-synthesis.md` (RES-F findings), answered OQs |
| 1 Discover | `journey-map` | built | synthesis findings, observations or note sheet, personas, OQs | `02-users/<persona>-journey.md`, DL and OQ entries |
| 2 Define | `problem-framing` | built | research, client brief, stakeholder notes | `01-context/product-brief.md`, `02-users/`, DL and OQ entries |
| 2 Define | `concept-ideation` | built | product brief, personas, research findings, feature matrix, DLs | concept direction in `01-context/product-brief.md`, DL and OQ entries |
| 2 Define | `concept-storyboard` | built | concept direction, concept card, persona and journey, DLs, OQs | storyboard and session guide links, OQ entries; filled notes go to `research-synthesis` |
| 2 Define | `concept-review` | built | concept direction, agreed pass mark, findings, limits, DLs, OQs | review page link, draft DL (continue, change, pause or stop), OQ entries |
| 2 Define (or any phase) | `stakeholder-pitch` | built | the DL to agree, concept direction, findings, storyboard, stakeholder notes | pitch and prep notes links, OQ entries; after the meeting, DL status changes |
| 2 Define | `conceptual-data-model` | built | brief, screens, notes, client URL, research, glossary, object registry | `03-domain/objects/`, `01-context/glossary.md`, DL and OQ entries |
| 2 Define | `user-flows` | built | PRD requirements, personas, objects | `04-flows/FL-nn-<slug>.md`, DL and OQ entries |
| 3 Design | `ia-navigation` | built | objects, flows, personas, teardown vocabulary | `05-structure/screen-map.md` (SCR IDs), glossary, DL and OQ entries |
| 3 Design | `design-system-audit` | built | Figma file and/or codebase, objects, flows, screen map, glossary | `research/YYYY-MM-DD-design-system-audit.md` (RES-F findings), design system summary, DL and OQ entries |
| 4 Validate & deliver | `usability-test-plan` | built | Assumed DLs, OQs, flows, screen map, prototype | test plan and observation sheet; results go to `research-synthesis` |
| 4 Validate & deliver | `design-handoff-spec` | built | Figma designs, screen map, flows, objects, glossary | handoff spec; `SCR` status updates |

After a usability test, run `research-synthesis` on the observation sheet; its findings confirm or overturn Assumed DLs.

Run `design-system-audit` only when the client has an existing design system or component library, ideally before or alongside `ia-navigation`. Run before IA, it checks fit against objects and flows; `design-handoff-spec` checks screen coverage later.

Run `media-scan` when people can't be interviewed yet, or to sharpen interview questions. Its findings never confirm a DL.

Run `journey-map` after `research-synthesis` when the experience has several steps or tools. With no user research yet, it makes an assumption map that feeds `interview-prep`; redo it as an evidence map after the interviews.

Run `concept-ideation` after `problem-framing` when the solution is still open. Skip it when the client has already fixed the solution, and give that as the reason.

Run `concept-storyboard` after `concept-ideation` to get reactions to the idea before designing it. Show it to users only after the discovery interviews, or it steers their answers.

Run `concept-review` once `research-synthesis` has findings about a concept, before the data model and flows. Without evidence from users it can only choose what to test next.

Run `stakeholder-pitch` whenever an Assumed DL needs agreement from someone with authority. The pitch itself never confirms a DL; the decision made in the meeting can.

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
   - Only a client or product URL → `competitor-research` (landscape), then `competitor-ux-research` on its shortlist. This is the default Discover chain.
   - 3–5 competitors already named → skip the landscape and start with `competitor-ux-research`.
   - The design brief pass is optional: offer it after the teardown if no PRD or brief exists.
   - Users or stakeholders can be interviewed → `interview-prep`, alongside competitor research. Run `research-synthesis` once the sessions are done.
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

   Pass **paths, not contents**. The skill reads each folder's index (`README.md` or `INDEX.md`) first and opens only the files it needs. That way it reads existing truth instead of re-asking the user, without loading the whole repo.
3. **Run it.** Follow that skill's instructions fully. The skill returns a **phase-end package**: the files and entries it wants written to the repo.
4. **Record the run.** Add the deliverable links and a run-log line to `ENGAGEMENT.md` (or the hub). Keep the package in the working folder until the phase ends.
5. **Recommend the next step.** One line on what came out of the run, then the next skill to run and why.

## 6. Ending a phase: save to the repo

When every skill in a phase is done or skipped and the user agrees the phase is finished, read `references/phase-end.md` and follow its section 6, including the phase gates.

## 7. Ending the engagement: case study

When the last phase is done, read `references/phase-end.md` and follow its section 7.

## 8. Quick commands

- "New engagement for X" → section 3
- "Where are we on X?" or "What's next?" → section 4
- "Run competitor research for X" → section 5, still checking inputs
- "Close the phase" or "Save to repo" → section 6
- "Skip X" → mark it skipped in `ENGAGEMENT.md`, with the reason
