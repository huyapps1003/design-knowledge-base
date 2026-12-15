# Skills: AI product design workflow

Agent skills for running a client product design engagement. Each skill is a folder with a `SKILL.md`, the standard skill format, so Claude and other agent tools can load it directly.

These files are **instructions to follow, not knowledge notes**. They contain no client data.

## Workflow

`product-dev-workflow` is the orchestrator. It tracks the phase, checks that each skill has its inputs, runs the skills, and at the end of each phase saves results to the client's private repo as a pull request.

| Phase | Skill | Status |
|---|---|---|
| — | [product-dev-workflow](./product-dev-workflow/SKILL.md) | built |
| 1 Discover | [competitor-research](./1-discover/competitor-research/SKILL.md): market landscape + shortlist, optional design brief | built |
| 1 Discover | [competitor-ux-research](./1-discover/competitor-ux-research/SKILL.md): UX teardown of the shortlist | built |
| 1 Discover | research synthesis | planned |
| 2 Define | problem framing / PRD | planned |
| 2 Define | [conceptual-data-model](./2-define/conceptual-data-model/SKILL.md) | built |
| 2 Define | user flows | planned |
| 3 Design | IA and navigation | planned |
| 4 Validate & deliver | usability test plan | planned |
| 4 Validate & deliver | design handoff spec | planned |

New phase skills go in the folder for their phase: `1-discover/`, `2-define/`, `3-design/` or `4-validate/`.

## Standalone skills

Skills that work independently of the phase workflow go in `skills/standalone/`. There are none yet.

## The Discover chain

```
competitor-research ──shortlist──▶ competitor-ux-research ──findings──▶ competitor-research (brief, optional)
 market + who competes              UX teardown of 3-5 rivals             personas, IA, flows, specs
```

Start with `competitor-research` when you only have a product URL. Skip straight to `competitor-ux-research` when you already know the competitors.

## Where client knowledge goes

Never in this repo. Each client has its own **private project workspace**, created from [`templates/project-workspace/`](../templates/project-workspace/README.md), using the product-truth structure:
- research as evidence
- Known/Assumed/Open statuses
- DL decisions, OQ open questions and OBJ object cards

See [client-repo.md](./product-dev-workflow/references/client-repo.md).

## Handoffs

- **competitor-research** produces RES-F market findings and a shortlist. `competitor-ux-research` reads the shortlist.
- **competitor-ux-research** produces RES-F findings, a feature matrix and a vocabulary list. The data model and the optional design brief read them.
- **The data model** produces OBJ cards and glossary terms. User flows and IA will read these.
- **Every skill** returns a phase-end package. The orchestrator numbers its IDs and opens one pull request per phase.
