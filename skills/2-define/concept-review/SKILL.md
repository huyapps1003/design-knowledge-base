---
name: concept-review
description: Decide what to do with a concept - continue, change it, pause it or stop. Checks the problem and the idea separately against the evidence, looks at value, business fit and effort, and argues the other side before recommending. Outputs a one-page review and a draft decision. Use for "review this concept", "is this idea worth it", "what do the test results mean for the concept", "should we continue or pivot", "compare these concepts".
---

# Concept Review

Turns what we know about a concept into **one decision: continue, change, pause or stop**. It runs in Define, best after sessions with users have been through `research-synthesis`. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**Not for:** finding holes in how the idea works (`concept-storyboard`), thinking up new ideas (`concept-ideation`), or getting sign-off (`stakeholder-pitch`).

**A review isn't evidence.** Opinions, the AI's included, never count as findings. An unknown is not a weakness, and not a strength either.

## 0. Read existing truth

Index first, then only what's needed:
- The concept: direction in the product brief, its DLs, its riskiest assumption, and concept cards if they exist.
- What was agreed in advance: pass marks and what each result leads to.
- Findings about the problem and the concept, with confidence. Note how many people, and who.
- Limits in the brief, Confirmed DLs, linked open questions.

**No evidence from users yet?** Say so first. The review can still spot a broken limit or choose what to test, but it can't end in "continue to design". Offer the cheapest test instead.

Raw session notes that haven't been synthesised? Recommend `research-synthesis` first.

## 1. Set up

In one AskUserQuestion round, confirm:
- which concept, or which 2–3 to compare
- what decision is due, and who makes it (by role)
- whether others are reviewing. If so, **each person rates alone before seeing anyone else's**, including yours

If the user has a view already, ask for it before sharing yours.

## 2. Check the problem and the idea separately

They fail for different reasons and lead to different next steps.

| | Question | Look for |
|---|---|---|
| **Problem** | Do these people have it, and does it matter to them? | Past behaviour, workarounds, how often |
| **Idea** | Does the one key function help with it? | What people did or said, unprompted, when they saw it |

Mark each **supported**, **challenged**, **mixed** or **unknown**, with citations and numbers ("4 of 5"). If a pass mark was agreed, use it exactly. **Never change it now**; if it was a bad rule, say so and test again.

## 3. Check the rest

Read `references/lenses.md`. Rate newness, business value, effort and limits as **strong**, **weak** or **unknown**, each with a one-line reason and source. No scores or averages: a total hides the one thing that sinks the idea.

## 4. Argue the other side

Before recommending, write the **strongest honest case against** the way you're leaning, in 2–3 sentences. For a favourite, that's why to stop; for one you'd drop, why to keep it. Then name **what would change your mind**.

If the AI helped create the concept, say so: it's not a neutral reviewer.

## 5. Recommend

| Problem | Idea | Recommend |
|---|---|---|
| Supported | Supported | **Continue**, unless a limit is broken |
| Supported | Challenged | **Change** the idea, or go back to `concept-ideation` |
| Challenged | Any | **Stop** this version; go back to `problem-framing` |
| Mixed or unknown | Any | **Pause**; run the cheapest test that settles it |
| Supported | Mixed or unknown | **Pause**; test the idea again, changed or with more people |

- A broken limit means change or stop, whatever the rest says.
- If the agreed rule points somewhere else, follow the rule and explain the difference.
- **Change** means naming what stays, what changes, and which finding asks for it. Change one main thing at a time, or you won't know what helped.
- Comparing concepts? Give each its own row and recommendation first, then pick.

Show it in chat and let the user decide. If they choose differently, record their reason, not yours.

## 6. Deliverable and phase-end package

Read the end of `references/lenses.md`, write the one-page review, and hand over the package.

**Partial reruns:** new findings rerun sections 2 and 5 only. Keep the earlier review; add a new dated one.

## 7. Final check

- The problem and the idea have separate results, each cited or marked unknown.
- The agreed pass mark was used unchanged.
- Nothing rests on an opinion presented as evidence.
- The case against is one a critic would accept as fair.
- One recommendation, one next step, and what would change it.
- The user or decision-maker decided, not the AI.
