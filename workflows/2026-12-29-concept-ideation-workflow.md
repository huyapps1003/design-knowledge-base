---
type: ai-workflow
title: Concept ideation from desk research
date: 2026-12-29
tool: claude
task: ideation
industry: [education]
tags: [ideation]
rating: 4
tokens: not measured
subagents: 0
status: draft
related:
  - skills/2-define/concept-ideation/SKILL.md
  - projects/growhall/ENGAGEMENT.md
---

# Workflow: from a direction to one concept worth testing

Trial on a demo project: 24 ideas, 2 concepts, 1 chosen. **Nothing was tested with users**, and the direction rests on desk research.

## When to use it

The problem is roughly agreed but the solution is still open. Best after `competitor-ux-research` and `problem-framing`; this trial ran before both.

## Inputs

- A design brief and persona notes.
- The designer's choices: direction, limits, how bold to go, and how to work (taking turns).

## Prompt

```
Try the new skills on <project>
```

Then answer the skill's questions, react to ideas in chat, and pick.

## Steps

1. The designer chose one of three directions and three limits.
2. They asked the AI to start, so it gave four contrasting ideas. The designer combined two, and the AI added two that built on that and one opposite.
3. The AI filled the pool to 24 with reverse brainstorming, trigger combinations and mash-ups, then grouped and rated it.
4. The designer picked three ideas. Two shared a test question, so they became two concepts.
5. The designer chose one. The AI made a whiteboard and a doc.

## Example output

> **The evening briefing.** The evening before a lesson, three lines say what to go back over, who needs it and a five-minute way to do it.
> **Riskiest assumption:** practice results are complete and recent enough to trust.

## Token notes

Not measured. As with interview prep, reading the whiteboard and doc tools' instructions seemed to be the largest part. Making both only after the final choice avoided rework.

## What worked / what to watch out for

- **Worked:** taking turns. The designer's reaction to four rough ideas led to the picks.
- **Worked:** strict need-fit rating: 3 strong, 16 partial, 5 weak.
- **Watch out:** newness was unchecked for every idea, because there was no UX teardown. The skill now warns about this at the start.
- **Watch out:** all three picks came from one family, so both concepts were safe. The skill now says so before shaping concepts.
- **Watch out:** the AI's ideas came first here, which may have steered the designer.
