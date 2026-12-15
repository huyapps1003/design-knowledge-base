# Skills: AI product design workflow

Agent skills for running a client product design engagement. Each skill is a folder with a `SKILL.md`, the standard skill format, so Claude and other agent tools can load it directly.

These files are **instructions to follow, not knowledge notes**. They contain no client data.

## Workflow

`product-dev-workflow` is the orchestrator. It tracks the phase, checks that each skill has its inputs, runs the skills, and at the end of each phase saves results to the client's private repo as a pull request.

| Phase | Skill | Status |
|---|---|---|
| — | [product-dev-workflow](./product-dev-workflow/SKILL.md) | built |
| 1 Discover | [competitor-ux-research](./1-discover/competitor-ux-research/SKILL.md) | built |
| 1 Discover | research synthesis | planned |
| 2 Define | problem framing / PRD | planned |
| 2 Define | [conceptual-data-model](./2-define/conceptual-data-model/SKILL.md) | built |
| 2 Define | user flows | planned |
| 3 Design | IA and navigation | planned |
| 4 Validate & deliver | usability test plan | planned |
| 4 Validate & deliver | design handoff spec | planned |

New phase skills go in the folder for their phase: `1-discover/`, `2-define/`, `3-design/` or `4-validate/`.

## Standalone skills

Skills that work independently of the phase workflow live in `skills/standalone/`:

| Skill | Purpose |
|---|---|
| [competitor-research](./standalone/competitor-research/SKILL.md) | Two-phase competitor research: give it a product URL → landscape report + product design brief |

## Where client knowledge goes

Never in this repo. Each client has its own **private project workspace**, created from [`templates/project-workspace/`](../templates/project-workspace/README.md), using the product-truth structure:
- research as evidence
- Known/Assumed/Open statuses
- DL decisions, OQ open questions and OBJ object cards

See [client-repo.md](./product-dev-workflow/references/client-repo.md).

## Handoffs

- **Competitor research** produces RES-F findings and a vocabulary list. The data model reads both.
- **The data model** produces OBJ cards and glossary terms. User flows and IA will read these.
- **Every skill** returns a phase-end package. The orchestrator numbers its IDs and opens one pull request per phase.
