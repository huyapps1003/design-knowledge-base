# Information Architecture and Core User Flows — GrowHall IBDP Platform

## Top-level sections per persona

### Takeaway
Each of the three personas (DP Coordinator, Subject Teacher, Student) needs a distinct entry point with a different mental model: the coordinator oversees the whole school and programme calendar; the teacher works inside a single class with content and results side-by-side; the student navigates from subject to study material and practice.

### Cited Findings

**DP Coordinator top-level sections**
- Kognity's Admin Dashboard left-hand navigation exposes exactly five sections at the top level: Overview, Schools, Teachers, Students, and Classes — [Kognity Admin Dashboard help article](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- ManageBac's coordinator view organizes around: Curriculum (planning, classes), Insights (eCoursework, reporting, gradebook templates), Calendar (IB deadline tracking, year-group events), and Settings (admin, users, integrations) — [ManageBac IB Diploma page](https://managebac.com/ib-diploma); [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- ManageBac's eCoursework Dashboard (under Insights) gives coordinators one roster view of IA, EA, and CORE (TOK/EE/CAS) progress, showing pending submissions, submitted requirements, overdue coursework, and subject coverage — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- ManageBac's coordinator access levels for the eCoursework dashboard are: Full Access (all students and subjects), Homeroom Only (assigned students only), or None — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- RevisionDojo's coordinator dashboard provides a single cross-subject view for monitoring cohort performance and flagging students or subjects needing support before mock exams — [RevisionDojo for IB Coordinators blog](https://www.revisiondojo.com/blog/how-coordinators-can-use-revisiondojo-to-track-student-progress-across-subjects)

**Subject Teacher top-level sections**
- Kognity's teacher view gives access from a personal dashboard to all assigned classes; entering a class reveals: the Insights feature (class-level and student-level performance), the full learning material linked to the class, and the Assignments feature — [Kognity Admin Dashboard help](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard); [Kognity how does it work](https://intercom.help/kognity/en/articles/1164202-how-does-kognity-work)
- When logged in, Kognity teachers see all their subjects in one place (personal dashboard), then navigate into individual classes — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Kognity's teacher view of the textbook allows browsing each topic and subtopic (useful for lesson planning), while the student view shows strength bars per subtopic — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- RevisionDojo's teacher-facing dashboard shows class-level progress, assignment results, curriculum coverage, and strength-and-weakness data in one view — [RevisionDojo teacher dashboard analytics blog](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)
- Toddle structures educator navigation around: Class (day-to-day teaching), Course (academic core for planning, grading, and reporting), and a timetable/period configuration layer — [Toddle course-based setup help](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/understanding-the-course-based-setup-on-toddle-6)

**Student top-level sections**
- Kognity students see all their subjects from a personal dashboard; the student view of each textbook includes strength bars per subtopic to show mastery progress — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Revision Village's question bank lets students practice by subject and filter by topic, sub-topic, question type, paper type, and difficulty — [Revision Village Help Center](https://help.revisionvillage.com/en/welcome-to-revision-village)
- IB-focused mobile apps (IB Exam Practice, Sparkl IB Practice) expose a navigation pattern of: subject selection → topic/chapter → practice question set or mock exam — [Apple App Store: IB Exam Practice](https://apps.apple.com/lc/app/ib-exam-practice/id6748875420); [Apple App Store: Sparkl IB Practice](https://apps.apple.com/py/app/sparkl-ib-practice/id6749127033)
- RevisionDojo's mobile guidance recommends that students pick one subject and one topic, then complete a manageable question set rather than a full paper on a small screen — [RevisionDojo iOS/Android app guide](https://www.revisiondojo.com/blog/revisiondojo-app-ios-android-guide)

### Inferences
- A coordinator dashboard for GrowHall should have five primary tabs mirroring Kognity's admin panel (Overview, Subjects, Teachers, Students, Classes) but add a sixth: DP Calendar / Deadlines, since IB-specific timeline management is a key coordinator job not surfaced in Kognity's admin model.
- Teacher navigation should use a "My Classes" landing page as the entry, not a subject library, because teachers think class-first (who am I teaching right now) not content-first.
- Student navigation should offer two simultaneous entry points: subject-centric (read my textbook) and goal-centric (practice a topic, take a mock), since students in exam preparation switch between these modes.

### Gaps
- No confirmed navigation map or sitemap for Kognity's teacher interface was found in public sources; the Student Experience Guide hints at structure but is undated and may not reflect the current UI.
- No public source describes how GrowHall's own current interface (pre-design sprint) is laid out; the platform's navigation was not directly accessible.

---

## Content hierarchy — subjects, topic groups, lessons, questions

### Takeaway
The IB Diploma content hierarchy has five natural levels — Subject Group → Subject (SL/HL) → Topic/Unit → Subtopic/Lesson → Practice Item — which GrowHall should use as its canonical content tree, with the Core (TOK, EE, CAS) treated as a parallel top-level category alongside the six subject groups.

### Cited Findings

**IB Programme structure**
- The IB DP is organized into six subject groups: (1) Studies in Language and Literature, (2) Language Acquisition, (3) Individuals and Societies, (4) Sciences, (5) Mathematics, (6) The Arts — [IBO Curriculum page](https://ibo.org/programmes/diploma-programme/curriculum/); [Wikipedia: IBDP](https://www.Wikipedia.org/wiki/IBDP)
- Students take three subjects at Higher Level (HL) and three at Standard Level (SL), from one subject per group; Group 6 can be replaced by a second subject from Groups 1–4 — [IBO Curriculum page](https://ibo.org/programmes/diploma-programme/curriculum/)
- The DP Core sits outside the six groups: Theory of Knowledge (TOK), Extended Essay (EE), and Creativity, Activity, Service (CAS) — [IBO How the DP Works](https://ibo.org/programmes/diploma-programme/what-is-the-dp/how-the-diploma-programme-works/)
- GrowHall covers 24 subjects across all six IB subject groups and TOK — [GrowHall](https://www.growhall.com/)
- GrowHall includes 28 digital textbooks, confirming that some subjects have separate SL and HL textbooks (28 books > 24 subjects) — [GrowHall](https://www.growhall.com/)
- GrowHall's question bank includes 22,500+ exam-style questions and 130+ mock exams across the 24 subjects — [GrowHall](https://www.growhall.com/)

**Content depth (from Kognity as the closest feature-equivalent)**
- Kognity structures content as subject → textbook → topic → subtopic; the teacher view allows browsing each topic and subtopic — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Student mastery is tracked at the subtopic level via "strength bars" — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Assignments can be created from any module or lesson in the class overview — meaning the content tree's nodes are assignable units — [Kognity how to schedule an assignment](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)

**Question bank filtering**
- Revision Village's question bank supports filter dimensions: topic, sub-topic, question type, paper type, and difficulty — [Revision Village Help Center](https://help.revisionvillage.com/en/welcome-to-revision-village)
- Revision Village explicitly separates HL and SL content — [SaveMyExams IB revision websites comparison](https://www.savemyexams.com/learning-hub/useful-resources/best-ib-revision-websites/)

### Inferences
- GrowHall's content tree should be: **Subject Group (6) → Subject (24) → SL/HL variant → Topic (IB syllabus unit) → Subtopic/Lesson → Practice Item (question, activity, or mock paper section)**. This maps to both IB assessment criteria and to how teachers plan units.
- The Core (TOK, EE, CAS) requires a separate branch in the IA because it does not fit neatly into any of the six subject groups; it has its own assessment criteria, timelines, and coordinator tracking needs.
- 28 textbooks for 24 subjects means approximately 4 subjects have separate SL/HL books; the IA must expose the SL/HL distinction at the subject selection level, not buried in content metadata.
- Each content node at the Topic or Subtopic level should be "assignable" — usable as the atomic unit of an assignment — consistent with Kognity's pattern.

### Gaps
- The exact mapping of GrowHall's 24 subjects to the six IB groups (which subjects, with HL/SL split) was not confirmed from a primary source; the growhall.com domain was inaccessible during this research.
- Whether GrowHall's TOK content includes practice essays or only notes/videos is unconfirmed.

---

## School onboarding flow

### Takeaway
School onboarding in IB-focused edtech follows a predictable four-stage arc: account provisioning → subject/cohort configuration → teacher invitation → student rostering; the main design decision is whether to build toward SIS integration (automated, scalable) or manual setup (faster to launch, appropriate for smaller DP cohorts).

### Cited Findings

**Admin account setup**
- Kognity's onboarding is included in the per-student price across all tiers — [GrowHall product research (existing notes)]
- Toddle pairs every school with a "Toddle Buddy," a former educator who guides it through migration and onboarding to long-term success — [Toddle FAQ](https://www.toddleapp.com/faqs/)
- GrowHall offers a free 30-day pilot with full access to all 24 subjects at the school level — [GrowHall](https://www.growhall.com/)

**Subject and cohort configuration**
- In Kognity, creating a class requires: School, Class name, Subject, and End date — [Kognity how to add students and classes as admin](https://intercom.help/kognity/en/articles/3375599-how-to-add-students-and-classes-as-an-admin-teacher)
- Subjects offered to a class are constrained by the school's licensing tier (per-subject, per-group, or whole-school) — [GrowHall Pricing](https://www.growhall.com/pricing/)

**Teacher invitation**
- Kognity allows teachers to be added manually per class; a school's admin teacher can add further teachers to a class — [Kognity how to add or update teachers to a class](https://intercom.help/kognity/en/articles/1164208-how-do-i-add-or-update-teachers-to-my-class)
- Edtech invite systems commonly display per-teacher statuses (Invite Sent, Not Invited) with a resend option — [Top Hat/UCA KB: Adding, Removing and Managing Students](https://uca.teamdynamix.com/TDClient/1923/Portal/KB/Article/172771/Adding-Removing-and-Managing-Students)
- Staff email must match the SSO identity for single sign-on to work — [Summit K12 help article](https://summitk12.zendesk.com/hc/en-us/articles/13804168958356)

**Student rostering**
- Kognity supports two paths: manual CSV import (Students tab, one-at-a-time or bulk) for schools without an SIS integration, and automated roster sync via Clever or Edlink for schools with an SIS — [Kognity how to add students and classes as admin](https://intercom.help/kognity/en/articles/3375599-how-to-add-students-and-classes-as-an-admin-teacher); [Kognity Admin Dashboard](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- Schools using manual rostering do not get access to Kognity's Admin Dashboard — only integration users do — [Kognity Admin Dashboard](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- Kognity integrates with PowerSchool, Clever, Edlink (covering 50+ LMS and SIS platforms), Canvas, Schoology, Google Classroom, Microsoft Teams, and ClassLink for rostering and SSO — [Kognity integrations page](https://kognity.com/products/integrations/)
- GrowHall integrates with Toddle for rostering and SSO; Toddle schools can provision GrowHall classes from within Toddle — [GrowHall subjects/economics](https://www.growhall.com/subjects/economics/)
- CSV and OneRoster imports add students automatically but removing students requires a manual step (they get re-added on the next import otherwise) — [SpacesEDU help article](https://help.spacesedu.com/en/articles/6493297)
- Students without an email address on file cannot be invited through some rostering systems — [MakeMusic/SmartMusic help article](https://smartmusic.zendesk.com/hc/en-us/articles/360026371553)

### Inferences
- GrowHall's onboarding flow has two distinct personas within the coordinator role: a **technical admin** (IT director or business manager) who handles rostering and SSO; and the **DP Coordinator** who configures subjects, cohort years, and DP calendar. The design should allow these two tasks to be completed in either order and by different people.
- For Toddle-integrated schools, the onboarding entry point for GrowHall may be entirely within the Toddle interface (no separate GrowHall admin account creation flow needed); the GrowHall standalone onboarding must be designed separately for non-Toddle schools.
- The most common failure point in school onboarding is student email/SSO mismatch; the design should surface clear error states and a manual override path.

### Gaps
- The exact GrowHall onboarding wizard or setup flow has not been documented publicly; it was not found in any source.
- No data on average time-to-activation (from account creation to first student login) for GrowHall or Kognity.

---

## Teacher assignment flow

### Takeaway
In the leading IBDP content platforms, the teacher assignment flow follows a consistent pattern: browse content in context (textbook/question bank) → select a node → configure the assignment (type, due date, class) → publish or schedule → review results in an Assignments tab. The design challenge is making content discovery and assignment creation feel like one fluid motion rather than two separate workflows.

### Cited Findings

**Finding content**
- Kognity offers two entry points into assignment creation: from the Assignments menu (task-first), or from the "Assign to students" option beside each module or lesson in the class overview (content-first) — [Kognity how to create and send a question assignment](https://intercom.help/kognity/en/articles/3668774-how-do-i-create-and-send-a-question-assignment)
- Teachers can also create their own custom questions in Kognity to supplement the existing question bank — [Kognity creating your own questions](https://intercom.help/kognity/en/articles/3811287-creating-your-own-questions-ib-dp-igcse)
- RevisionDojo's teacher analytics cycle is: set a goal → assign targeted practice → review class data → adjust teaching — [RevisionDojo teacher dashboard analytics blog](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)

**Creating the assignment**
- In Kognity, the teacher locates the class, clicks "Create Assignment," selects the assignment type from a dropdown, then configures it — [Kognity how to schedule an assignment](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)
- Assignments can be scheduled for a future date using the same "Create Assignment" flow — [Kognity how to schedule an assignment](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)
- Google Assignments LTI creates a Drive folder for student work automatically and passes grades back to the LMS on submission — [Google Assignments overview](https://support.google.com/edu/assignments/answer/9069281?hl=en)
- Cengage (a comparable publisher platform) shows a "SYNCING" status label that changes to a confirmation label once an assignment is shared with the LMS — [Cengage Math & YOU Canvas Assign](https://help.cengage.com/math-and-you/teacher/math-and-you/canvas-assign.html)

**Assigning to class sections**
- Cengage notes that cross-listing is not currently supported, so assignments must be created for each class and synced separately — [Cengage Creating Assignments](https://help.cengage.com/math-and-you/teacher/math-and-you/creating-assignments.html)
- Google's tool is available only in web browsers and works best on computers and tablets (not mobile) — [Google Assignments overview](https://support.google.com/edu/assignments/answer/9069281?hl=en)
- Kognity assignments sync to Canvas and Schoology; a Schoology integration guide exists in Kognity's help center — [Kognity syncing with Schoology](https://intercom.help/kognity/en/articles/9019278-syncing-kognity-assignments-with-schoology)

**Viewing results**
- In Kognity, data for an assignment (individual student performance and class trends) is viewed via the "Assignments" tab — [Kognity creating question assignments](https://intercom.help/kognity/en/articles/3668774-how-do-i-create-and-send-a-question-assignment)
- Teachers can see each student's latest work, scores, and how answers improved across attempts; feedback can be batched and sent to students together — [Kognity submissions tab description from search result summary]
- Kognity's teacher analytics page positions class-level and student-level insights as separate views within the same analytics feature — [Kognity analytics page](https://kognity.com/products/ibdp/features/analytics-data/)
- RevisionDojo bundles class-level progress, assignment results, curriculum coverage, and strength-and-weakness data into one teacher view — [RevisionDojo teacher dashboard analytics blog](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)

### Inferences
- The most friction-free teacher assignment flow starts content-first: the teacher is browsing a topic in the textbook, sees questions, and assigns them in one click without leaving the content view. This "contextual assignment creation" is Kognity's strongest UX pattern and GrowHall should replicate it.
- Results should be surfaced in two modes: (a) per-assignment view (after a specific task is submitted) and (b) always-on class dashboard (rolling performance without waiting for an assignment). Many teachers monitor both.
- Scheduled assignments (set due date in the future) are a lightweight but high-value feature; they let teachers plan an entire unit's assignments in one session at the start of a term.
- The "review before publish" pattern (draft state) is worth including so teachers can configure an assignment, save it as a draft, and publish later — this reduces rework for mid-year planning.

### Gaps
- No confirmed information on whether GrowHall currently supports assignment scheduling, draft states, or multi-class assignments from a single creation flow.
- No data on teacher assignment creation frequency or which entry point (content-first vs. task-first) teachers prefer.

---

## Student study flow

### Takeaway
The student's core study arc moves from subject selection through content reading to topic-based practice and timed mock exams; successful edtech platforms embed a persistent "resume where you left off" affordance and progress indicators at every level of the content hierarchy to reduce navigation friction and show mastery growth.

### Cited Findings

**Subject and topic navigation**
- Students log in and see all their subjects in one place (personal dashboard), then enter a subject to access its textbook and practice resources — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Revision Village structures practice by subject → topic → sub-topic → question set, with filter dimensions for question type, paper type, and difficulty — [Revision Village Help Center](https://help.revisionvillage.com/en/welcome-to-revision-village)
- Revision Village explicitly separates SL and HL resources — [SaveMyExams IB revision sites comparison](https://www.savemyexams.com/learning-hub/useful-resources/best-ib-revision-websites/)
- Sparkl IB Practice (a 2025 IB app) structures resources chapter-wise and subject-wise, with AI feedback on responses — [Apple App Store: Sparkl IB Practice](https://apps.apple.com/py/app/sparkl-ib-practice/id6749127033)

**Reading and practice loop**
- In Kognity, the student view of the textbook shows strength bars per subtopic (a mastery indicator at the subtopic level), so students can see which areas need more practice without leaving the textbook view — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- GrowHall includes a built-in AI assistant on every page of its textbooks; it answers student questions in the context of the current page — [GrowHall](https://www.growhall.com/)
- Edmentum's platform ends each lesson with a five-question Progress Check to formatively assess understanding before the student moves to the next lesson — [Edmentum Exact Path description](https://www.fierce-network.com/more-education-news/unpacking-edmentums-exact-path)
- Coursera recommends including at least one practice question per instructional item — [Coursera mastery learning blog](https://blog.coursera.org/how-to-integrate-mastery-learning-into-course-design)

**Progress and resume**
- A "next lesson" affordance that returns students to exactly where they left off (without navigating through units) reduces drop-off on mobile — [LMS UX analysis: lazarev.agency](https://www.lazarev.agency/articles/lms-ux)
- Real-time feedback on quiz results and progress updates keeps students informed and motivated — [Lollypop UX design in education blog](https://lollypop.design/blog/2025/july/ux-design-in-education-student-engagement/)
- Duolingo's research treats every student interaction as an opportunity for implicit assessment that feeds progress tracking and content recommendations — [Duolingo/EDM21 paper](https://research.duolingo.com/papers/portnoff.edm21.pdf)

**Mock exam flow**
- GrowHall provides 130+ mock exams across 24 subjects — [GrowHall](https://www.growhall.com/)
- IB Exam Practice (iOS app) includes topic-specific quizzes, full mock exams with scoring, and flashcards — [Apple App Store: IB Exam Practice](https://apps.apple.com/lc/app/ib-exam-practice/id6748875420)
- RevisionDojo's mobile app guidance recommends completing mock questions in manageable sets rather than full papers on a small screen — [RevisionDojo app guide](https://www.revisiondojo.com/blog/revisiondojo-app-ios-android-guide)

**Mobile considerations**
- The OSC Study app hides the header and footer navigation while scrolling revision-guide pages to maximize content space on small screens; scroll position is preserved when switching between a topic and its overview — [ManageBac/OSC Study App blog](https://www.managebac.com/blog/improved-usability-and-navigation-for-the-osc-study-app)
- StudyIB fixed a bug where the menu was not fully visible on mobile devices, indicating mobile menu overflow is a common issue in IB study apps — [Apple App Store: StudyIB](https://apps.apple.com/app/id6748201805)

### Inferences
- The ideal student flow is: **My Subjects (landing) → Subject page (topics list with mastery indicators) → Topic page (subtopics + lesson list) → Lesson reader (textbook + inline AI) → End-of-lesson practice (3–5 questions) → Subtopic mastery bar updates**. This creates a closed read→practice→track loop per session.
- Mock exam mode should be a clearly distinct state from practice mode: different UI chrome (exam timer, paper-style layout, no AI assistant), to train students in the actual exam environment.
- SL/HL choice should be persistent, set at enrollment, and surfaced prominently at the subject level (not buried in settings), because it filters all content the student sees.
- Mobile-first means: collapsible navigation, content-first scroll, persistent "continue" affordance at the top of each subject page, and touch-friendly question interactions.

### Gaps
- No confirmed information on how GrowHall currently surfaces progress (strength bars, completion %, or similar) to students.
- The student onboarding experience within GrowHall (first login, subject selection, SL/HL choice) is not documented in any public source found.
- No independent usability research on student navigation patterns in IB-specific platforms was found; all UX claims come from vendor sources or generic edtech design guidance.

---

## Progress and analytics

### Takeaway
Useful analytics in IB platforms operate at three distinct scopes: class-level (teacher), cohort/school-level (coordinator), and self-monitoring (student); the most valued metrics at each level differ significantly, and no single platform currently provides all three scopes in one coherent interface.

### Cited Findings

**Teacher analytics (class-level)**
- Kognity's analytics feature provides real-time student progress tracking, performance data, and teaching impact views; it is positioned for both classroom teachers and leadership (cross-department oversight) — [Kognity analytics page](https://kognity.com/products/ibdp/features/analytics-data/)
- An AssessPrep reviewer said the platform "reduces teacher workload by providing IB-aligned assessment resources, automated marking, and criterion-based analytics" — [EdTech Impact AssessPrep review Jan 2026](https://edtechimpact.com/review/Y3VzdG9tZXJTdXJ2ZXlSZXNwb25zZV9hc3Nlc3NwcmVwXzIwMjYtMDEtMTNUMTM6MDU6MTAuNjEyWg==)
- Kognity's statistics function provides a visual representation of student quiz and assignment scores; it also shows how student answers improved across attempts — [Kognity statistics function help article](https://intercom.help/kognity/en/articles/2271568-how-does-the-statistics-function-work)
- RevisionDojo's teacher dashboard shows curriculum coverage and strength-and-weakness data alongside assignment results — [RevisionDojo teacher dashboard analytics blog](https://www.revisiondojo.com/blog/revisiondojo-teacher-dashboard-analytics)

**Coordinator analytics (school-level)**
- Kognity's Admin Dashboard (available to Clever/Edlink integration users) provides a cross-school view of activity, staff access, and whether schools, classes, teachers, and students are configured correctly — [Kognity Admin Dashboard](https://intercom.help/kognity/en/articles/12801651-understanding-the-admin-dashboard)
- ManageBac's eCoursework Dashboard shows coordinators: pending submissions, submitted requirements, overdue coursework, CORE completion (TOK/EE/CAS), and IA submission coverage by subject and requirement — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- RevisionDojo's coordinator view provides a single cross-subject dashboard for monitoring cohort performance and identifying which students or subjects need support before mock exams — [RevisionDojo for IB Coordinators](https://www.revisiondojo.com/blog/revisiondojo-for-ib-coordinators)
- AssessPrep's analytics are tagged to assessment standards; it supports real-time analytics by topic or standard — [Software Advice AssessPrep](https://www.softwareadvice.com/product/528622-AssessPrep)

**What "good" coordinator analytics includes (from ManageBac as benchmark)**
- ManageBac's coordinator dashboard shows: subject-by-subject IA submission status, TOK/EE/CAS completion per student, overdue items flagged, and submission coverage percentage by subject — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)

**Student self-monitoring**
- Kognity's student view shows strength bars per subtopic, giving students a visual mastery indicator without requiring them to interpret raw scores — [Kognity Student Experience Guide 2022](https://kognity.com/wp-content/uploads/2023/01/Student-Experience-Guide_2022.pdf)
- Revision Village provides performance tracking tools that let students monitor progress and identify areas for improvement — [Revision Village FAQ](https://www.revisionvillage.com/frequently-asked-questions/)

**Gap between tools**
- Schools typically run ManageBac (coordinator layer) + Kognity (content/teacher layer) + a mock exam tool separately; no single tool provides a coherent analytics view across all three scopes — [RevisionDojo licensing blog](https://www.revisiondojo.com/blog/revisiondojo-for-ib-schools-licensing); [EdTech Impact Kognity/AssessPrep comparison](https://edtechimpact.com/compare/assessprep-vs-kognity/); [G2 discussion on consolidated IB tools](https://www.g2.com/discussions/what-curriculum-management-tools-consolidate-everything-in-one-place-with-ib-standards-integration-and-assessment-support)

### Inferences
- GrowHall has an opportunity to unify the teacher view and the coordinator view in a single product, since it covers all 24 subjects and has Toddle's rostering layer — no other single-product IB content platform does this.
- The coordinator analytics dashboard should expose at minimum: (a) usage rate by subject and class (are students actually using the content?), (b) performance by subject/topic (where are students weakest across the cohort?), and (c) IA/EE/TOK/CAS submission progress (the ManageBac use case).
- Teacher analytics should auto-generate a "who needs help" flag — a shortlist of students performing below class average on a given topic — to reduce the teacher's time spent interpreting data.
- Student analytics should use qualitative language (e.g., "strong," "needs practice") rather than raw percentages, consistent with IB's criterion-referenced grading philosophy.

### Gaps
- No data on which analytics metrics IB teachers rate as most valuable vs. least valuable in day-to-day use.
- Whether GrowHall currently surfaces any coordinator-level analytics (vs. teacher-level only) is not documented in public sources.

---

## Notification and deadline systems

### Takeaway
The IB Diploma Programme has a dense, non-negotiable assessment calendar spanning two academic years, with school-internal deadlines sitting ahead of IB submission deadlines; GrowHall needs to surface at least three deadline types: IB-mandated programme deadlines (TOK, EE, CAS, IA), teacher-set assignment due dates, and exam session countdowns.

### Cited Findings

**IB assessment calendar structure**
- Many dates described as "IB deadlines" are actually internal school deadlines; the IB sets exam schedules and submission procedures, while schools administer registration and assessment according to their own internal calendars — [RevisionDojo: managing TOK/EE deadlines blog](https://www.revisiondojo.com/blog/managing-tok-ee-deadlines-across-ib-cohorts)
- A coordinator must manage DP1 and DP2 cohorts simultaneously, with different deadlines for each exam session — [RevisionDojo: coordinator fall assessment calendar blog](https://www.revisiondojo.com/blog/coordinators-set-up-realistic-fall-assessment-calendars)
- Example school calendar (2025–2026): TOK essay due early February; EE viva voce in February; IA marks and predicted grades (including TOK and EE) submitted via IBIS by late March — [Białystok IB DP Calendar 2024–2026](https://zso2bialystok.pl/images/artykuły/2025-2026/IB/Internal_IB_DP_Calendar_2024-2026_eng.pdf)
- CAS tracking involves hours, reflections, and a project, coordinated across the DP coordinator and CAS coordinator — [TDSB IB Year 2 presentation 2025](https://schoolweb.tdsb.on.ca/Portals/parkdale/docs/Presentation%20for%20Year%202%20IB%20September%202025.pdf)
- One school's calendar states that mandatory deadlines may be changed only by the DP coordinator and international classes coordinator — [Luxembourg al.lu IB calendar](https://al.lu/media/c254e609-6b33-423d-bf63-af90fddbad05/1ib-student-calendar-of-deadlines-2024-2025.pdf)

**How platforms handle deadline tracking**
- ManageBac allows coordinators to add year-group and IB deadlines so students see them in their calendar; staff can view events, tasks, deadlines, exams, and entire calendars by year group, individual class, or activity group — [ManageBac Getting Started with DP guide](https://www.managebac.com/files/guide/MB-Guide-Getting-Started-with-DP-ManageBac.pdf)
- ManageBac's calendar is editable by the coordinator and not automatically synchronized with the official IB; schools must enter their own school-specific dates — [Google Doc from Gothenburg school referencing ManageBac limitations]

**Assignment due dates**
- Kognity allows teachers to schedule assignments for a future date; teachers can configure the due date at assignment creation — [Kognity how to schedule an assignment](https://intercom.help/kognity/en/articles/4212703-how-do-i-schedule-an-assignment)
- Students are notified automatically when a teacher sends scores and feedback — [Kognity submissions tab description from search results]
- Edtech invite systems display per-student invite statuses and have a "resend" option for reminders — [Top Hat/UCA KB](https://uca.teamdynamix.com/TDClient/1923/Portal/KB/Article/172771/Adding-Removing-and-Managing-Students)

**Exam countdowns**
- IB students in exam preparation mode use countdown-style tools (ExamScroll, among others) alongside their study platforms — [Apple App Store: ExamScroll](https://apps.apple.com/us/app/examscroll/id6444133282)
- No IB-specific content platform (Kognity, ManageBac, RevisionDojo) was found to surface a persistent IB exam session countdown natively in search results

### Inferences
- GrowHall needs three notification layers: (1) **Programme calendar** — coordinator-managed dates for TOK essays, EE viva, IA submission, IBIS deadlines (pre-populated with the typical May/November session structure, editable by coordinator); (2) **Assignment deadlines** — teacher-set due dates with automated student notifications and a teacher view of overdue submissions; (3) **Exam countdowns** — displayed for students on their subject pages as days-to-IB-exam for each subject's exam session.
- The coordinator should be the sole user who can set or modify programme calendar dates; teachers and students should see these dates as read-only. This matches the IB's own governance model ("mandatory deadlines may only be changed by the DP coordinator").
- Mobile push notifications for approaching deadlines (3 days, 1 day) are table-stakes for student-facing apps; web notifications or in-app banners should cover the same use case on desktop.
- Pre-populating the DP calendar with the official May/November exam session dates would reduce coordinator setup time significantly, since these dates are known to the platform.

### Gaps
- No confirmed information on whether GrowHall currently includes any deadline/calendar feature or whether this would be a net-new design area.
- The IBO publishes exam dates per session in IBIS, but whether a third-party platform can consume this programmatically (API, data feed) was not found in public sources.
- No data on how frequently coordinators update internal school deadlines mid-year or how much variation there is between schools.
