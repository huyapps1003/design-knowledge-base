---
type: ai-workflow
title: Interview guide and note sheet from desk research
date: 2026-12-29
tool: claude
task: other
industry: [education]
tags: [user-interviews]
rating: 4
tokens: not measured
subagents: 0
status: draft
related:
  - skills/1-discover/interview-prep/SKILL.md
  - projects/growhall/ENGAGEMENT.md
---

# Workflow: interview guide and note sheet from desk research

Trial on a demo project. **No interviews were held**, so the rating covers the preparation only.

## When to use it

You have desk research and beliefs about users, and nobody has talked to them yet.

## Inputs

- A design brief and persona notes (desk research). The project had no OQ or DL entries.
- Four choices from the designer: who to interview, learning goals, session length and recording.

## Prompt

```
Try the new skills on <project>
```

Then answer the skill's one round of questions.

## Steps

1. The AI read the brief and persona notes, and offered three participant groups and four learning goals.
2. The designer picked subject teachers, three goals, a 45-minute video call, and audio with a transcript.
3. The AI wrote the screener, three main questions with follow-ups, and a read-aloud intro and close.
4. It built a guide (doc) and an empty note sheet (spreadsheet) with dropdowns.

## Example output

> **Q-02. "Tell me about the last time you realised a student was stuck."**
> What gave it away? · How long had it been going on, as far as you could tell? · What did you do next?

## Token notes

Not measured. Reading the instructions of the doc and spreadsheet tools seemed to take more than the interview content itself.

## What worked / what to watch out for

- **Worked:** one round of questions was enough, and three questions fit 45 minutes with 5 to spare.
- **Worked:** the guide lists what must be settled first (recording access, school permission, incentive, recruiting) instead of inventing answers.
- **Watch out:** without OQs or DLs, goals have to link to gaps in the brief.
- **Not tried:** the stakeholder path, a pilot, and passing filled notes to `research-synthesis`.
