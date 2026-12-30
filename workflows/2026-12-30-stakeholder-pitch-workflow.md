---
type: ai-workflow
title: Stakeholder pitch deck and prep notes
date: 2026-12-30
tool: claude
task: documentation
industry: [education]
tags: [stakeholder-pitch]
rating: 4
tokens: not measured
subagents: 1
status: draft
related:
  - skills/2-define/stakeholder-pitch/SKILL.md
  - projects/growhall/ENGAGEMENT.md
---

# Workflow: from an untested concept to a pitch for one decision

Trial on a demo project. **The pitch hasn't been presented**, so the rating covers preparing it, not whether it works.

## When to use it

You need a yes from someone with authority, and want the ask to match what you really know.

## Inputs

- The concept, its open questions and the agreed pass mark.
- Four choices from the designer: the ask, who decides, what they care about, and the format.

## Prompt

```
Try stakeholder-pitch on <concept>
```

Then answer the skill's one round of questions and approve the headlines.

## Steps

1. The AI compared the evidence with the ask. With desk research only, it suggested asking for access to teachers, not design time.
2. The designer chose that ask, a head of product, and a 5-minute live format.
3. The AI wrote the core sentence, seven headlines, a fallback and the hardest questions in chat. The designer approved them.
4. It tried to check the two studies behind slide 3 and couldn't open either, so it softened that headline.
5. It built the deck, looked at every slide, enlarged the text, and wrote private prep notes.

## Example output

> **Slide 6.** "Three guesses could sink this idea, and we haven't checked any."

## Token notes

Not measured. Loading the slide tool's instructions seemed to be the largest part. One subagent tried to read the two papers.

## What worked / what to watch out for

- **Worked:** matching the ask to the evidence. It turned "approve this idea" into "help us meet six teachers".
- **Worked:** approving headlines before any slides.
- **Watch out:** the sources were checked after the headlines were approved, so one had to change. The skill now checks first.
- **Watch out:** the slide turned an agreed pass mark into "design it" or "stop". The skill now asks for approval of that wording.
- **Watch out:** the first version's text was too small. The skill now sets minimum sizes.
- **Not tried:** a real meeting, the 3-minute and one-page versions, and the decision record.
