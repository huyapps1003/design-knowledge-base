# UI/UX Patterns and Design Benchmarks for GrowHall

## Q1: Content Reading Patterns

### Takeaway
Strongest digital textbooks: constrained column (~700px), persistent annotation tools, embedded media. Digital reading increases skimming — layout must counter it.

### Cited Findings

| Pattern | Detail | Source |
|---|---|---|
| Annotation | Highlights saved to sidebar, editable/deletable | [Coursera](https://blog.coursera.org/ready-for-retention-presenting-a-unified-note-taking-experience/) |
| Annotation | Inline annotations + dedicated Notes page linking back | [Open edX](https://docs.openedx.org/en/ulmo/learners/SFD_notes.html) |
| Annotation | Annotation sidebar must not obscure primary text | [MIT](https://cms.mit.edu/annotation-studio-whitepaper) |
| Skimming risk | Digital resources → more skimming vs. print | [Vermont State CTLI](https://ctli.vermontstate.edu/9qk4) |
| Accessibility | Reading assistance, TTS, translation alongside content | [Kognity](https://kognity.com/kognity-for-ib-diploma-programme-online-platform) |

### Inferences
- Max ~700px / 65–75 chars/line; side whitespace = annotation gutter
- Persistent highlight/note toolbar = table stakes; differentiation = how notes surface later (review mode/summary)
- Section-level progress anchors (mini TOC / sticky header) counter skimming

---

## Q2: Assessment Interface Patterns

### Takeaway
Best-practice: one Q at a time, model-answer feedback + distractor-specific explanations immediately after each response.

### Cited Findings

| Pattern | Detail | Source |
|---|---|---|
| Q format | One Q at a time, can't return; MCQ, multi-select, drop-down, math expression | [Khan Academy](https://support.khanacademy.org/hc/en-us/articles/48034028290573) |
| Feedback | Corrective feedback per wrong answer is research-backed | [Raspberry Pi](https://www.raspberrypi.org/blog/better-online-multiple-choice-questions-education-edtech/) |
| Distractors | Each distractor should have its own explanation | [JCU](https://www.jcu.edu.au/edqs/tel-design/assessment-and-feedback/multiple-choice-questions) |
| Q types | AssessPrep: 20 interactive types including Wiris math editor | [AssessPrep](https://www.assessprep.com/plans) |
| Digital exams | IBO pilots May 2026, full rollout 2030s | [IBO](https://ibo.org/programmes/diploma-programme/assessment-and-exams/digital-examinations-for-the-dp-and-cp/) |

### Inferences
- Table stakes: single-Q + progress indicator + immediate feedback + model answers
- Differentiator: distractor-specific explanations addressing common IB misconceptions by subject
- Academic integrity guardrails (copy-paste restriction, timing indicators) = baseline IB school expectations

---

## Q3: Progress Visualization

### Takeaway
Progress visualization increases motivation but doesn't itself improve learning. IB context: frame around mastery per topic/criterion, not raw completion %.

### Cited Findings

| Finding | Source |
|---|---|
| Progress bars = core gamification strategy | [AMCIS 2025](https://aisel.aisnet.org/amcis2025/sig_game/sig_game/5) |
| Gamified feedback enhanced motivation but didn't improve outcomes | [Utrecht 2025](https://research-portal.uu.nl/ws/portalfiles/portal/277804433/1-s2.0-S0747563225003097-main.pdf) |
| Older students prefer long-term cumulative progress viz | [UCLan](https://clok.uclan.ac.uk/53308/8/53308%20Xu%20%26%20Read%20VOR.pdf) |
| Duolingo streaks: core retention, but gamification built for retention not difficulty | [Blake Crosley](https://blakecrosley.com/guides/design/duolingo) |

### Inferences
- Topic mastery bars > completion rings for IB (mirror criterion-based marking)
- Streaks: engagement benefit but risk punishing during exams; "streak shield" likely necessary
- Differentiator: mastery progression (Familiar → Practiced → Mastered) linked to assessment performance

---

## Q4: Teacher Dashboard Patterns

### Takeaway
Biggest barrier: gap between data shown and actionable next steps. Best dashboards surface direct action prompts, not charts requiring interpretation.

### Cited Findings

| Finding | Source |
|---|---|
| Teachers struggle to interpret dashboard data into next-step guidance | [Iowa State](https://par.nsf.gov/servlets/purl/10356601) |
| Most teachers accessed analytics tools for very short time only | [Canvas study](https://ceur-ws.org/Vol-4343/paper4_lena.pdf) |
| Use simplest chart forms; teachers' chart-reading ability rarely examined | [Springer](https://link.springer.com/article/10.1186/s41239-021-00313-7) |
| Alert fatigue from non-prioritized alerts = failure mode | [NN/g](https://www.nngroup.com/topic/data/) |

### Inferences
- Table stakes: class completion rates, assignment scores, Q-level error rates
- Differentiator: "Who needs help now?" — flag 2–3 at-risk students per topic + one-click action
- Layout: summary card → drill-down by topic/student → action triggers

---

## Q5: Typography, Spacing, and Color

### Takeaway
WCAG AA: 4.5:1 body, 3:1 large text. Key readability: line length ~65–75 chars, line height ~1.5–1.6.

### Cited Findings

| Spec | Detail | Source |
|---|---|---|
| Contrast | 4.5:1 normal, 3:1 large (18pt/24px or 14pt bold) | [W3C WCAG 2.1](https://www.w3.org/TR/wcag21/) |
| Typography | Serif vs. sans not significant (42-study review) | [Visible Language 2025](https://journals.uc.edu/index.php/vl/article/download/8855/7099/13208) |
| Line length | 65–75 chars/line; 45–75 on narrow mobile | [UMN](https://accessibility.umn.edu/creating-accessible-content/create-accessible-documents-messages/text) |
| Color | Never color alone — supplement with text/icons (WCAG 1.4.1) | [Auburn](https://auburn.edu/administration/oacp/digital-accessibility/colorcontrast.php) |
| Math | KaTeX faster (~85% LaTeX); MathJax broader (~99%); server-side MathML = perf + a11y | [gauravtiwari.org](https://gauravtiwari.org/course/latex-for-students/math-on-the-web/katex-mathjax) |

### Inferences
- Math: server-side KaTeX pre-rendering + MathML fallback for IB science/math
- Color system: max 5–6 semantic colors; never color alone for correctness
- Type scale: body 16–18px (1rem), line height 1.5–1.6, max content width 680–720px
- Table stakes: dark mode, system font fallback stack, responsive column reflow

---

## Q6: AI Assistant Interaction Design

### Takeaway
Research converges on Socratic, hint-first design: side panel (not overlay), grounded in course materials, hints before answers, clear academic integrity guardrails.

### Cited Findings

| Finding | Source |
|---|---|
| Heavy student reliance on LLMs → hints instead of direct answers | [arxiv 2509.08862](https://arxiv.org/html/2509.08862v1) |
| Socratic questions rather than generated solutions | [arxiv 2604.11836](https://arxiv.org/html/2604.11836v1) |
| RAG-grounded responses reduce hallucination | [arxiv 2605.06963](https://arxiv.org/html/2605.06963v1) |
| Split-screen: learning-material + chatbot side by side | [arxiv 2603.07277](https://arxiv.org/pdf/2603.07277) |
| Academic integrity = core design tension, not secondary concern | [arxiv 2606.09845](https://arxiv.org/html/2606.09845v1) |

### Inferences
- Table stakes: persistent side panel (toggleable), context-aware initial prompt
- Differentiator: "hint-then-reveal" — Socratic hint first, answer only after student articulates understanding
- Teacher must be able to disable AI per assignment/topic (exam simulation mode)
- Transparency: AI response shows which textbook passage it draws from

---

## Q7: Mobile-Specific Patterns

### Takeaway
Tablets/laptops dominate for long-form content; phones for short-session, notification-driven interactions. Mobile-informed, not mobile-first.

### Cited Findings

| Finding | Source |
|---|---|
| Tablets used while sitting, further away; text/graphics need larger sizing | [ADL](https://adlnet.gov/projects/mobile-ux) |
| Design for interruptions and poor connectivity; always show completion + what's next | [Programming Insider](https://programminginsider.com/ux-ui-in-edtech-designing-mobile-first-curriculums-for-teen-learners/) |
| No horizontal scroll/pinch-to-zoom; cross-device continuity; no re-login | [D2L](https://www.d2l.com/the-best-mobile-learning-experience/) |

### Inferences
- Reading chapters + essays = laptop/tablet; full mobile reading is secondary
- Phone-first: push notifications, "what's due" dashboard, quick search, progress check
- Responsive: single column ≤480px; AI side panel → FAB + bottom sheet on mobile
- Offline chapter caching differentiator in SE Asia, Africa where connectivity unreliable
