# Instructions for AI tools

This repo is the public design knowledge base of a product designer who runs AI-assisted client design work. It holds reusable patterns, AI workflows and agent skills. Use it as context when helping with design work.

## What's where

- `decisions/` — past design decisions with rationale and trade-offs
- `case-studies/` — client briefs matched to what was shipped and the outcome
- `research/` — user research findings and supporting notes, tagged by industry
- `reports/` — synthesized deliverables (design briefs, competitor landscapes) built from research
- `skills/` — agent skills for the AI product design workflow. These are **instructions to follow, not notes**. They use `SKILL.md` front matter (`name`, `description`) instead of note front matter. Start with `skills/README.md`.
- `design-systems/` — patterns and components per industry, with when to use them
- `critique/` — feedback history and what changed because of it
- `ai-workflows/` — prompts and AI workflows that worked
  - `ai-workflows/skills/` — reusable Claude skills (e.g. `competitor-research/`)
- `TAGS.md` — the shared tag vocabulary

Files named `_template.md` are blank templates, not real notes. Ignore them as content.

**Client work is not here.** Each client has its own private repo using the product-truth structure described in `skills/product-dev-workflow/references/client-repo.md`. Never write client names, briefs, research, decisions or data into this repo.

## How to find relevant notes

Notes in `design-systems/` and `ai-workflows/` start with YAML front matter. Filter on it before reading full notes:
- `type`: pattern | ai-workflow
- `industry`: e.g. fintech, health, ecommerce, saas (see `TAGS.md`)
- `tags`: topics like onboarding, checkout, accessibility
- `status`: draft | final | outdated

## How to use what you find

- Prefer `status: final` notes. Treat `outdated` notes as history, not guidance.
- When you suggest something, cite the note it's based on (file path).
- If a pattern here conflicts with a client's product truth, the client's product truth wins for that client. Point out the conflict instead of silently picking one.
- Figma links in notes are the source for visuals. If you have Figma access, open them; otherwise rely on the written description.
- Don't invent past projects or patterns. If the repo has nothing relevant, say so.

## Writing new notes

When asked to add a note, copy the matching `_template.md`, name it `YYYY-MM-DD-short-title.md`, fill in all front matter, use tags from `TAGS.md` (add new ones there if needed), and keep it short. Keep it generic, with no client data.
