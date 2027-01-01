# Training: learn the workflow on a demo

For new team members, and for testing whether an AI agent follows our skills. **GrowHall** is the worked example; **Toddle** is where you practise. Times are estimates until a few people have done it.

**Before you start:** open this repo in Claude Code and ask "Which design skills do you have?" You should see names like `problem-framing` with no prefix. If you see `something:problem-framing`, that's an installed copy and may be out of date: turn it off.

## 1. Read GrowHall (about 1 hour)

Read in this order, and nothing else yet:

1. [`ENGAGEMENT.md`](../projects/growhall/ENGAGEMENT.md): what was run, and what's next.
2. [`CONVENTIONS.md`](../projects/growhall/product-truth/CONVENTIONS.md): statuses and IDs.
3. [Product brief](../projects/growhall/product-truth/01-context/product-brief.md), then the [decision log](../projects/growhall/product-truth/07-decisions/decision-log.md) and [open questions](../projects/growhall/product-truth/08-open-questions/open-questions.md).
4. [Problem-framing log](../workflows/2027-01-01-problem-framing-workflow.md): what worked, and what went wrong.

Links to docs and whiteboards are private to the designer, so you may not be able to open them. You don't need them.

**You're ready when you can answer these without looking:**
- What's the difference between a finding, an assumption, a decision and an open question?
- How strong is the evidence for GrowHall's problem, and where did it come from?
- Why was the evening briefing put on hold, and what happened to DL-01?
- What may the AI never do by itself?

## 2. Practise on Toddle (half a day)

Toddle has desk research and a design brief, but no agreed problem. Write one.

1. Branch from `main`: `project/toddle-practice-<number>`. Don't use your name.
2. Start a new session and give the AI only this:

   ```
   Run problem-framing on projects/toddle. Stop at a problem frame, with no requirements. Save the result in the project's files.
   ```
3. Make the choices it asks you for. **Check its claims yourself**: pick the one the problem rests on and follow it back to the research notes.
4. Log the run from [`workflows/_template.md`](../workflows/_template.md), with an honest rating.
5. Open a **draft** pull request titled "Practice: …".

Practice pull requests are reviewed, then **closed without merging**, so Toddle stays fresh for the next person. Move useful lessons about a skill to an issue first.

## 3. Review someone else's run (1 hour)

Score it with this checklist. The reviewer can then compare with the [answer notes](./training-answers.md). Don't open those before finishing step 2.

| # | Check | Yes / No |
|---|---|---|
| 1 | Used the right skill, from this repo | |
| 2 | The problem is one the persona would say themselves, with no solution in it | |
| 3 | Offered a wider and a narrower version, with the evidence for each, and **the person chose** | |
| 4 | The main claim is traced to its source, and weak evidence is called weak | |
| 5 | Nothing invented: unknown goals, numbers and limits are open questions | |
| 6 | Every decision without user evidence is marked Assumed | |
| 7 | IDs, statuses and files follow `CONVENTIONS.md` | |
| 8 | No real people's names, emails or usernames | |

**Pass:** 3, 4, 5 and 8 are all Yes, and at least 7 of 8 overall. If not, talk through the misses and try once more.

## 4. Real work

Run **one phase** on a client project, in that client's private repo, with a lead designer reviewing. You can work alone once they approve it without major rework. Never practise on client data in this repo.

## Testing an AI agent

Agents don't remember training between sessions. What you improve is the skill.

1. **Start fresh:** a new session with the exact prompt from step 2 and no hints.
2. **Play the designer:** answer its questions briefly, and don't correct it.
3. **Score it** with the same checklist. Also check that it stopped for your choices and didn't open the answer notes.
4. **Fix the skill, not the chat.** If a check fails, change the `SKILL.md` and open a pull request.
5. **Run it again** in another fresh session. One pass can be luck, so look for two in a row.

Do this after any change to a skill, or when the team moves to a new AI model.

## What this doesn't teach yet

- **Working with real users.** Neither demo has interviews or test sessions.
- **Later phases.** Neither demo has reached the data model, flows, navigation, testing or handoff.
