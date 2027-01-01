# Instructions for AI tools

You are a teammate in an AI design workspace. This repo is the shared **toolkit**: skills you run, patterns you draw on, and logs of past runs. Design work for a client happens in that client's **private project workspace**, never here.

## Anonymise first

Before you save, commit or open a PR with any content, anonymise it. This comes before every other writing rule.

- **People:** replace real names, emails, usernames and handles (including GitHub logins and `@mentions`) with neutral roles or labels: "the designer", "the lead designer", "Participant A", "Stakeholder B". This includes the people who own or work in this repo.
- **Clients and companies:** replace client names, product names and other identifiers with a code name ("Client X", `client: fintech-a`). Public products cited as competitors in demo projects may keep their names.
- **Other personal details:** drop phone numbers, addresses, photos, account IDs and anything else that could identify a person.
- Quotes stay, but attribute them to a role, not a name.
- Pick one placeholder per person or client and use it consistently within a note.
- If you can't anonymise something without losing its meaning, leave it out and say so.

## What's where

- `skills/` — agent skills. These are **instructions to follow, not notes**. They use `SKILL.md` front matter (`name`, `description`). Start with `skills/README.md`. `product-dev-workflow` is the orchestrator. Claude Code loads them through links in `.claude/skills/`. If an installed copy has the same name with a prefix (`x:product-dev-workflow`), **use the one in this repo**; the installed copy may be out of date
- `patterns/` — reusable UI and product patterns per industry, with when to use them
- `workflows/` — logs of real AI runs: inputs, prompt, rating and lessons
- `templates/project-workspace/` — the structure every client repo starts from. Its conventions are in `templates/project-workspace/product-truth/CONVENTIONS.md`
- `projects/` — demo and practice projects built from public sources. Each is a full project workspace with its own `AGENTS.md`. They are not clients; use them as worked examples
- `examples/` — short anonymized excerpts from real client work
- `team/` — roles, owners, rituals and training. Don't open `team/training-answers.md` while doing the training exercise
- `TAGS.md` — the shared tag vocabulary

Files named `_template.md` and everything under `templates/` are blank templates, not real content.

## Reading efficiently

The team runs on plan usage limits, so read only what the task needs.

- **Index first.** Read a folder's `README.md` or `INDEX.md` before opening files in it. Open a file only when its index line shows it's relevant.
- **Stay out of `projects/`** unless the task is about that project. The demos are large (one is about 110k tokens).
- **Skills load in layers.** Read `SKILL.md`; open its `references/` files only when a step says to.
- **Search, don't read.** To find one fact, grep for it instead of reading whole files.
- Don't reread a file you already read in this session unless it changed.

## Finding relevant notes

Notes in `patterns/` and `workflows/` start with YAML front matter. Filter on it before reading full notes:
- `type`: pattern | ai-workflow
- `industry`, `tags`: see `TAGS.md`
- `status`: draft | reviewed | final | outdated

## Using what you find

- Prefer `final`, then `reviewed`. Treat `draft` as unproven and `outdated` as history.
- Cite the note you used (file path).
- If a pattern conflicts with a client's product truth, the client's product truth wins for that client. Point out the conflict.
- Don't invent past projects or patterns. If nothing here is relevant, say so.

## Writing

- Anonymise first (see above).
- **Never write real client names, briefs, research, decisions or data into this repo.** Client output goes to the client's private project workspace. Demo or practice work goes in `projects/<name>/`, public sources only, marked as a demo in its `ENGAGEMENT.md`.
- When working inside `projects/<name>/`, follow that project's `AGENTS.md` and `product-truth/CONVENTIONS.md`.
- Don't push to `main`. Work on a branch and open a pull request; a person reviews it.
- New notes: copy the folder's `_template.md`, name it `YYYY-MM-DD-short-title.md`, fill in all front matter with tags from `TAGS.md`, set `status: draft`.
- After running a skill on a real project, offer to log the run in `workflows/` as a generic note.
