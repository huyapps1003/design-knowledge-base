# AI Design Workspace

A shared workspace where designers and AI agents do product design work together. This repo is the **toolkit**: the skills the AI runs, the patterns it draws on, the workflow logs that show what worked, and the template every project starts from.

Client work never lives here. Each engagement gets its own **private project workspace**, created from [`templates/project-workspace/`](./templates/project-workspace/README.md).

```
Toolkit (this repo, public)            Project workspace (one private repo per client)
├── skills/      what AI runs    ───▶  runs here, writes research, decisions, objects
├── patterns/    what AI draws on ───▶ cited in design work
├── workflows/   run logs + ratings ◀── lessons come back as generic notes
└── templates/   project-workspace ──▶ copied to start each project
```

## Folders

| Folder | What goes in it |
|---|---|
| `skills/` | Agent skills, one per step of the design workflow, plus an orchestrator. Instructions, not notes |
| `patterns/` | Reusable UI and product patterns per industry, with when to use them |
| `workflows/` | Logs of real AI runs: inputs, prompt, rating, what to watch out for |
| `templates/project-workspace/` | The starting structure for a client's private repo |
| `examples/` | Anonymized sample outputs, so people can see what a skill produces |
| `team/` | Roles, ownership and team rituals |

## Start here

- **Starting a project?** Follow [`templates/project-workspace/README.md`](./templates/project-workspace/README.md), then ask your AI tool to run `product-dev-workflow`.
- **Adding or changing something?** Read [`CONTRIBUTING.md`](./CONTRIBUTING.md). Every change goes through a pull request.
- **Using it with AI?** [`AGENTS.md`](./AGENTS.md) tells Claude, Cursor, Copilot and others how to read this repo.

## Rules of thumb

- **No client data here.** No client names, briefs, research or decisions. Turn a lesson from client work into a generic pattern or workflow note.
- Write the *why*, not just the *what*. That's what AI tools can't guess.
- One note = one pattern or one workflow. Short and honest beats long and polished.
- Paste Figma links ("Copy link to selection") instead of images.
