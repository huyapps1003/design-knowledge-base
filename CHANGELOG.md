# Changelog

Changes to skills and to how the workspace works. Newest first. One line per change, with the PR link.

## 2027-01-01 — Training, and skills that load by themselves

- **Added:** `team/training.md`, an exercise on GrowHall and Toddle for new team members and for testing AI agents, with `team/training-answers.md` for reviewers. Draft until someone has done it.
- **Added:** links in `.claude/skills/`, so Claude Code loads all 18 skills when this repo is open.
- **Changed:** agents use this repo's skills over older installed copies. New skills need a link too.

## 2027-01-01 — Anonymise demo research

- **Fixed:** removed founders' names from the GrowHall and Toddle research, to follow the anonymise-first rule.

## 2027-01-01 — Media scan

- **Added:** `media-scan` (Discover): collects what people already say in public about a problem, leaves out marketing, and keeps people anonymous. Exact quotes and links stay out of the repo, because they can be searched. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** `research-synthesis` reads the scan sheet and caps its confidence. `interview-prep` uses its topics.

## 2027-01-01 — Problem framing, after its first trial

- **Changed:** `problem-framing` traces its main claim to the source, shows the evidence and the knock-on effects beside each version of the problem, and can stop at a frame without requirements.
- **Added:** GrowHall problem frame and persona (DL-05, DL-06, OQ-20 to OQ-23) and a workflow log. The evening briefing is on hold.

## 2026-12-30 — Upgrades to three skills

- **Changed:** `problem-framing` checks that the problem is one users would recognise, has no solution hidden inside and is the right size. It also shows where stakeholders expect different results, and can rerun when `concept-review` challenges the problem.
- **Changed:** `research-synthesis` lists surprises, keeps findings about the problem and the idea apart, and counts an agreed pass mark exactly as written.
- **Changed:** `usability-test-plan` adds a readiness check and a pilot before recruiting, session roles, and an open first wrap-up question.
- **Fixed:** seven skill descriptions had a colon that strict YAML readers reject. Only the punctuation changed.
- Parts are adapted from the Samsung Design Thinking Playbook v2.0. The changes to the three skills haven't been tried on a project yet.

## 2026-12-30 — Concept review

- **Added:** `concept-review` (Define): decides whether to continue, change, pause or stop a concept. Checks the problem and the idea separately against the evidence and the agreed pass mark, then argues the other side before recommending. Kept small on purpose: it doesn't repeat the storyboard's hole-finding or the pitch's hard questions. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.

## 2026-12-30 — Stakeholder pitch

- **Added:** `stakeholder-pitch` (Define, usable in any phase): prepares a short deck or one-pager that asks for one decision, matches the size of the ask to the evidence, shows a fair alternative and the main risk, and prepares answers to hard questions. Records the decision afterwards. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** After the first trial, on the GrowHall demo: `stakeholder-pitch` opens its sources before headlines are approved, gets approval for what each test result leads to, and sets minimum text sizes.
- **Added:** GrowHall pitch results (OQ-18, OQ-19) and a workflow log.
- **Changed:** `concept-storyboard` points to `stakeholder-pitch` when a formal decision is needed.

## 2026-12-30 — Concept storyboard

- **Added:** `concept-storyboard` (Define, after `concept-ideation`): turns one concept into a six-frame story, checks it for holes, and plans a 10–15 minute session to get reactions before any screens are designed. The version for users stays neutral, with no happy ending. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** After the first trial, on the GrowHall demo: storyboards for users get a neutral title, are shown in parts, and are scored on the answer to "What happens now?" at frame 6.
- **Added:** GrowHall storyboard results (DL-03, DL-04, OQ-15 to OQ-17) and a workflow log.
- **Changed:** `research-synthesis` also reads notes from storyboard sessions, and `usability-test-plan` points questions about the idea itself to `concept-storyboard`.

## 2026-12-30 — Journey map

- **Added:** `journey-map` (Discover, after `research-synthesis`): maps how one persona gets something done today, with evidence for every step, and picks 2–3 moments worth designing for. Without user research it makes an assumption map with no mood line, which feeds `interview-prep`. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** After the first trial, on the GrowHall demo: risky guesses are numbered `Guess 1`, `Guess 2`… so they don't clash with other IDs, and the skill checks that an existing interview guide covers the guesses picked.
- **Added:** GrowHall assumption map (DL-02, OQ-10 to OQ-14) and a workflow log.
- **Changed:** `problem-framing`, `concept-ideation` and `interview-prep` read the journey file. `user-flows` no longer answers to "journey for X".
- **Added:** `J` IDs in the conventions, and `<persona>-journey.md` in `02-users/`.

## 2026-12-29 — First trial of the new skills

- **Changed:** `concept-ideation` warns up front when there's no UX teardown to judge newness against, points out when the designer's picks all come from one family before shaping concepts, and drops the newness axis from the whiteboard when every idea is unchecked. All three came from the first trial on the GrowHall demo.
- **Added:** GrowHall trial results (DL-01, OQ-01 to OQ-09) and two workflow logs.

## 2026-12-29 — Interview prep

- **Added:** `interview-prep` (Discover, before `research-synthesis`): turns open questions and Assumed decisions into learning goals, a screener, an interview guide with neutral questions, and a note sheet. Has a separate path for stakeholder interviews. Parts are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** `research-synthesis` reads the `interview-prep` note sheet directly, and doesn't treat the note-taker's interpretation or stakeholder beliefs about users as evidence on their own.
- **Changed:** The orchestrator suggests `interview-prep` when users or stakeholders can be interviewed.

## 2026-12-29 — Concept ideation

- **Added:** `concept-ideation` (Define, after `problem-framing`): sets a cited direction, generates 20–30 ideas with contrasting methods, screens them with the designer and shapes 1–3 concept cards, each with its riskiest assumption and cheapest test. Methods are adapted from the Samsung Design Thinking Playbook v2.0. Draft until used on a project.
- **Changed:** The orchestrator runs `concept-ideation` when the solution is still open, and the Define → Design gate checks that a concept direction is chosen or the step was skipped with a reason.
- **Added:** `Concept direction` section in the product brief template; `I` and `C` IDs in the conventions.

## 2026-12-17 — Anonymise first

- **Added:** "Anonymise first" rule in `AGENTS.md`, `CLAUDE.md`, the project template and demo project `AGENTS.md`, `CONTRIBUTING.md` and the PR checklist: replace real names, emails, usernames and client identifiers with neutral placeholders before saving.
- **Changed:** Personal handles removed from `team/roles.md` and `.github/CODEOWNERS`; owners are listed by role.

## 2026-12-16 — Design system audit

- **Added:** `design-system-audit` (Design), rebuilt from the earlier `add-design-system-audit` branch to match the workflow: index-first reading, a token budget, `RES-F` findings in a research file, a design system summary for `ia-navigation` and `design-handoff-spec`, and a new "fit to this product" check against objects, flows and screens. Category checks, deliverables and the scoring rubric live in `references/`.
- **Changed:** After review: findings use confidence (high/medium/low) instead of status; the design system summary is a fixed section of the research file; screen coverage is checked by `design-handoff-spec` when the audit runs before IA; rubric adds Fit criteria, an overall-grade rule, a not-graded rule and non-overlapping grade bands; accessibility checks add non-text contrast and correct target size to WCAG 2.2 AA (24×24); live product URL drives a shipped-drift check; re-audits report change since the last audit; raw data saved next to the research file.
- **Changed:** Letter grades replaced with Nielsen Norman Group scales in plain words: each of six areas (Foundations, Components, Accessibility, Consistency, Governance, Product fit) is rated Absent → Exceptional, shown as a hexagon maturity profile with a one-line headline instead of an overall grade; findings are rated Blocker / Major / Minor / Cosmetic with when to fix, and a second designer confirms Blockers and Majors. `scoring-rubric.md` is now `rating-guide.md`.
- **Changed:** No skill is external any more.

## 2026-12-15 — Full workflow

- **Added:** `research-synthesis` (Discover, and after usability tests), `problem-framing` (Define), `user-flows` (Define), `ia-navigation` (Design), `usability-test-plan` (Validate) and `design-handoff-spec` (Validate). Every planned step is now built. All are draft until used on a project.
- **Added:** `04-flows/` (`FL` IDs) and `05-structure/screen-map.md` (`SCR` IDs) in the project template and conventions; `R` IDs for PRD requirements.
- **Changed:** Orchestrator table and phase gates cover the full workflow. `design-system-audit` is marked external (an installed plugin skill, not in this repo).

## 2026-12-15 — Discover chain

- **Changed:** `competitor-research` moved to `skills/1-discover/` and refocused on the market landscape: finding competitors, market context, and a 3–5 competitor shortlist. It no longer builds feature matrices or pricing tables.
- **Changed:** `competitor-ux-research` takes the landscape shortlist as its input and reuses its market findings instead of re-researching them.
- **Changed:** The design brief is now an optional `competitor-research` pass that runs after the UX teardown and builds on its feature matrix.
- **Changed:** `competitor-research` writes a `RES-F` research file and a phase-end package, so the orchestrator handles it like other phase skills.
- **Changed:** The orchestrator's Discover routing: product URL only → landscape then teardown; competitors known → teardown only.
- **Removed:** `skills/standalone/` is empty for now.

## 2026-12-15 — Token efficiency

- **Changed:** `competitor-research` runs 5 subagents instead of ~8 (3 landscape + 2 brief), on Sonnet, with budgets of 8 tool calls and 1,200 words per note. Brief agents read the landscape report, not the notes. The enhancement pass reads 2 notes, not all.
- **Added:** `competitor-research` can rerun one section with a single agent.
- **Added:** `INDEX.md` for every research notes folder, written by the skill and generated for the demo projects.
- **Changed:** `product-dev-workflow`, `competitor-ux-research` and `conceptual-data-model` keep end-of-run steps in `references/`, loaded only when needed (SKILL.md files cut by about 25%).
- **Changed:** `AGENTS.md` and the project template add index-first reading rules; agents stay out of `projects/` unless the task is about one.
- **Added:** `tokens` and `subagents` fields in the workflow-log template; token rules for skill authors in `CONTRIBUTING.md`.

## 2026-12-15 — AI Design Workspace

- **Changed:** Repo restructured as an AI design workspace: `design-systems/` → `patterns/`, `ai-workflows/` → `workflows/`, standalone skills → `skills/standalone/`.
- **Added:** `templates/project-workspace/` for client private repos and demo projects, `projects/` for demos, `team/`, `examples/`, `CONTRIBUTING.md`, CODEOWNERS, PR and issue templates.
- **Changed:** GrowHall and Toddle research and reports moved from `research/` and `reports/` into demo project workspaces under `projects/growhall/` and `projects/toddle/`.
- **Changed:** `competitor-research` now writes to the project workspace instead of this repo.
- **Changed:** Status lifecycle adds `reviewed` between `draft` and `final`.

## 2026-12-13

- **Added:** `competitor-research` standalone skill.
