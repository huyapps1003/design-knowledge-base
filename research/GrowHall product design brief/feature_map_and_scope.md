# GrowHall Feature Map and Product Scope

## GrowHall confirmed features

### Takeaway
School-licensed IBDP content platform: 24-subject digital textbooks, videos, question bank, mock exams, contextual AI assistant. Teacher workflow and admin via deep Toddle integration.

### Cited Findings

**Content layer:**
- 28 digital textbooks across 24 IB subjects (all six groups + TOK) — [GrowHall](https://www.growhall.com/)
- 1,300+ curriculum-aligned videos — [GrowHall](https://www.growhall.com/)
- 22,500+ exam-style questions, 130+ mock exams — [GrowHall](https://www.growhall.com/)
- Content by 30+ IB teachers/examiners from 15 countries — [GrowHall](https://www.growhall.com/)

**AI layer:**
- In-textbook AI assistant: contextual to current page — [GrowHall](https://www.growhall.com/)
- Toddle AI Tutors: teacher-configurable for exam practice/revision/feedback — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Toddle IB Individual Oral Coach: simulates examiner feedback against criteria — [Toddle IO Coach](https://www.toddleapp.com/?p=24673)

**Integrations:** Toddle SSO, rostering, grade passback, task assignment; works standalone; pricing identical with or without Toddle — [GrowHall](https://www.growhall.com/); [GrowHall Pricing](https://www.growhall.com/pricing/)

**Admin:** Per-DP-student licensing (€25/subject → €50/group → €120/all), 5% annual cap, 30-day pilot, onboarding included — [GrowHall Pricing](https://www.growhall.com/pricing/)

### Inferences
- In-textbook AI likely constrained RAG (current textbook context), not general-purpose LLM
- Standalone GrowHall likely has simpler teacher dashboard than Toddle-integrated version
- 130+ mocks implies whole-paper practice; on-screen lockdown delivery unconfirmed

### Gaps
- Standalone teacher dashboard undocumented; coordinator views not found
- Student progress tracking UI unconfirmed
- AI safety filters, audit logs, usage caps not found

---

## Competitor gap analysis

### Takeaway
Three critical gap clusters: (1) LMS integrations beyond Toddle (Kognity = 50+ LMS; GrowHall = 1); (2) on-screen secure exam delivery (AssessPrep's core); (3) AI coursework grading (RevisionDojo's differentiator).

| Gap | Detail | Source |
|---|---|---|
| LMS breadth | Kognity: 50+ LMS via Edlink. GrowHall: Toddle only | [Kognity integrations](https://kognity.com/products/integrations/) |
| Secure exam delivery | AssessPrep: lockdown browser, proctoring, anonymized grading, 20 Q types, Wiris math. GrowHall: none | [AssessPrep IB DP](https://www.assessprep.com/solutions/ib-dp) |
| Coordinator analytics | AssessPrep: criterion-based. Kognity: cross-dept. ManageBac: IA/EE/CORE. RevisionDojo: cross-subject. GrowHall: relies on Toddle | [ManageBac eCoursework](https://help.managebac.com/hc/en-us/articles/58325028625049) |
| AI coursework grader | RevisionDojo Jojo AI: IA/EE/TOK at SL+HL. GrowHall: none | [RevisionDojo Coursework Grader](https://www.revisiondojo.com/features/coursework-grader) |
| Gamification + spaced repetition | RevisionDojo: streaks, badges, flashcards. GrowHall: none | [RevisionDojo](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning) |
| Predicted papers | RevisionDojo + Revision Village. GrowHall: unconfirmed | [RevisionDojo features](https://www.revisiondojo.com/features) |
| Study planner | RevisionDojo confirmed. GrowHall: none | [RevisionDojo features](https://www.revisiondojo.com/features) |
| Mobile app | RevisionDojo iOS. GrowHall: web-only | [App Store](https://apps.apple.com/us/app/revisiondojo/id6755540324) |
| ManageBac integration | AssessPrep + Kognity native. GrowHall: none | [ManageBac blog](https://www.managebac.com/blog/announcing-integration-assessprep-eassessment-preparation) |
| Smart answer marking | Save My Exams Smart Mark. GrowHall: unconfirmed | [SME vs RevisionDojo](https://www.savemyexams.com/learning-hub/sme-articles/save-my-exams-vs-revision-dojo/) |

### Inferences
- Toddle-only integration = biggest structural gap for institutional sales (ManageBac schools blocked)
- AI coursework grader = strongest student-facing gap (IA/EE/TOK universally high-anxiety)
- No on-screen exam delivery = medium-term risk as IBO digital exams roll out (pilots May 2026)

### Gaps
- GrowHall plans to expand LMS coverage unknown
- Standalone vs. Toddle-integrated feature parity undocumented

---

## Missing features ranked by persona

### Takeaway
Coordinator: LMS integrations + cohort analytics. Teacher: editable assessment builder. Student: AI coursework grader. Each maps to a confirmed competitor capability.

### Coordinator

| Priority | Gap | Competitor |
|---|---|---|
| Critical | LMS integrations beyond Toddle (ManageBac = majority IB schools) | Kognity (50+ LMS) |
| Critical | Cross-subject cohort analytics dashboard | ManageBac; Kognity |
| High | IB deadline tracking + IA/EE/CORE submission management | ManageBac |
| Medium↑ | Digital exam delivery readiness (IBO pilots May 2026) | AssessPrep |
| Medium | Year-on-year cohort comparison | Kognity |

### Teacher

| Priority | Gap | Competitor |
|---|---|---|
| Critical | Editable assessment creation (top Kognity complaint: can't edit) | Whitespace |
| High | Criterion-based marking / rubric grader | AssessPrep; RevisionDojo |
| High | Performance heatmaps by topic | Kognity |
| Medium | AI Tutor builder without Toddle dependency | Toddle |
| Medium | Student engagement tracking (time-on-task, attempts) | Kognity |

### Student

| Priority | Gap | Competitor |
|---|---|---|
| Critical | AI coursework grader (IA/EE/TOK) | RevisionDojo (Jojo AI) |
| High | Predicted papers (per exam session) | RevisionDojo; Revision Village |
| High | Spaced repetition flashcards | RevisionDojo |
| High | Study planner | RevisionDojo |
| Medium | Timed exam builder (custom) | RevisionDojo |
| Medium | Gamification (streaks, badges, leaderboards) | RevisionDojo |
| Medium | Mobile app (iOS/Android) | RevisionDojo |

### Inferences
- Coordinator LMS gap = most commercially consequential (ManageBac schools blocked)
- Teacher assessment editor = whitespace opportunity (Kognity can't either)
- Student coursework grader = clearest AI product opportunity

### Gaps
- Whether Toddle coordinator dashboard covers IB deadline/IA/EE/CORE tracking unconfirmed
- GrowHall feature roadmap unknown publicly

---

## Table-stakes vs. differentiating features

### Takeaway
Table-stakes: IB-aligned content, exam practice, auto-marking, LMS workflow, SSO/rostering, progress tracking, free trial. Differentiators in 2025–2026: AI coursework grading, secure exam delivery, gamification, deep analytics. AI assistants collapsing from differentiator to table-stakes.

### Table stakes (2+ leading platforms)
- IB-aligned digital textbooks across all 6 groups — Kognity, GrowHall, Pamoja
- Exam-style Qs with auto-marking — Kognity (10k+), GrowHall (22.5k+), RevisionDojo (35k+), AssessPrep (40k+)
- Mock exams (whole papers) — GrowHall, RevisionDojo, Revision Village
- Teacher assignment workflow + grade passback — GrowHall (Toddle), Kognity (Edlink)
- School rostering + SSO — GrowHall, Kognity, AssessPrep
- Class + student progress tracking — Kognity, RevisionDojo
- Free trial/pilot — GrowHall (30-day), RevisionDojo (free tier), AssessPrep

### AI becoming table stakes (2+ platforms, still differentiating)
- In-context AI assistant — GrowHall, RevisionDojo (Jojo), Kognity (AI Buddy)
- AI answer marking — Save My Exams (Smart Mark), AssessPrep, Kognity
- IBO expects "some AI" — [IBO Digital Blueprint](https://ibo.org/digital-blueprint/)

### Differentiating (1 platform or narrow lead)
- AI coursework grader (IA/EE/TOK) — RevisionDojo only ★
- Secure exam delivery (lockdown) — AssessPrep only ★
- Teacher AI Tutor builder — Toddle only ★
- 50+ LMS via Edlink — Kognity only ★
- Gamification (streaks, spaced repetition) — RevisionDojo primary ★
- Predicted papers — RevisionDojo, Revision Village
- Coordinator cross-subject analytics + IB deadline management — ManageBac primary
- Editable assessment creation — gap across Kognity AND GrowHall (whitespace) ★
- Deep Toddle workflow integration — GrowHall unique ★
- Published pricing with 5% cap — GrowHall unique ★

### Inferences
- AI differentiation window collapsing — depth (coursework grading accuracy, subject-specific tutoring) becomes the differentiator, not presence
- GrowHall's most defensible moat = Toddle integration (1,500+ IBDP schools)
- IBO digital exam rollout makes secure delivery a future table-stakes feature

---

## MVP scope

### Takeaway
Anchor on three strengths (content depth, Toddle integration, transparent pricing). Close two blocking gaps (ManageBac integration, coordinator analytics). Ship one AI differentiator (coursework grader).

### Context
- GrowHall already has the content asset (28 textbooks, 1,300+ videos, 22,500+ Qs, 130+ mocks) — surface well, not rebuild
- School growth ~175/year (3%) — fast-follower strategy viable — [IBO 2025](https://ibo.org/news/news-about-the-ib/the-ib-releases-its-2025-annual-impact-report/)
- Typical school stack: ManageBac (admin) + Kognity (content) + AssessPrep (exams) — GrowHall needs compelling swap reason
- Faria (ManageBac + AssessPrep + Pamoja) building vertically integrated IB stack — main platform-to-beat

### Tier 1 — Must-have at launch
- Digital textbooks (28) + inline AI assistant
- Video library (1,300+) + question bank (22,500+) + mock exams (130+)
- Toddle SSO, rostering, grade passback, task assignment
- School admin: cohort management, subject/tier access, 30-day pilot
- Student progress tracking by topic (Kognity benchmark)
- Class-level teacher dashboard: completion, attempts, performance by topic

### Tier 2 — 6–12 months (closes blocking gaps)
- ManageBac integration: rostering + SSO + grade passback
- Coordinator dashboard: cross-subject cohort progress, IB-deadline-aware view
- AI coursework grader (IA/EE/TOK): rubric-mapped AI feedback on drafts
- Spaced repetition flashcards: auto-generated + student-created
- Teacher assessment editor: modify/remix GrowHall questions (Kognity whitespace)
- Canvas + Google Classroom integration

### Tier 3 — 12–24 months
- Secure on-screen mock delivery (lockdown browser)
- Gamification: streaks, badges, optional leaderboards
- Student study planner with IB deadline integration
- Mobile app (iOS/Android)
- Criterion-based rubric marker for teacher-graded work
- School-to-school benchmarking

### JTBD alignment

| Persona | JTBD | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|---|
| Coordinator | Prove DP learning + prepare cohort without spreadsheets | Rostering + grade passback | Dashboard, ManageBac | Benchmarking |
| Teacher | Assign practice + see struggles + give feedback efficiently | Assignments + class dashboard | Assessment editor, heatmaps | Rubric marker |
| Student | Study efficiently + get feedback + feel exam-ready | Textbook + Qs + mocks + AI | Coursework grader + flashcards | Gamification + planner |

### Inferences
- Highest-ROI design: AI coursework grader (creates reason for RevisionDojo students to add GrowHall)
- Highest-ROI sales: ManageBac integration (removes adoption friction for majority of IB schools)
- Editable assessment builder = whitespace (Kognity can't, most cited teacher complaint)

### Gaps
- % of GrowHall customers on ManageBac unknown
- Willingness-to-pay for AI coursework grading within school license vs. consumer sub unknown
- IBO alignment risks for AI coursework grader not addressed publicly

---

## Complete Feature Inventory

Status: ✅ Confirmed | 🔶 Inferred/likely | ❌ Gap | ★ Differentiating

### Content

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Digital textbooks (24 subjects) | ✅ | Kognity (20+); Pamoja |
| Curriculum-aligned videos | ✅ (1,300+) | Kognity; RevisionDojo (Pro) |
| Exam-style Q bank (auto-marked) | ✅ (22,500+) | Kognity (10k+); RevisionDojo (35k+); AssessPrep (40k+) |
| Mock exams (whole papers) | ✅ (130+) | RevisionDojo; Revision Village |
| Predicted papers | ❌ | RevisionDojo; Revision Village ★ |
| Coursework exemplars (IA/EE/TOK) | ❌ | RevisionDojo (Pro) ★ |
| Flashcard decks | ❌ | RevisionDojo |
| Notes / study guides | 🔶 Textbooks serve this | RevisionDojo; Save My Exams |

### AI

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| In-textbook AI assistant (contextual) | ✅ | Kognity (AI Buddy) |
| Teacher-configurable AI Tutor builder | 🔶 Via Toddle only | Toddle ★ |
| IB Individual Oral Coach | 🔶 Via Toddle only | Toddle ★ |
| AI coursework grader (IA/EE/TOK) | ❌ | RevisionDojo (Jojo AI) ★ |
| AI diagram grading | ❌ | RevisionDojo ★ |
| AI-generated flashcards | ❌ | RevisionDojo |
| AI mark scheme explanation | 🔶 Likely via assistant | Save My Exams (Smart Mark) |
| AI question generation | ❌ | AssessPrep ★ |
| AI-supported scoring | ❌ | Kognity; AssessPrep |
| PDF-to-notes conversion | ❌ | RevisionDojo ★ |
| Spaced repetition (adaptive) | ❌ | RevisionDojo |

### Assessment & Practice

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Auto-graded Qs with feedback | ✅ | Kognity; RevisionDojo; AssessPrep |
| Timed exam builder | 🔶 Mocks likely timed | RevisionDojo |
| Secure exam delivery (lockdown) | ❌ | AssessPrep ★ |
| Remote proctoring | ❌ | AssessPrep ★ |
| Criterion-based marking | ❌ | AssessPrep; RevisionDojo ★ |
| Anonymized grading | ❌ | AssessPrep ★ |
| Editable/customizable assessments | ❌ | Kognity gap too — whitespace |
| Audio feedback on submissions | ❌ | AssessPrep |

### Teacher Tools

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Task/assignment creation | ✅ Via Toddle | Kognity; Toddle |
| Grade passback to LMS | ✅ (Toddle) | Kognity (50+ LMS) |
| Class progress dashboard | 🔶 Via Toddle | Kognity |
| Performance heatmaps by topic | ❌ | Kognity ★ |
| Per-student time-on-task tracking | ❌ | Kognity |
| Assessment editor (modify/remix) | ❌ | Whitespace ★ |
| Teacher AI Tutor builder | 🔶 Via Toddle | Toddle ★ |

### Coordinator / Admin Tools

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| School setup and cohort rostering | ✅ | ManageBac; Kognity |
| Subject/tier access management | ✅ | Kognity |
| Cross-subject cohort analytics | ❌ | ManageBac; Kognity ★ |
| IB deadline tracking | ❌ | ManageBac ★ |
| IA/EE/CORE submission management | ❌ | ManageBac ★ |
| Year-on-year cohort comparison | ❌ | Kognity ★ |
| Parent progress reporting | ❌ | ManageBac |
| Published pricing + 5% cap | ✅ Unique ★ | GrowHall only |

### Integrations

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Toddle SSO + rostering + grade passback | ✅ | GrowHall unique depth |
| ManageBac integration | ❌ | Kognity; AssessPrep ★ |
| Canvas integration | ❌ | Kognity |
| Google Classroom integration | ❌ | Kognity |
| Schoology / Teams / ClassLink / Clever | ❌ | Kognity |
| 50+ LMS via Edlink | ❌ | Kognity ★ |

### Student Experience

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Subject progress tracking | 🔶 Inferred | Kognity; RevisionDojo |
| Weak-topic diagnosis | 🔶 Inferred via AI | RevisionDojo |
| Study planner | ❌ | RevisionDojo |
| Gamification (streaks, badges) | ❌ | RevisionDojo |
| Pomodoro timer | ❌ | RevisionDojo |
| Social study groups | ❌ | RevisionDojo |
| Mobile app (iOS/Android) | ❌ | RevisionDojo (iOS) |
| Offline access | ❌ | — |
