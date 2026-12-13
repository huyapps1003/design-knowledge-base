# GrowHall Product Design Brief

## Summary
GrowHall: school-licensed IBDP content platform (24 subjects, 28 textbooks, 1,300+ videos, 22,500+ Qs, 130+ mocks) by 30+ IB examiners, acquired by Toddle (Sequoia-backed, 1,500+ IBDP schools) — [GrowHall](https://www.growhall.com/). Central design challenge: **collapse 3–5 disconnected school tools into one coherent experience** — coordinator oversees programme, teacher assigns and tracks without leaving content, student reads, practices, and identifies gaps. Must integrate deeply with Toddle AND work standalone. Competitive context: Kognity's institutional credibility, Faria's ManageBac+AssessPrep stack, RevisionDojo's AI-rich student experience (see [companion landscape](/reports/GrowHall%20IBDP%20competitor%20landscape.md)).

---

## Three personas

| Persona | Mental model | Core JTBD | Key context |
|---|---|---|---|
| **DP Coordinator** | Programme oversight, IB admin | "Prove DP learning is happening + prepare cohort without spreadsheets" | Purchase gatekeeper; manages IBIS, deadlines, exam registration; fragmented across ManageBac/spreadsheets/email — [ManageBac DP Datasheet](https://www.managebac.com/files/datasheet/DP_Datasheet.pdf) |
| **Subject Teacher** | Class-first ("who am I teaching?") | "Assign practice + see struggles + give feedback without building from scratch" | 53% consider marking frequency burdensome ([DfE](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/687056/Workload_challenge_research_projects_-_overall_summary.pdf)); IA/EE season spikes workload severely |
| **IB Student** | Subject-centric study + goal-centric practice | "Study efficiently + get feedback + walk into exams feeling prepared" | Deadline pressure across 6 subjects + Core; switches 5+ platforms/session; "know what I don't know" = most specific unmet need — [RevisionDojo ICP](https://llms.revisiondojo.com/ib-student-icp-solution-matrix) |

**Purchasing:** Teachers surface needs → Coordinator evaluates/pilots → Head of school approves budget. Free trial generating visible coordinator reporting value within first session = high-impact conversion lever — [eSchool News](https://www.eschoolnews.com/district-management/2016/02/19/5-ways-to-give-teachers-and-principals-more-say-in-ed-tech-buying/)

---

## Information architecture

### Content hierarchy
**Subject Group (6) → Subject (24) → SL/HL variant → Topic → Subtopic/Lesson → Practice Item**
- IB DP: 6 subject groups + Core (TOK, EE, CAS) — [IBO Curriculum](https://ibo.org/programmes/diploma-programme/curriculum/)
- 28 books for 24 subjects = ~4 subjects have separate SL/HL books; expose SL/HL at subject selection level
- Each Topic/Subtopic node = assignable unit (teacher assignment atomic unit) — [Kognity scheduling](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)

### Top-level sitemap by persona

**Coordinator:** Overview (health metrics, adoption) → Subjects (cross-subject coverage) → Teachers (access, activity) → Students (cross-subject progress) → Classes (roster config) → DP Calendar / Deadlines (IB-mandated + school-internal, coordinator-editable only) — benchmarked against [Kognity Admin](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard) + [ManageBac eCoursework](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)

**Teacher:** "My Classes" landing (class-first) → per-class: Content browser + Assignments panel + Student progress + Feedback interface — [Kognity Student Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf); [Toddle setup](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/understanding-the-course-based-setup-on-toddle-6)

**Student:** My Subjects (mastery indicators) + Continue Where You Left Off + Upcoming Deadlines + Quick Practice Entry — dual entry: subject-centric (textbook) and goal-centric (practice/mock) — [Kognity Student Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf); [Revision Village Help](https://help.revisionvillage.com/en/welcome-to-revision-village)

---

## Six core user flows

### Flow 1: School onboarding
Four stages: account provisioning → subject/cohort config → teacher invitation → student rostering. Two sub-personas within coordinator role: technical admin (IT/SSO) + DP Coordinator (subjects/calendar). Support: Toddle sync, manual CSV, and (Tier 2) ManageBac/LMS roster sync. Most common failure: student email/SSO mismatch — surface clear errors + manual override — [Summit K12](https://summitk12.zendesk.com/hc/en-us/articles/13804168958356)

### Flow 2: Teacher assignment creation
Content-first (browsing topic → sees questions → assigns in one click) + task-first (Assignments menu). Select content node(s) → configure type/due date/class → preview → publish or save as draft. Scheduled assignments let teachers plan entire unit at term start. Results in two modes: per-assignment + rolling class dashboard — [Kognity assignments](https://intercom.help/kognity/en/articles/3668774-how-do-i-create-and-send-a-question-assignment)

### Flow 3: Student study session
My Subjects → Subject (topics + mastery) → Topic (subtopics + lessons) → Lesson reader (textbook + AI) → End-of-lesson practice (3–5 Qs) → Mastery bar updates. "Next lesson" affordance reduces drop-off — [lazarev.agency LMS UX](https://www.lazarev.agency/articles/lms-ux). SL/HL = persistent, set at enrollment.

### Flow 4: Mock exam
Distinct UI state: exam timer, paper-style layout, no AI assistant, copy-paste restrictions, results mapped to IB mark-scheme criteria. Support both full-paper mocks and topic-specific timed sets — [RevisionDojo app guide](https://www.revisiondojo.com/blog/revisiondojo-app-ios-android-guide)

### Flow 5: Coordinator cohort monitoring
Single cross-subject view: usage by subject/class + performance by subject/topic + IA/EE/TOK/CAS submission progress. Benchmark: ManageBac eCoursework Dashboard (pending, submitted, overdue, coverage) — [ManageBac eCoursework](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard). Coordinator = sole user modifying programme dates.

### Flow 6: Deadline and notification system
Three layers: **(1)** Programme calendar (coordinator-managed, pre-populated May/Nov, coordinator-editable only) **(2)** Assignment deadlines (teacher-set, auto notifications, overdue view) **(3)** Exam countdowns (days-to-exam on student subject pages). Mobile push (3 days, 1 day) = table stakes. Coordinator manages DP1 + DP2 simultaneously — [RevisionDojo fall calendar](https://www.revisiondojo.com/blog/coordinators-set-up-realistic-fall-assessment-calendars)

---

## UI pattern benchmarks

### Textbook reading
- Constrained content column: max ~700px / 65–75 chars/line; side whitespace = annotation gutter
- Persistent highlight/note toolbar; differentiation = how notes surface later (review mode/summary panel) — [Coursera](https://blog.coursera.org/ready-for-retention-presenting-a-unified-note-taking-experience/); [Open edX](https://docs.openedx.org/en/ulmo/learners/SFD_notes.html)
- Digital reading increases skimming vs. print; section-level progress anchors counter this — [Frontiers in Education 2025](https://www.frontiersin.org/articles/10.3389/feduc.2025.1660133/full)
- Math: server-side KaTeX pre-rendering + MathML fallback — [gauravtiwari.org](https://gauravtiwari.org/course/latex-for-students/math-on-the-web/katex-mathjax)

### Assessment interface
- Single-question-at-a-time + progress indicator + immediate feedback + model answers
- Differentiator: distractor-specific explanations (why each wrong answer is wrong) — [JCU TEL](https://www.jcu.edu.au/edqs/tel-design/assessment-and-feedback/multiple-choice-questions)
- Complete standalone questions, concise, all options similar length — [Brock MCQ](https://brocku.ca/pedagogical-innovation/developing-more-meaningful-multiple-choice-questions-mcq/)
- Essay: text editor + word count + equation input + AI-assisted draft review (hints, not grades)

### Progress visualization
- Topic mastery bars > raw completion % (aligns with IB criterion-referenced grading)
- Completion rings for "study sessions this week" widget only, not chapter completion
- Mastery progression: **Familiar → Practiced → Mastered** per topic, linked to assessment performance
- Streaks carry engagement benefit but need "grace day" mechanic during exam periods — [DEV Community](https://dev.to/pocket_linguist/why-duolingos-gamification-works-and-when-it-doesnt-1d4)
- Gamified feedback enhanced motivation but not learning outcomes — [Utrecht 2025](https://research-portal.uu.nl/ws/portalfiles/portal/277804433/1-s2.0-S0747563225003097-main.pdf)

### Teacher dashboard
- Known failure mode: gap between data shown and actionable next steps — [Iowa State](https://par.nsf.gov/servlets/purl/10356601)
- Differentiator: "Who needs help now?" — flag 2–3 at-risk students/topic/week + one-click action
- Layout: summary overview card → drill-down by topic/student → action triggers
- Simplest chart forms; avoid alert fatigue — [NN/g](https://www.nngroup.com/topic/data/)

### AI assistant
- Persistent side panel (not overlay), grounded in course materials
- **Hint-then-reveal:** Socratic hint first, answer only after student articulates understanding — [arxiv 2509.08862](https://arxiv.org/html/2509.08862v1)
- Teacher must disable AI per assignment/topic (exam simulation mode)
- AI response shows source textbook passage — [arxiv 2605.06963](https://arxiv.org/html/2605.06963v1)

### Mobile
- Mobile-informed, not mobile-first: tablets/laptops for long-form; phones for notifications, "what's due", quick search
- Responsive: single column ≤480px; AI side panel → FAB + bottom sheet on mobile
- Offline chapter caching differentiator in SE Asia, Africa, Latin America — [World Bank](https://blogs.worldbank.org/en/jobs/how-provide-online-learning-and-skills-training-youth-low-bandwidth-areas)
- No horizontal scroll; cross-device continuity; no re-login — [D2L Brightspace](https://www.d2l.com/the-best-mobile-learning-experience/)

---

## Design specifications

### Typography

| Element | Size | Weight | Line height |
|---|---|---|---|
| Body text | 1rem (16–18px) | Regular (400) | 1.5–1.6 |
| Small / caption | 0.875rem | Regular (400) | 1.4 |
| H3 / section header | 1.25rem | Semibold (600) | 1.3 |
| H2 / page section | 1.5rem | Bold (700) | 1.25 |
| H1 / page title | 2rem | Bold (700) | 1.2 |
| Code / math | 0.9rem (monospace) | Regular (400) | 1.5 |

- Serif vs. sans-serif not a significant legibility factor (42-study review) — [Visible Language 2025](https://journals.uc.edu/index.php/vl/article/download/8855/7099/13208)
- Use relative units (rem, em); content adapts without horizontal scroll — [W3C WCAG 2.1](https://www.w3.org/TR/wcag21/)
- Max content width: 680–720px (~65–75 chars/line)

### Color system
- Max 5–6 semantic colors: primary, secondary, success/mastery, warning, error, neutral
- Never color alone for correctness — pair with icon + text label (WCAG 1.4.1) — [Auburn](https://auburn.edu/administration/oacp/digital-accessibility/colorcontrast.php)
- WCAG AA: 4.5:1 body text, 3:1 large text (18pt/24px or 14pt bold) — [W3C WCAG 2.1](https://www.w3.org/TR/wcag21/)
- Dark mode recommended (students studying at night); system font fallback stack

### Spacing and layout
- Content column: 680–720px max. Annotation gutter: remaining space, min 40px desktop
- Breakpoints: ≤480px (phone, single column), 481–1024px (tablet, constrained two-column), 1025px+ (desktop + sidebar)
- AI side panel: ~320–400px desktop; FAB + bottom sheet on mobile
- Assessment containers match content column width for visual consistency

### Component patterns
- **Mastery indicator:** horizontal bar segmented into Familiar / Practiced / Mastered (light→dark green)
- **Progress ring:** weekly study habit tracking only
- **Alert card:** "Who needs help" — student name, topic, metric, one-click action
- **Assignment card:** content title + type badge + due date + class tag + status pill
- **Deadline row:** date, title, type badge (IB/School/Assignment), days remaining + urgency color
- **AI chat bubble:** source citation pill linking to textbook section, visually distinct from content

---

## Competitive gap analysis by persona

### Coordinator gaps

| Priority | Gap | Who has it |
|---|---|---|
| Critical | LMS integrations beyond Toddle | Kognity (50+ LMS via Edlink) |
| Critical | Cross-subject cohort analytics | ManageBac; Kognity |
| High | IB deadline tracking + IA/EE/CORE submission management | ManageBac |
| Medium↑ | Digital exam delivery readiness | AssessPrep |

### Teacher gaps

| Priority | Gap | Who has it |
|---|---|---|
| Critical | Editable assessment creation | Whitespace (Kognity can't either) |
| High | Criterion-based marking / rubric grader | AssessPrep; RevisionDojo |
| High | Performance heatmaps by topic | Kognity |

### Student gaps

| Priority | Gap | Who has it |
|---|---|---|
| Critical | AI coursework grader (IA/EE/TOK) | RevisionDojo (Jojo AI) |
| High | Predicted papers, spaced repetition flashcards, study planner | RevisionDojo |
| Medium | Gamification, mobile app | RevisionDojo |

---

## Feature inventory

Status: ✅ Confirmed | 🔶 Inferred | ❌ Gap | ★ Differentiating

### Content & AI

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Digital textbooks (24 subjects) | ✅ | Kognity (20+); Pamoja |
| Videos (1,300+) | ✅ | Kognity; RevisionDojo (Pro) |
| Question bank (22,500+, auto-marked) | ✅ | Kognity (10k+); RevisionDojo (35k+); AssessPrep (40k+) |
| Mock exams (130+) | ✅ | RevisionDojo; Revision Village |
| In-textbook AI assistant | ✅ | Kognity (AI Buddy) |
| AI Tutor builder | 🔶 Via Toddle | Toddle ★ |
| Predicted papers | ❌ | RevisionDojo; Revision Village ★ |
| AI coursework grader | ❌ | RevisionDojo ★ |
| Spaced repetition | ❌ | RevisionDojo |

### Assessment, Teacher & Coordinator

| Feature | GrowHall | Competitor benchmark |
|---|---|---|
| Auto-graded questions | ✅ | All major platforms |
| Secure exam delivery (lockdown) | ❌ | AssessPrep ★ |
| Editable assessments | ❌ | Whitespace ★ |
| Toddle SSO + rostering + grade passback | ✅ Unique | GrowHall only |
| ManageBac integration | ❌ | Kognity; AssessPrep ★ |
| Cross-subject cohort analytics | ❌ | ManageBac; Kognity ★ |
| IB deadline tracking | ❌ | ManageBac ★ |
| Published pricing + 5% cap | ✅ Unique ★ | GrowHall only |

---

## Feature tiers

### Tier 1 — Design at launch (existing asset, properly surfaced)
Textbooks + AI assistant, videos, question bank + auto-marking, mock exams, Toddle integration (SSO/rostering/grade passback/assignments), school admin (cohort management, access control, pilot), student progress by topic, class-level teacher dashboard

### Tier 2 — Design within 6–12 months (closes blocking gaps)
ManageBac integration, coordinator dashboard, AI coursework grader (IA/EE/TOK), spaced repetition flashcards, teacher assessment editor, Canvas + Google Classroom integration

### Tier 3 — Design at 12–24 months (retention + future-proofing)
Secure mock exam delivery (lockdown), gamification (streaks, badges), student study planner, mobile app (iOS/Android), criterion-based rubric marker, school-to-school benchmarking

---

## Seven design principles

1. **School-first, student-loved.** Coordinator + teacher must see clear value in first session; student experience must be good enough for voluntary use outside assignments
2. **IB-native, not generic edtech.** Criterion-referenced grades, IB mark schemes, SL/HL distinction, TOK/EE/CAS as first-class entities, six subject groups as taxonomy
3. **Workflow collapser, not feature accumulator.** Replace 3–5 tools, not add features to a content library. Every feature = one fewer tab the teacher has open
4. **Actionable analytics over exhaustive data.** "3 students struggling with Thermodynamics — assign remedial?" not raw data charts — [Iowa State](https://par.nsf.gov/servlets/purl/10356601)
5. **Mastery over completion.** Progress = demonstrated understanding (assessment performance), not pages read or time spent
6. **Scaffolded AI, not answer machines.** Socratic hints before answers, source passages shown, teacher-controllable per assignment — [IBO AI Principles](https://ibo.org/news/news-about-the-ib/updated-ai-design-principles/)
7. **Equitable by default.** WCAG AA (4.5:1 body, 3:1 large text), responsive for Chromebook/iPad fleets, offline chapter caching for low-bandwidth regions, relative font units — [W3C WCAG 2.1](https://www.w3.org/TR/wcag21/)

---

## Open design challenges

- **Toddle integration boundary:** Which features live natively in GrowHall vs. delivered through Toddle? Must define standalone experience where Toddle features aren't available
- **SL/HL content architecture:** Enrollment-locked (simpler, prevents accidental HL exposure) vs. per-topic toggle (accommodates mid-year level changes)?
- **Mock exam delivery model:** Build toward lockdown (competing with AssessPrep) or position mocks as practice-only? IBO digital exam timeline puts a clock on this
- **AI coursework grader alignment:** IBO hasn't clarified whether AI-graded IA/EE/TOK feedback is acceptable within AI Design Principles; building a later-discouraged feature risks institutional credibility
- **Coordinator analytics scope:** Replicate ManageBac's IA/EE/CORE submission management (deep, complex) or limit to content-usage analytics?
- **Gamification calibration:** Streaks/badges risk feeling juvenile to 17-year-olds, but RevisionDojo's 650k+ users suggests these mechanics work at scale in this demographic

---

## Conclusion

GrowHall's design opportunity is not best textbook reader or best question bank — those are table stakes the existing content satisfies. The opportunity: **first IBDP platform collapsing coordinator's fragmented oversight, teacher's scattered workflow, and student's dispersed study tools into one product** that integrates natively with Toddle (and eventually ManageBac).

**Three priority design surfaces:** coordinator's cross-subject dashboard (sales conversion), teacher's content-to-assignment flow (adoption), student's read-practice-track loop (retention). Every other feature is a retention/expansion play that only matters if those three work.
