---
name: media-scan
description: Learn how people talk about a problem from what they've already posted in public - reviews, forums, videos, blogs and comments. Filters out marketing, protects the people quoted and records observations that research-synthesis can read. Use for "what are people saying about X", "find complaints about Y", "we can't interview anyone yet", "scan Reddit or reviews", or to prepare better interview questions.
---

# Media Scan

Collects what people have **already said in public** about a problem, in their own words. It runs in Discover, before or alongside `interview-prep`, and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

**It doesn't replace interviews.** People who post are not typical: they're often very happy or very annoyed. A scan gives you words, complaints and workarounds to check. It can't tell you how common anything is.

**Not for:** finding competitors or market size (`competitor-research`), or judging a competitor's design (`competitor-ux-research`).

## 0. Read existing context

Index first, then only what's needed: the problem and persona, Assumed DLs and open questions, `research/README.md`, and the glossary. Pick the questions public posts could help with.

## 1. Plan the scan

In one AskUserQuestion round, confirm:
- **1–3 questions**, each linked to an `OQ`, an Assumed `DL` or a risky guess
- **who counts:** the persona, and how you'd recognise them from a post
- **languages, countries and how far back** (default: the last 2 years)

Then list **sources** and **search words** in chat:
- Mix at least 3 kinds: reviews, forums, videos, blogs, comments. One kind gives one type of person.
- Search for the situation, not the product: "marking took all Sunday" finds more than "assessment tool".
- **Search for the opposite too** ("actually fine", "stopped worrying about"), or you'll only find complaints.

## 2. Stay within the rules

- **Public pages only.** No logins, private groups, fake accounts, bulk scraping or ways around a block. If a site refuses, note it and move on.
- **Protect the people.** Never record usernames, real names, photos, workplaces or profile links. People are `M1`, `M2`…
- **Exact quotes can be searched and lead back to the person.** Keep quotes and page links only in the sheet, in the client's private storage. In the repo and any document others will see, **paraphrase** and name the kind of source ("a teacher forum, 2026").
- Skip posts by people who seem to be under 18, and anything about health, family or other private matters. If the persona is under 18, stop and ask the user about another method.
- Never post, reply or message anyone.

## 3. Collect

Up to **12 searches and 30 observations**, in the main session, no subagents. Stop early when new pages repeat what you have.

**Check who's speaking** before recording anything:

| Speaker | Use |
|---|---|
| Someone who seems to fit the persona | Yes |
| Someone unclear | Yes, marked `unclear` |
| Company, paid reviewer, influencer with a link to sell, or a post that reads as generated | No. Note it as marketing |

Open the page; a search snippet isn't a source. You can't watch a video: use its transcript or comments, or give the user the link and what to look for.

**Sheet** (Sheets type; fallback .xlsx), named `<Client> — Media Scan — <YYYY-MM-DD>`. The first five columns match `research-synthesis`, so keep their names and order:

| ID | Participant | Source | Observation (quote or behaviour) | Tag | Type | Speaker | Date | Link |
|---|---|---|---|---|---|---|---|---|
| M1-01 | M1 | Forum | | OQ-nn | Said / Did / Note-taker's read | fits / unclear | | |

- **Did** only when the post or video shows it. "I always…" is **Said**.
- Several posts by one person share one `M` number. Likes and replies aren't extra people.
- Keep enough context that the quote can't be misread.
- **Nothing found is a result.** Record the searches that gave nothing.

## 4. Deliver and hand over

Show a short summary in chat: top 3 surprises, useful words people use, what goes against our assumptions, and what we couldn't find.

Don't write to the client repo yourself. Hand the orchestrator (or the user) a package with:
- **Sheet link** for `ENGAGEMENT.md`, and who can see it.
- **Scan notes:** questions, sources, search words, dates, number of people, and who's missing.
- **Draft OQs** (`OQ-new-n`), and **words and topics for `interview-prep`**.
- **Next step:** `research-synthesis` turns the sheet into findings. From a scan alone they're **low** confidence, or **medium** when several unconnected people in different kinds of source say the same. Never high.

A scan can raise doubt about a DL. It can't confirm one.

**Partial reruns:** a new question or source continues the `M` numbering in the same sheet.

## 5. Final check

- Every observation comes from a page that was opened.
- No usernames, names or workplaces anywhere, and no exact quotes or post links outside the sheet.
- Marketing is left out, and unclear speakers are marked.
- People are counted, not posts, and nothing claims "most users".
- The search looked for the opposite view, and gaps are listed.

---
Parts of this skill are adapted in our own words from the *Samsung Design Thinking Playbook* v2.0 (2021): Media Scan and Inspiration Note.
