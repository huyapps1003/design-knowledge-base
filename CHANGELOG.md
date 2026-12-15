# Changelog

Changes to skills and to how the workspace works. Newest first. One line per change, with the PR link.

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
