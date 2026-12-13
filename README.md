# Design Knowledge Base

My reusable design knowledge and AI workflow, written down so that I and AI tools can use it. This repo is **public**: it holds only generic patterns, AI workflows and skills. Client work lives in a private repo per client (see [skills/](./skills/README.md)).

## Folders

| Folder | What goes in it |
|---|---|
| `skills/` | Agent skills for the AI product design workflow (orchestrator + one skill per step) |
| `design-systems/` | Patterns and components that work per industry |
| `ai-workflows/` | Prompts and AI workflows that actually worked |

`design-systems/` and `ai-workflows/` each have a `_template.md`. Copy it, rename it, fill it in.

## How to add a note

1. Copy the folder's `_template.md`.
2. Name it `YYYY-MM-DD-short-title.md` (e.g. `2026-11-22-checkout-one-page.md`).
3. Fill in the front matter tags at the top (see `TAGS.md` for the shared list).
4. Paste Figma links instead of images. Use "Copy link to selection" so the link points at the exact frame.
5. Commit. Short and honest beats long and polished.

## How to add a skill

Put it in `skills/<phase>/<skill-name>/SKILL.md` and add a row to the table in [skills/README.md](./skills/README.md).

## Rules of thumb

- One note = one pattern or one workflow.
- Write the *why*, not just the *what*. That's what AI tools can't guess.
- **No client data.** No client names, briefs, research or decisions. If a lesson from client work is worth keeping here, rewrite it as a generic pattern.
- Link related notes with relative paths.

## Using it with AI

`AGENTS.md` tells AI tools (Claude, Cursor, Copilot, ChatGPT, etc.) how to read this repo. `CLAUDE.md` points to it for Claude Code.
