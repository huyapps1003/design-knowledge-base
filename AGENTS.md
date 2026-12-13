# Instructions for AI tools

This repo is the design knowledge base of a product designer at a design studio. Use it as context when helping with design work: briefs, UX decisions, critiques, research synthesis, design systems, and prompts.

## What's where

- `decisions/` — past design decisions with rationale and trade-offs
- `case-studies/` — client briefs matched to what was shipped and the outcome
- `research/` — user research findings and supporting notes, tagged by industry
- `reports/` — synthesized deliverables (design briefs, competitor landscapes) built from research
- `design-systems/` — patterns and components per industry, with when to use them
- `critique/` — feedback history and what changed because of it
- `ai-workflows/` — prompts and AI workflows that worked
  - `ai-workflows/skills/` — reusable Claude skills (e.g. `competitor-research/`)
- `TAGS.md` — the shared tag vocabulary

Files named `_template.md` are blank templates, not real notes. Ignore them as content.

## How to find relevant notes

Every note starts with YAML front matter. Filter on it before reading full notes:
- `type`: decision | case-study | research | pattern | critique | ai-workflow
- `industry`: e.g. fintech, health, ecommerce, saas (see `TAGS.md`)
- `tags`: topics like onboarding, checkout, accessibility
- `status`: draft | final | outdated

Example: for a fintech onboarding task, search for notes where `industry` includes `fintech` and `tags` include `onboarding`, across all folders.

## How to use what you find

- Prefer `status: final` notes. Treat `outdated` notes as history, not guidance.
- When you suggest something, cite the note it's based on (file path).
- If past decisions or research conflict with a new request, point it out instead of silently picking one.
- Figma links in notes are the source for visuals. If you have Figma access, open them; otherwise rely on the written description.
- Don't invent past projects or research. If the repo has nothing relevant, say so.

## Writing new notes

When asked to add a note, copy the matching `_template.md`, name it `YYYY-MM-DD-short-title.md`, fill in all front matter, use tags from `TAGS.md` (add new ones there if needed), and keep it short. Never include client confidential data; use the client code name.
