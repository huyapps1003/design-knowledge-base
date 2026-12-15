# Information Architecture and Core User Flows — GrowHall IBDP

## Top-level sections per persona

### Takeaway
Three personas need distinct entry points: coordinator = school overview + programme calendar; teacher = classes with content + results; student = subjects with study material + practice.

### Coordinator top-level
- Kognity Admin Dashboard: Overview, Schools, Teachers, Students, Classes — [Kognity Admin](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- ManageBac: Curriculum, Insights (eCoursework/reporting), Calendar (IB deadlines), Settings — [ManageBac DP](https://managebac.com/ib-diploma); [eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- ManageBac eCoursework: one roster view of IA/EA/CORE progress — pending, submitted, overdue, coverage — [eCoursework](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- RevisionDojo coordinator: single cross-subject view for cohort performance monitoring — [RevisionDojo coordinators](https://www.revisiondojo.com/blog/how-coordinators-can-use-revisiondojo-to-track-student-progress-across-subjects)

### Teacher top-level
- Kognity: personal dashboard → assigned classes → class view: Insights + Learning Material + Assignments — [Kognity Admin](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard); [Student Experience Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- RevisionDojo teacher: class progress, assignment results, curriculum coverage, strength/weakness — [RevisionDojo teacher dashboard](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)
- Toddle: Class (day-to-day teaching), Course (planning/grading/reporting), timetable — [Toddle course setup](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/understanding-the-course-based-setup-on-toddle-6)

### Student top-level
- Kognity: personal dashboard showing all subjects; strength bars per subtopic — [Student Experience Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Revision Village: subject → topic → sub-topic → question set; filters: type, paper, difficulty — [RV Help](https://help.revisionvillage.com/en/welcome-to-revision-village)
- RevisionDojo mobile: pick one subject + one topic → manageable question set (not full paper on small screen) — [RevisionDojo app guide](https://www.revisiondojo.com/blog/revisiondojo-app-ios-android-guide)

### Design recommendations
- Coordinator: 6 primary tabs — Overview, Subjects, Teachers, Students, Classes, **DP Calendar/Deadlines** (IB-specific addition to Kognity's model)
- Teacher: "My Classes" landing (class-first, not content-first), because teachers think "who am I teaching" not "what content"
- Student: dual entry — subject-centric (read textbook) AND goal-centric (practice, mock, flashcards)

---

## Content hierarchy

### Takeaway
Five natural levels: Subject Group (6) → Subject (24) → SL/HL variant → Topic → Subtopic/Lesson → Practice Item. Core (TOK/EE/CAS) = parallel top-level branch.

### Cited
- IB DP: 6 subject groups + Core (TOK/EE/CAS); 3 HL + 3 SL per student — [IBO Curriculum](https://ibo.org/programmes/diploma-programme/curriculum/)
- GrowHall: 24 subjects, 28 textbooks (28 > 24 → ~4 subjects have separate SL/HL books), 22,500+ Qs, 130+ mocks — [GrowHall](https://www.growhall.com/)
- Kognity: subject → textbook → topic → subtopic; mastery tracked at subtopic; assignments from any module — [Student Experience Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf); [Kognity scheduling](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)
- Revision Village: topic/sub-topic filters + question type + paper type + difficulty — [RV Help](https://help.revisionvillage.com/en/welcome-to-revision-village)

### Design recommendations
- Canonical tree: **Subject Group → Subject → SL/HL → Topic → Subtopic/Lesson → Practice Item**
- SL/HL distinction at subject selection level, not buried in metadata
- Core (TOK/EE/CAS): separate branch with its own assessment criteria and timelines
- Each Topic/Subtopic node = "assignable" atomic unit

---

## School onboarding flow

### Takeaway
Four-stage arc: account provisioning → subject/cohort config → teacher invitation → student rostering. Two sub-personas: technical admin (IT/SSO) and DP Coordinator (subjects/calendar).

### Cited
- Kognity class creation: School + Class name + Subject + End date — [Kognity admin](https://intercom.help/kognity/en/articles/3375599-how-to-add-students-and-classes-as-an-admin-teacher)
- Kognity rostering: manual CSV or Clever/Edlink automated sync; Admin Dashboard requires integration — [Kognity Admin Dashboard](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- GrowHall: Toddle sync for integrated schools; standalone needs own wizard; 30-day full-access pilot — [GrowHall](https://www.growhall.com/)
- Toddle: "Toddle Buddy" (former educator) guides school through migration — [Toddle FAQ](https://www.toddleapp.com/faqs/)

### Design recommendations
- Two sub-personas (IT admin + DPC) must complete tasks in either order, by different people
- Toddle schools: entry may be entirely within Toddle; standalone GrowHall: separate wizard
- Tier 2: ManageBac + broader LMS roster sync
- Surface clear error states + manual override for SSO mismatches

---

## Teacher assignment flow

### Takeaway
Most friction-free pattern: content-first (browsing textbook → see questions → assign in one click). Also offer task-first entry (Assignments menu). Scheduled assignments + draft state for unit planning.

### Cited
- Kognity: two entry points — Assignments menu (task-first) OR "Assign to students" beside each module (content-first) — [Kognity assignments](https://intercom.help/kognity/en/articles/3668774-how-do-i-create-and-send-a-question-assignment)
- Teachers can create custom questions in Kognity to supplement bank — [Kognity custom Qs](https://intercom.help/kognity/en/articles/3811287-creating-your-own-questions-ib-dp-igcse)
- Scheduled assignments (future due date) let teachers plan a full unit's assignments in one session — [Kognity scheduling](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)
- Kognity results: per-assignment view + always-on class dashboard — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- RevisionDojo cycle: set goal → assign targeted practice → review data → adjust teaching — [RevisionDojo teacher dashboard](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)

### Design recommendations
- Creation flow: select content node(s) → choose type (reading/question set/mock section) → configure due date + class → preview → publish or draft
- Results in two modes: (a) per-assignment (after submission) and (b) always-on class dashboard (rolling)
- Scheduled assignments and draft state reduce rework for term planning

---

## Student study flow

### Takeaway
Core arc: My Subjects → Subject (topics + mastery indicators) → Topic (subtopics + lessons) → Lesson reader (textbook + AI) → End-of-lesson practice → Mastery bar updates. Closed read→practice→track loop.

### Cited
- Kognity: student dashboard shows all subjects; strength bars per subtopic — [Student Experience Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- GrowHall: AI assistant on every textbook page, contextual to current page — [GrowHall](https://www.growhall.com/)
- Edmentum Exact Path: 5-question Progress Check per lesson before moving on — [Fierce Network](https://www.fierce-network.com/more-education-news/unpacking-edmentums-exact-path)
- "Next lesson" affordance returning to exact spot reduces drop-off on mobile — [lazarev.agency LMS UX](https://www.lazarev.agency/articles/lms-ux)
- RevisionDojo mobile: manageable question sets, not full papers on small screens — [RevisionDojo app](https://www.revisiondojo.com/blog/revisiondojo-app-ios-android-guide)

### Design recommendations
- Mock exam mode: distinct UI state — exam timer, paper-style layout, no AI, copy-paste restrictions
- SL/HL choice: persistent, set at enrollment, filters all content (not buried in settings)
- Mobile: collapsible nav, content-first scroll, persistent "continue" affordance, touch-friendly interactions

---

## Progress and analytics

### Takeaway
Three distinct scopes: class-level (teacher), cohort/school (coordinator), self-monitoring (student). No single platform provides all three in one interface — GrowHall's consolidation opportunity.

### Teacher scope (class-level)
- Kognity: real-time student progress, performance data, teaching impact — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- AssessPrep: criterion-based analytics tagged to IB standards — [Software Advice](https://www.softwareadvice.com/product/528622-AssessPrep)
- RevisionDojo teacher: curriculum coverage + strength/weakness alongside assignment results — [RevisionDojo dashboard](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)

### Coordinator scope (school-level)
- ManageBac eCoursework: subject-by-subject IA submission status, TOK/EE/CAS completion, overdue flags, coverage % — [eCoursework](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- Kognity Admin: cross-school activity, staff access, configuration status — [Kognity Admin](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)

### Student scope (self-monitoring)
- Kognity: strength bars per subtopic — visual mastery without raw score interpretation — [Student Experience Guide](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)

### Design recommendations
- Coordinator dashboard minimum: (a) usage rate by subject/class, (b) performance by subject/topic, (c) IA/EE/TOK/CAS submission progress
- Teacher: auto-generate "who needs help" flag — shortlist of at-risk students per topic with one-click action
- Student: qualitative language ("strong," "needs practice") rather than raw percentages

---

## Notification and deadline systems

### Takeaway
IB has a dense, non-negotiable assessment calendar. Schools set internal deadlines ahead of IB deadlines. GrowHall needs three notification layers.

### Cited
- Many "IB deadlines" are actually school-internal; IB sets exam schedules, schools manage calendar — [RevisionDojo TOK/EE deadlines](https://www.revisiondojo.com/blog/managing-tok-ee-deadlines-across-ib-cohorts)
- Coordinator manages DP1 and DP2 cohorts simultaneously, different deadlines per session — [RevisionDojo fall calendar](https://www.revisiondojo.com/blog/coordinators-set-up-realistic-fall-assessment-calendars)
- Example: TOK essay early Feb; EE viva Feb; IA marks + predicted grades via IBIS late March — [Białystok calendar](https://zso2bialystok.pl/images/artykuły/2025-2026/IB/Internal_IB_DP_Calendar_2024-2026_eng.pdf)
- ManageBac: coordinators add year-group/IB deadlines visible to students; calendar editable by coordinator — [ManageBac DP Guide](https://www.managebac.com/files/guide/MB-Guide-Getting-Started-with-DP-ManageBac.pdf)
- Kognity: scheduled assignments with teacher-configured due dates — [Kognity scheduling](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)

### Three notification layers
1. **Programme calendar** — coordinator-managed: TOK essays, EE viva, IA submission, IBIS deadlines. Pre-populated with May/November session structure, editable by coordinator only.
2. **Assignment deadlines** — teacher-set due dates with automated student notifications + overdue view for teachers
3. **Exam countdowns** — displayed on student subject pages as days-to-exam per subject

### Design implications
- Coordinator = sole user who can set/modify programme calendar dates (matches IB governance)
- Mobile push for approaching deadlines (3 days, 1 day) = table stakes
- Pre-populating DP calendar with official exam session dates reduces coordinator setup time
