---
type: research
title: GrowHall competitor research — IB Diploma Programme content platforms
date: 2026-12-12
client: growhall
industry: [education]
method: desk-research
participants: n/a
tags: [competitor-analysis, edtech, ibdp, navigation, pricing, onboarding, dashboards]
confidence: medium
status: draft
source: public web, vendor sites, third-party review aggregators
related: []
---

# GrowHall competitor research — IB Diploma Programme content platforms

## Question
What is GrowHall's product architecture, and how does it compare to the main competitors in the IB Diploma Programme (IBDP) digital content and study-platform market?

## Who and how
Desk research. No primary participants. Sources: growhall.com, toddleapp.com, kognity.com, revisiondojo.com, assessprep.com, sortmyprep.com, independent review aggregators (Capterra, EdTech Impact), and comparison articles. All vendor claims are self-reported.

---

## GrowHall — product architecture

**What it is:** A school-licensed IBDP content platform, formerly EdQwest. Acquired by Toddle (now a wholly owned module within the Toddle ecosystem).

**Core content pillars:**
- 28 digital textbooks across all six IBDP subject groups + Theory of Knowledge
- 1,300+ curriculum-aligned videos
- 22,500+ exam-style questions
- 130+ mock exams

**Subject coverage:** 24+ IBDP subjects. Nine subjects were added post-launch Demo Day.

**AI layer:** AI-powered learning features (specifics not fully public). Toddle's platform (which GrowHall is embedded in) has an AI tutor for students and an AI assistant for teachers; together these have assisted 300,000+ progress report comments.

**Integration depth (Toddle):** When schools use both products, the integration provides:
- Rostering / SSO
- Task assignment from GrowHall content inside Toddle
- Grade passback
- Assessment analytics

GrowHall also sells standalone (without Toddle). Toddle sells standalone (without GrowHall). The integration is included at every tier at no extra cost.

**Pricing model:**
| Tier | Price |
|---|---|
| Per subject | €25 / DP student / subject / year |
| Per subject group | €50 / DP student / group / year |
| Whole school (all 24 subjects) | €120 / DP student / year |

Annual price increase capped at 5%. 30-day free pilot (full access, all subjects).

**Distribution / GTM:** Primarily sold to IB schools through the Toddle network (1,500+ IB schools). The Toddle platform functions as both a channel and a moat.

---

## Key insights — competitive landscape

1. **Kognity is the closest structural competitor** — it is also a school-licensed IB digital textbook platform, calls itself "the IB's only digital-only publishing partner," and covers similar subjects with interactive content + analytics. Pricing is quote-based (per student per year, teacher access free). Feature set includes 10,000+ exam-style questions, auto-graded assignments, and class analytics. Claims 1 in 3 IB schools. Key gap vs. GrowHall: does not deliver or mark digital IB mock exams.

2. **RevisionDojo targets students directly (B2C), not schools (B2B)** — combines notes, question bank, mock exams, AI feedback, and coursework support (IA, EE, TOK). 3,000+ syllabus-mapped chapters (self-reported). AI-first positioning. Freemium entry. Its comparison page positions it directly against Kognity and Revision Village. This is the main student-side threat to GrowHall engagement.

3. **Revision Village is the established math-specialist** — strong question bank for Math AA/AI, worked solutions, high brand recognition among students. Significantly more expensive than Dojo. Not a whole-curriculum play.

4. **AssessPrep targets schools with mock exam delivery** — 800+ IB schools (self-reported). Differentiates on digital mock infrastructure, coordinator analytics, and internal assessment tooling. Complements rather than competes with content platforms; it fills the gap Kognity explicitly leaves.

5. **Save My Exams (IB) is the low-friction free tier** — concise notes and topic practice, primarily free or low-cost. Establishes student habits early but lacks depth and school-side analytics.

6. **Toddle itself is both moat and dependency** — GrowHall embedded in Toddle makes switching harder for schools already on the Toddle LMS. But it also means GrowHall's standalone story weakens as Toddle deepens the bundle.

---

## Competitor matrix

| Product | Target buyer | Pricing model | Content depth | AI features | School analytics | Mock exams | Distribution |
|---|---|---|---|---|---|---|---|
| **GrowHall** | Schools | Per student / year (tiered) | High (28 books, 22.5k Qs) | Yes (via Toddle AI) | Via Toddle | Yes (130+) | Toddle network |
| **Kognity** | Schools | Per student / year (quote) | High (10k+ Qs) | Partial | Yes | No | Direct |
| **RevisionDojo** | Students | Freemium / subscription | High (3k+ chapters) | Yes (AI-first) | No | Yes | Direct / SEO |
| **Revision Village** | Students | Subscription | Math-only | Partial | No | Partial | Direct |
| **AssessPrep** | Schools | Per school (quote) | Thin | Partial | Yes (coordinator) | Yes | Direct |
| **Save My Exams** | Students | Freemium | Medium | Partial | No | No | SEO |

---

## Surprises

- GrowHall is not an employee development tool (early assumption from name). It is squarely edtech for IB schools, not corporate L&D.
- The Toddle acquisition creates a bundled LMS+content product that has no direct equivalent among competitors — closest analog in K–12 edtech would be something like Schoology + a textbook publisher in one SKU.
- No competitor has both deep content depth AND digital mock delivery AND school-side analytics in a single product. That gap is a design opportunity: whoever closes it first wins the administrator/coordinator persona.

---

## What we did with it
TBD — pending project brief. This note feeds into any design work for GrowHall or competing IBDP products.

## Reusable for other projects?
- The school-licensed vs. student-direct pricing split maps to any edtech vertical (the two buyer personas have fundamentally different needs and UX entry points).
- The "bundle moat" pattern (platform + content = switching cost) is common in edtech and relevant to SaaS design decisions generally.
- The coordinator/analytics persona is consistently underserved across this competitive set — likely holds in adjacent verticals like test-prep and corporate L&D.
