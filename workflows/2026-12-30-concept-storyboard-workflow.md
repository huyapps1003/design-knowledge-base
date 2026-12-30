---
type: ai-workflow
title: Concept storyboard and session guide
date: 2026-12-30
tool: claude
task: prototyping
industry: [education]
tags: [storyboarding, ideation]
rating: 4
tokens: not measured
subagents: 0
status: draft
related:
  - skills/2-define/concept-storyboard/SKILL.md
  - projects/growhall/ENGAGEMENT.md
---

# Workflow: from a chosen concept to a storyboard people can react to

Trial on a demo project. **Nobody has been shown the storyboard**, so the rating covers making it, not what it taught us.

## When to use it

A concept is chosen but still Assumed, and you want reactions to the idea before designing screens.

## Inputs

- The chosen concept, its riskiest assumption and an assumed journey.
- Three choices from the designer: audience, the one question to answer, and the moment.

## Prompt

```
Try concept-storyboard on <concept>
```

Then answer the skill's one round of questions and approve the captions.

## Steps

1. The designer chose users as the audience, "would they act on it?" as the question, and a weekday evening.
2. The AI wrote six captions in chat, listed the holes it found, and proposed a pass mark.
3. The designer approved both.
4. The AI drew six frames, checked them as images, fixed crowded text, and put them on a whiteboard.
5. It wrote a separate session guide for the team.

## Example output

> **Frame 6.** "It's Wednesday, 9 am. The lesson is about to start."
> The frame doesn't show whether the concept was used. The interviewer asks, "What happens now?"

## Token notes

Not measured. Loading the whiteboard tool's instructions and drawing the frames seemed to be the largest parts. Approving captions first avoided redrawing.

## What worked / what to watch out for

- **Worked:** writing captions first. Eight holes came up before anything was drawn, and two changed the concept.
- **Worked:** drawing objects instead of people kept the story neutral.
- **Worked:** ending on an open moment gives one clear answer to score.
- **Watch out:** file names show on a shared screen. The skill now asks for a neutral title.
- **Watch out:** all six frames sit on one board, so zoom in or people see the ending early. The guide now says so.
- **Watch out:** preview the drawings; text was cramped in the first version.
- **Not tried:** a real session, and the stakeholder and team versions.
