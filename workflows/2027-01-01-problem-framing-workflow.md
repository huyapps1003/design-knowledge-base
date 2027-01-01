---
type: ai-workflow
title: Problem frame from desk research
date: 2027-01-01
tool: claude
task: other
industry: [education]
tags: [product-strategy]
rating:            # not rated by the designer
tokens: not measured
subagents: 0
status: draft
related:
  - skills/2-define/problem-framing/SKILL.md
  - projects/growhall/ENGAGEMENT.md
---

# Workflow: from desk research to a problem frame

Trial of the upgraded skill on a demo project, with no client brief and no interviews.

## When to use it

Work has started without an agreed problem, and you need one before more ideas or requirements.

## Inputs

- Desk research, an assumed journey, the decision log and open questions.
- Three choices from the designer: the size of the problem, the persona, and how far to go.

## Prompt

```
Try problem-framing on <project>
```

## Steps

1. The AI offered three sizes of the problem. The designer picked the widest: too many separate tools.
2. The AI traced that claim to its sources and found it weak.
3. It drafted the frame in chat and pointed out that the chosen concept only solved part of the problem.
4. The designer put the concept on hold.
5. The AI wrote the frame, then adjusted the interview guide to match.

## Example output

> "Bring everything into one product" is a possible solution, not the problem.

## Token notes

Not measured.

## What worked / what to watch out for

- **Worked:** checking for a hidden solution. The design brief's main challenge turned out to be one.
- **Worked:** tracing the claim. "3–5 disconnected tools" was our own inference, about a different persona.
- **Watch out:** the evidence and the conflict with the concept came up after the designer had chosen. The skill now shows both beside each option.
- **Watch out:** framing after ideation can undo earlier work. Frame first when you can.
- **Not tried:** requirements, conflicting stakeholders, or a real client brief.
