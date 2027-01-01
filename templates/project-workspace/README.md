# Project workspace template

The starting structure for one client engagement. Each project gets its **own private repo** built from this folder. It follows the product-truth model in [`skills/product-dev-workflow/references/client-repo.md`](../../skills/product-dev-workflow/references/client-repo.md).

## Start a project

1. Create a **private** repo named `project-<client>` (e.g. `project-acme`).
2. Copy everything in this folder into it, except this README.
3. Fill in the Overview in `ENGAGEMENT.md`.
4. Delete folders you won't use yet. Skills create the folders they write to.
5. Open your AI tool in the project repo, with this toolkit added to the same session (in the Claude Code terminal, `--add-dir <path to toolkit>`). Check that `problem-framing` shows up as a skill, then ask it to run `product-dev-workflow`.

## What's inside

```
project-<client>/
├── AGENTS.md            tells AI tools how to work in this project
├── ENGAGEMENT.md        shared state: phase, deliverables, run log, who's on it
├── research/            evidence only: findings, sources, confidence (RES-F)
├── deliverables/        reports, briefs and other synthesized outputs (may hold recommendations)
├── product-truth/       what is Known, Assumed or Open about the product
│   ├── CONVENTIONS.md
│   ├── 01-context/      product brief, glossary
│   ├── 02-users/        personas, jobs-to-be-done
│   ├── 03-domain/       object registry and OBJ cards
│   ├── 07-decisions/    DL log
│   └── 08-open-questions/  OQ log
└── case-study/          written at the end
```

## How people and AI share the work

- **AI drafts, people decide.** AI writes findings and proposals and opens phase-end PRs. The lead designer reviews and is the only one who confirms decisions.
- **`ENGAGEMENT.md` is the shared state.** Anyone, or any AI session, reads it first to pick up where the last one stopped.
- **One PR per phase.** The phase-end PR is the team's review moment.
- **Lessons flow back.** If a phase taught something reusable, write it up as a generic note in the toolkit's `patterns/` or `workflows/`.
