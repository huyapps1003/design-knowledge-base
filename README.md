# Design Knowledge Base

My design context, written down so I (and AI tools) can reuse it. Text lives here as Markdown; visuals stay in Figma and get linked from the notes.

## Folders

| Folder | What goes in it |
|---|---|
| `decisions/` | Design decisions and why I made them |
| `case-studies/` | Client brief → what we did → outcome |
| `research/` | User research and insights, tagged by industry |
| `design-systems/` | Patterns and components that work per industry |
| `critique/` | Feedback I got or gave, and what changed |
| `ai-workflows/` | Prompts and AI workflows that actually worked |

Each folder has a `_template.md`. Copy it, rename it, fill it in.

## How to add a note

1. Copy the folder's `_template.md`.
2. Name it `YYYY-MM-DD-short-title.md` (e.g. `2026-11-22-checkout-one-page.md`).
3. Fill in the front matter tags at the top (see `TAGS.md` for the shared list).
4. Paste Figma links instead of images. Use "Copy link to selection" so it points at the exact frame.
5. Commit. Short and honest beats long and polished.

## Rules of thumb

- One note = one decision, project, study, or prompt.
- Write the *why*, not just the *what*. That's what AI tools can't guess.
- Strip client secrets. Use a code name if needed (`client: fintech-a`).
- Link related notes with relative paths, e.g. `[checkout case](../case-studies/2026-11-22-fintech-a.md)`.

## Using it with AI

`AGENTS.md` tells AI tools (Claude, Cursor, Copilot, ChatGPT, etc.) how to read this repo. `CLAUDE.md` points to it for Claude Code.
