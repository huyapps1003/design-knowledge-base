---
type: ai-workflow
title: Assumption map from desk research
date: 2026-12-30
tool: claude
task: other
industry: [education]
tags: [journey-mapping]
rating: 4
tokens: not measured
subagents: 0
status: draft
related:
  - skills/1-discover/journey-map/SKILL.md
  - projects/growhall/product-truth/02-users/subject-teacher-journey.md
---

# Workflow: assumption map from desk research

Trial on a demo project. **No users were involved**, so the rating covers the assumption map only. The evidence map and its mood line are untested.

## When to use it

You have a concept or a brief but no user research, and want to know which guesses to check first.

## Inputs

- A design brief and research notes (desk research only).
- Four choices from the designer: persona, goal, where the journey starts and ends, and how well they know the users.

## Prompt

```
Try journey-map on <project>
```

Then answer the skill's one round of questions, correct the draft, and pick the riskiest guesses.

## Steps

1. The AI read the notes and said there was no user research, so this would be an assumption map.
2. The designer confirmed the persona, goal and scope.
3. The AI drafted nine steps in chat, each labelled desk research or team guess, and suggested five risky guesses.
4. The designer picked three to check first.
5. The AI made the whiteboard and updated the existing interview guide to cover them.

## Example output

> **Guess 1 (J-06).** We assume the hard part is knowing what to reteach. If it's finding the time, a briefing doesn't solve it.

## Token notes

Not measured. Loading the whiteboard and doc tools' instructions again seemed to be the largest part. Showing the draft in chat first avoided rebuilding the board.

## What worked / what to watch out for

- **Worked:** labelling each step showed that only 3 of 9 had research behind them, all around marking and dashboards.
- **Worked:** it exposed a guess behind the chosen concept that nobody had written down.
- **Watch out:** guesses labelled G1 to G5 clashed with the interview guide's goals. The skill now numbers them `Guess 1`, `Guess 2`…
- **Watch out:** the question that covered all three guesses was marked "drop first" in the guide. The skill now checks this.
- **Not tried:** the evidence map, several participants, and split paths.
