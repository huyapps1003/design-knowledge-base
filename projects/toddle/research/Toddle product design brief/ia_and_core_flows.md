# Toddle Information Architecture & Core User Flows

## Content Hierarchy in an IB School LMS

### Takeaway
An IB school LMS must model a deep, programme-dependent content hierarchy: Organisation/School Group > School > Programme (PYP/MYP/DP/CP) > Year Group/Grade > Subject Group > Course/Class > Unit of Inquiry > Lesson/Task > Assessment > Portfolio Evidence. PYP uses a transdisciplinary, theme-first structure (the Programme of Inquiry), while MYP and DP use subject-group-first structures with different assessment frameworks at each level.

### Cited Findings

| Finding | Source |
|---|---|
| PYP is organised around six transdisciplinary themes: Who we are, Where we are in place and time, How we express ourselves, How the world works, How we organise ourselves, Sharing the planet | [IBO PYP](https://ibo.org/programmes/primary-years-programme/how-the-pyp-works/) |
| The Programme of Inquiry (POI) articulates what, when, and how learners explore the six transdisciplinary themes from ages 3-12; each school builds its own POI locally | [IBO PYP](https://ibo.org/programmes/primary-years-programme/how-the-pyp-works/) |
| PYP units are framed by a central idea, key concepts, and lines of inquiry; all PYP schools worldwide share this structural format | [Prince William County Schools POI 2024-25](https://bucklandmillses.pwcs.edu/about_us/ib_pyp/bmes_poi_2024.pdf) |
| MYP is organised into 8 subject groups: language acquisition, language and literature, individuals and societies, sciences, mathematics, arts, physical and health education, and design | [IBO MYP Curriculum](https://ibo.org/programmes/middle-years-programme/curriculum/) |
| Each MYP subject group must receive a minimum of 50 hours per academic year; in years 4-5 students can take 6 of 8 groups; at least one interdisciplinary unit per year is required | [Houston ISD MYP Overview](https://www.houstonisd.org/Page/197433) |
| DP curriculum comprises 6 subject groups (studies in language and literature, language acquisition, individuals and societies, sciences, mathematics, the arts) plus the DP Core (Theory of Knowledge, CAS, Extended Essay) | [IBO DP Curriculum](https://ibo.org/programmes/diploma-programme/curriculum/) |
| Toddle models this hierarchy: schools set up programmes, then year groups, then courses (mapped to subjects/departments); within courses, teachers create units, and within units, lessons and assessments | [Toddle Help Center - School Setup](https://help.toddleapp.com/en/collections/9393698-school-setup) (vendor) |
| Toddle's academic year transition requires admins to map subjects to departments, set grading periods, and review pre-created courses before completing setup | [Toddle Coda Help Center - Academic Year Transition](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-transition-my-school-to-a-new-academic-year-using-todd-374) (vendor) |

### Inferences
- The content hierarchy differs fundamentally between PYP and MYP/DP. PYP is theme-first (transdisciplinary theme > unit of inquiry > subject connections), while MYP/DP are subject-first (subject group > course > unit > assessment). An IB LMS must support both navigation models simultaneously for continuum schools.
- The POI is the master curriculum document for PYP -- a matrix of grade levels (rows) x transdisciplinary themes (columns), with each cell containing a unit of inquiry. This structure requires a unique IA pattern that general LMS platforms (Canvas, Google Classroom) do not natively support.
- Portfolio evidence in PYP is collected at the unit/lesson level and tagged to transdisciplinary themes and learner profile attributes, while in MYP it maps to subject-specific criteria (1-7 scale). This means the evidence-tagging taxonomy changes by programme.
- The DP Core (TOK, CAS, EE) sits outside the subject-group hierarchy entirely, requiring a parallel navigation path for students and coordinators.

### Gaps
- Exact Toddle data model (entity relationships between programme, course, unit, task, evidence) could not be confirmed from public sources -- only inferred from help center titles and search snippets.
- How Toddle handles the CP Reflective Project in its hierarchy is not documented in any accessible source.

---

## Top-Level Navigation Sections by Persona

### Takeaway
Toddle serves four primary personas -- teachers, curriculum coordinators, school leaders/admins, and families -- each with distinct navigation needs. Teachers navigate through a class-centric model (dashboard > class > planning/teaching/assessment); coordinators see cross-class curriculum analytics; admins manage school setup, reports, and analytics; families access a simplified portal with portfolio, calendar, gradebook, and messaging.

### Cited Findings

| Persona | Navigation Elements | Source |
|---|---|---|
| **Teacher** | Home dashboard with customisable widgets (compact/spacious toggle); left-hand collapsible menu leading to Class > Planning (Unit planning, Lesson planning, Weekly planning, Yearly planning), Teaching (Assignments, Workbook), Assessment (Gradebook, Rubrics), Portfolios, Progress Reports | [Toddle Help Center - Planning Collection](https://help.toddleapp.com/en/collections/9393725-planning) (vendor); [ISTE Seal Findings 2025](https://cms-live-media.iste.org/iste-seal/reports/Toddle_Official_FindingsReport_September2025.pdf) |
| **Teacher** | Unit planner has four tabs: Planner, Unit Flow, Evidencing, Reflections | [Toddle Support - Revamped Unit Planning](https://support.toddleapp.com/en/articles/11494205-a-revamped-unit-planning-experience) (vendor) |
| **Coordinator** | Curriculum analytics at class, grade, whole-school, and district level; coverage of standards rolls up automatically; can view planning insights for PYP, MYP, and DP curricula separately | [Toddle Curriculum Planning](https://www.toddleapp.com/product/curriculum-planning) (vendor); [Toddle Coda - MYP Planning Insights](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-view-planning-insights-for-the-myp-curriculum-303) (vendor) |
| **Coordinator (PYP)** | Programme of Inquiry matrix view (grade levels x transdisciplinary themes); real-time collaborative POI editing | [Toddle Blog - Creating and Refining Your POI](https://toddleapp.com/learn/resource_post/creating-and-refining-your-poi) (vendor) |
| **School Admin/Leader** | School setup (academic year configuration, subject-department mapping, grading periods); Progress Reports management (create templates, create report sets, lock/unlock/share reports); analytics dashboards | [Toddle Coda - Overview of Progress Reports for Admins](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/overview-of-progress-reports-for-school-administrators-96) (vendor) |
| **Family/Parent** | Toddle Family app: Home screen with Calendar card, Gradebook card, Messaging card, Notifications tab; can view child's portfolio, school announcements, school calendar, policies; can add/remove linked children | [Apple App Store - Toddle Family](https://apps.apple.com/us/app/toddle-family/id1473392321); [Toddle Help - Family App Navigation](https://help.toddleapp.com/en/articles/8612344-how-to-navigate-toddle-on-the-app-as-a-family-member) (vendor) |
| **Family/Parent** | Web portal also available; families with children across PYP/MYP/DP see consolidated updates in one app | [Toddle Blog](https://www.toddleapp.com/learn/?p=25994) (vendor) |
| **Student** | Student-facing features include interactive workbook, assignment submission, AI Tutors (for subscribing schools) | [Toddle Product Overview](https://www.toddleapp.com/product/product-overview) (vendor) |

### Inferences
- Toddle uses a role-based navigation model: the same platform shows different top-level sections depending on the user's role. This is standard for school platforms but adds complexity for schools where one person holds multiple roles (e.g., a PYP coordinator who also teaches).
- The coordinator's view is essentially an analytics and oversight layer on top of the teacher's planning view. Coordinators need to see the same units teachers create, but aggregated across classes and grade levels, with standards-coverage analytics as the primary lens.
- The family portal is deliberately simpler than the teacher/admin views -- card-based home screen with calendar, gradebook, messaging, and notifications. This aligns with the read-mostly, check-in-often usage pattern of parents.
- The separate Toddle Family app (vs. the main Toddle app for teachers/admins) is a deliberate IA decision: it reduces complexity for parents by giving them a purpose-built interface rather than a filtered view of the teacher platform.

### Gaps
- Student navigation model is poorly documented. No help center articles describing the student's view of the platform were found.
- Whether coordinators and school leaders share one unified admin view or have separate navigation paths could not be confirmed.
- The exact left-hand menu structure (full list of items) for each role was not available in public sources -- only fragments from help articles and search snippets.

---

## Core User Flows (5-6 Flows)

### Takeaway
Toddle's six core user flows map directly to its six modules: (1) unit planning, (2) lesson delivery and task management, (3) portfolio documentation, (4) assessment and grading, (5) progress reporting, and (6) family communication. Each flow has a distinct entry point but they interconnect -- portfolio evidence feeds into assessment, assessment feeds into progress reports, and progress reports are shared through the family communication channel.

### Cited Findings

| Flow | Key Steps | Source |
|---|---|---|
| **1. Unit Planning** | Navigate to Class > Planning > Unit Planning; open or create a unit; Planner tab (set goals, design assessments); Unit Flow tab (arrange content in sections/sub-sections); Evidencing tab (link evidence to learning goals); Reflections tab (import/write reflections); optionally use AI Curriculum Design Assistant | [Toddle Support - Revamped Unit Planning](https://support.toddleapp.com/en/articles/11494205-a-revamped-unit-planning-experience) (vendor); [Toddle Support - Unit Flow Redesigned](https://support.toddleapp.com/en/articles/11012564-unit-flow-redesigned-with-smarter-tools) (vendor) |
| **1. Unit Planning (import)** | Import units from previous year (copies everything except reflections); import from Toddle Community library; import from school's shared library | [Toddle Support - Download and Import Units](https://support.toddleapp.com/en/articles/12538541-download-complete-units-and-import-units-with-more-flexibility) (vendor) |
| **2. Lesson Delivery** | Unit Flow tab arranges teaching content in hierarchical sections and sub-sections; interactive workbook for student engagement; assignments are created and distributed from within the unit | [Toddle Coda - Create and Manage Unit Teaching Content](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-create-and-manage-my-unit-teaching-content-as-an-educa-121) (vendor) |
| **3. Portfolio Documentation** | Teachers/students add evidence (photos, videos, voice notes, sketches, Google Drive/OneDrive links); tag posts to learning standards; evidence spans PYP through DP in one continuous portfolio | [Toddle Product Overview](https://www.toddleapp.com/product/product-overview) (vendor); [Toddle Student Portfolios](https://www.toddleapp.com/?p=9637) (vendor) |
| **3. Portfolio Documentation** | Evaluated worksheet responses can be added to portfolios individually or in bulk from the assignment view | [Toddle Support - Evaluate Worksheets](https://support.toddleapp.com/en/articles/9699405-how-to-evaluate-worksheets-as-an-educator-on-toddle) (vendor) |
| **4. Assessment & Grading** | Teachers grade students against learning standards in real-time from portfolio evidence; grades land in Toddle Gradebook organised by learning standard; rubrics and checklists available; MYP uses criterion-based 1-7 scale; Feedback & Grading Assistant (AI) claimed to make grading 80% faster | [Toddle Independent Schools](https://www.toddleapp.com/independent-schools/) (vendor); [Toddle AI](https://toddleapp.com/ai) (vendor) |
| **5. Progress Reporting** | Admin creates report templates and report sets (defining structure, timing, recipients); for multi-grading-period reports, scores pre-fill from gradebook; ATL skills pre-fill from gradebook for configured skills; teachers fill in unlocked reports; admin locks, then shares with families; attendance auto-populates if template uses automatic mode; AI Report Writing Assistant generates evidence-based comments | [Toddle Help - Multi-Grading Period Report](https://help.toddleapp.com/en/articles/10483526-how-can-i-create-a-multi-grading-period-report-as-a-school-administrator) (vendor); [Toddle Support - Enhanced Progress Reports](https://support.toddleapp.com/en/articles/10756726-enhanced-progress-reports-experience) (vendor) |
| **6. Family Communication** | Teachers post updates and portfolio evidence to families; families view in Toddle Family app or web portal; calendar shows holidays, conferences, events, assignments; Gradebook card shows academic performance across subjects; direct messaging to teachers; push notifications consolidated for multi-child families | [Apple App Store - Toddle Family](https://apps.apple.com/us/app/toddle-family/id1473392321); [Toddle Help - Family App](https://help.toddleapp.com/en/articles/8612344-how-to-navigate-toddle-on-the-app-as-a-family-member) (vendor) |

### Inferences
- The six flows form a connected pipeline: Planning > Teaching > Evidence Collection > Assessment > Reporting > Communication. This pipeline model is Toddle's core value proposition -- data entered at the planning stage cascades forward through assessment and into reports, reducing duplicate data entry.
- The progress reporting flow has a clear admin-teacher handoff: admins design templates and control the lock/share lifecycle, while teachers fill in content. This two-role workflow mirrors how IB schools actually operate, where coordinators or admins own the report card format and teachers own the content.
- The AI suite sits as an acceleration layer on top of each flow: Curriculum Design Assistant (planning), Assignment Builder (teaching), Feedback & Grading Assistant (assessment), Report Writing Assistant (reporting). This maps one AI tool to each major workflow.
- Portfolio is the connective tissue between assessment and reporting. Evidence tagged to standards in portfolios flows into the gradebook and then pre-fills progress reports. This tight coupling is a differentiator vs. platforms where portfolio and gradebook are separate systems.

### Gaps
- Exact navigation paths (click-by-click) for each flow could not be confirmed due to inability to access Toddle's help center pages directly (host blocked by network restrictions).
- Student-facing flows (submitting work, viewing feedback, using AI Tutors) are not documented in accessible sources.
- The family communication flow beyond the app (email notifications, SMS, web portal messaging) is not detailed.

---

## IB Programme of Inquiry (POI) Structure Mapped to IA: PYP vs. MYP vs. DP

### Takeaway
The POI is a PYP-specific construct -- a school-defined matrix of transdisciplinary themes x grade levels, with each cell containing a Unit of Inquiry. MYP and DP do not use a POI; instead they use subject-group-based unit planners with programme-specific assessment criteria. Toddle maps the POI as an interactive matrix view for PYP coordinators, while MYP/DP use a course-based unit planning model. This means the IA must branch at the programme level.

### Cited Findings

| Programme | IA Structure | Source |
|---|---|---|
| **PYP** | POI is a matrix: rows = grade levels (Early Years through Grade 5), columns = 6 transdisciplinary themes; each cell = one Unit of Inquiry with central idea, key concepts, lines of inquiry, related concepts, ATL skills, learner profile attributes | [IBO PYP](https://ibo.org/programmes/primary-years-programme/how-the-pyp-works/); [Prince William County POI](https://bucklandmillses.pwcs.edu/about_us/ib_pyp/bmes_poi_2024.pdf) |
| **PYP in Toddle** | Toddle provides a Programme of Inquiry matrix view; teams build and refine the POI collaboratively in real-time; planning insights show coverage of themes and concepts across grade levels | [Toddle Blog - Creating POI](https://toddleapp.com/learn/resource_post/creating-and-refining-your-poi) (vendor); [Toddle Coda - PYP Planning Insights](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-view-planning-insights-for-the-pyp-curriculum-301) (vendor) |
| **MYP** | Organised by 8 subject groups, not by transdisciplinary themes; units are created within subject-group courses; each unit uses an MYP unit planner with Key Concept, Related Concepts, Global Context, Statement of Inquiry, ATL skills; assessment uses four criteria per subject (A-D), each scored 1-8 | [IBO MYP Curriculum](https://ibo.org/programmes/middle-years-programme/curriculum/); [Houston ISD MYP](https://www.houstonisd.org/Page/197433) |
| **MYP in Toddle** | MYP planning insights available separately; criterion-based assessment with learning goals tagging; Service as Action tracking module | [Toddle Coda - MYP Planning Insights](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-view-planning-insights-for-the-myp-curriculum-303) (vendor); [Toddle MYP](https://www.toddleapp.com/myp) (vendor) |
| **DP** | 6 subject groups + DP Core (TOK, CAS, Extended Essay); unit planners follow Plan > Design & Implement > Reflect structure (also used in ManageBac); Internal Assessments (IAs) are a major tracking requirement; student workload management is critical | [IBO DP Curriculum](https://ibo.org/programmes/diploma-programme/curriculum/); [ManageBac DP Unit Plans](https://help.managebac.com/hc/en-us/articles/360018226251-Creating-IB-DP-CP-Unit-Plans) |
| **DP in Toddle** | DP Core tracking, IA progress monitoring, student workload management; planning insights for DP curriculum available | [Toddle Blog](https://www.toddleapp.com/learn/?p=25994) (vendor); [Toddle Coda - DP Planning Insights](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-view-planning-insights-for-the-dp-curriculum-304) (vendor) |

### Inferences
- The IA must branch at the programme selection level. A PYP teacher enters through a theme-based POI matrix, while an MYP teacher enters through a subject-group course list, and a DP teacher through subject-group courses plus DP Core components. These are fundamentally different navigation patterns serving the same platform.
- The POI matrix is a unique IA pattern with no parallel in general LMS platforms. It is a two-dimensional, school-authored, living document -- closer to a collaborative spreadsheet than a course catalog. This is why PYP schools cannot use Canvas or Google Classroom for curriculum planning.
- MYP's interdisciplinary unit requirement (at least one per year involving two or more subject groups) means the IA must support cross-course unit linking, which is an unusual navigation requirement.
- DP's IA is closest to a traditional LMS (course > unit > lesson > assessment) but with the addition of the DP Core as a parallel track and IA progress monitoring as a longitudinal tracking requirement.

### Gaps
- Exactly how Toddle handles the transition between PYP and MYP navigation models for continuum schools (where a coordinator oversees both) is not documented.
- Whether the POI matrix in Toddle is a read-only overview or a fully editable planning tool (can coordinators create/delete units from the matrix?) could not be confirmed.
- How the DP Core (TOK, CAS, EE) appears in Toddle's navigation hierarchy is not described in any accessible source.

---

## School Onboarding Flow

### Takeaway
Toddle's onboarding follows a guided, buddy-led implementation model with a claimed 3-4 week timeline. The process includes kickoff/planning, account setup and data migration, SIS integration, teacher training, and ongoing check-ins. The academic year transition is a structured admin workflow with status indicators and a draft-then-publish pattern.

### Cited Findings

| Finding | Source |
|---|---|
| Toddle assigns each school a "Toddle Buddy" (implementation specialist) who meets the team and builds a customised implementation plan | [Toddle Change Management](https://www.toddleapp.com/?p=25359) (vendor) |
| Implementation phases: kickoff and planning; mapping rollout to academic calendar; account setup, data migration, and integrations; ongoing check-ins and support | [Toddle Change Management](https://www.toddleapp.com/?p=25359) (vendor) |
| Toddle claims schools are fully ramped in 3-4 weeks; reports a 9.5/10 average onboarding rating across 2,500+ schools | [Toddle Change Management](https://www.toddleapp.com/?p=25359) (vendor) |
| Blog case study describes setting up a school in 4 weeks, noting the school was not starting from scratch (had an existing partnership) | [Toddle Blog - Set Up a School in 4 Weeks](https://www.toddleapp.com/learn/?p=23609) (vendor) |
| Academic year transition: admin uses a setup page with status indicators for each step; steps include mapping subjects to departments, setting grading periods, reviewing pre-created courses; changes remain in draft until "Complete setup" is pressed | [Toddle Coda - Academic Year Transition](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-transition-my-school-to-a-new-academic-year-using-todd-374) (vendor) |
| SIS integrations supported: PowerSchool, Blackbaud, Veracross, iSAMS, QuickSchools, Synergetic; student/teacher/family/course/enrollment data pull; two-way attendance and grades sync (Blackbaud) | [Toddle Help Center - SIS Integrations](https://help.toddleapp.com/en/articles/8702998-sis-integrations-supported-by-toddle) (vendor) |
| Edlink integration enables SSO and data sync for LMS/SIS interoperability | [Edlink - Toddle](https://ed.link/docs/providers/toddle/connecting) |
| Kognity (DP content platform) integration with Toddle documented as a setup step | [Kognity Help - Toddle Integration](https://intercom.help/kognity/en/articles/10770781-integrating-kognity-toddle) |
| By contrast, typical LMS migrations require running both old and new systems for 1-2 semesters | [D2L Blog](https://www.d2l.com/blog/lms-migration/) (vendor) |

### Inferences
- The 3-4 week claim is vendor-sourced and likely best-case. The blog case study itself notes the school was not starting from scratch. For a school migrating from ManageBac with years of curriculum data, the timeline would almost certainly be longer.
- The "Toddle Buddy" model is a high-touch onboarding approach that works for schools paying institutional licenses, but may not scale if Toddle pushes into the larger US public school market where thousands of schools need to onboard simultaneously.
- The academic year transition flow (draft > review > publish pattern) is a critical UX touchpoint: it is the moment when admins re-configure the entire school's data model, and mistakes here affect every teacher's experience for the year.
- SIS integration quality is a make-or-break factor for onboarding. If the data pull from PowerSchool or Blackbaud is clean, setup is fast; if manual data cleanup is needed, the 3-4 week timeline stretches significantly.

### Gaps
- No independent data on actual onboarding timelines (median, range) for schools migrating from ManageBac or other platforms.
- Curriculum data migration (importing existing unit plans, POI documents, assessment data) is not described in any accessible source. Only the SIS data sync is documented.
- Teacher training approach (self-serve, live workshops, async videos?) is not detailed beyond "implementation specialists handle migration and training."
- No information found on onboarding for the student or family personas specifically.

---

## Competitor IA Comparison: ManageBac, Canvas, Seesaw

### Takeaway
ManageBac uses a workspace-centric IA similar to Toddle but with a heavier admin orientation and programme-specific planner templates. Canvas uses a flat, module-based course structure with no built-in curriculum hierarchy. Seesaw uses a deliberately simplified, touch-first IA optimised for K-5 students. Each represents a different IA philosophy: ManageBac (IB-native, coordinator-centric), Canvas (general-purpose, instructor-centric), Seesaw (elementary-first, student-centric).

### Cited Findings

| Platform | IA Structure | Source |
|---|---|---|
| **ManageBac** | "My Workspace" is the starting page; Daily Calendar and Daily Timetable widgets; My Classes section lists classes with units and tasks; navigating to a class opens it with a Units tab | [ManageBac Help - Navigation](https://help.managebac.com/hc/en-us/articles/360019107751-Navigating-ManageBac-as-a-Teacher-Advisor-or-Administrator) |
| **ManageBac** | DP unit planner follows three-part structure: Plan, Design & Implement, Reflect; multiple teachers can edit different sections simultaneously (collaborative locking) | [ManageBac Help - DP Unit Plans](https://help.managebac.com/hc/en-us/articles/360018226251-Creating-IB-DP-CP-Unit-Plans) |
| **ManageBac** | Units are tied to subject and grade level; a teacher moving to a different DP level will not see the previous level's units | [ManageBac Help - Managing Units](https://help.managebac.com/hc/en-us/articles/360018799032) |
| **ManageBac** | Coordinators or admins configure unit planner templates in Settings > Programme Settings > Curriculum | [ManageBac Help - Navigation](https://help.managebac.com/hc/en-us/articles/360019107751) |
| **ManageBac** | One G2 reviewer describes ManageBac as "hard to navigate" | [G2 ManageBac Review](https://g2.com/products/managebac/reviews/managebac-review-7160826) |
| **Canvas** | Two main structural patterns: Modules (containers holding pages, assignments, quizzes, discussions, files, links) and Pages (web-like content pages); most courses use Modules as the primary navigation backbone | [UMN Canvas - Course Site Organization](https://canvas.umn.edu/courses/46797/modules/items/185489); [UChicago - Canvas Course Structure](https://academictech.uchicago.edu/2024/04/09/optimize-your-canvas-course-structure-for-seamless-navigation) |
| **Canvas** | Global navigation + course navigation (left sidebar); many institutions hide extra links so students navigate primarily through Modules | [SMC Canvas - Course Structure & Navigation](https://smccd.instructure.com/courses/15367/modules/items/377781) |
| **Canvas** | No built-in curriculum mapping, unit planning, or standards-alignment tools; curriculum planning is "left to each teacher's discretion" | [Ohio State Pressbooks](https://ohiostate.pressbooks.pub/6223ebook2018/?p=29) |
| **Canvas** | K-12-specific features: district-wide SIS sync, Blueprint courses (templates), Canvas Parent app, mastery gradebook; MasteryConnect (separate product) for standards-based assessment | [Canvas K-12](https://www.instructure.com/canvas-lms-k12) (vendor) |
| **Seesaw** | Interface designed for elementary: touch-friendly navigation, visual icons, minimal text, age-appropriate workflows for K-2 and K-5 | [Seesaw LMS Evaluation Guide](https://issuu.com/seesawlearning/docs/lms_evaluation_guide) (vendor) |
| **Seesaw** | Positions as "#1 LMS for elementary students" with intentional simplicity for early learners | [Seesaw Blog](https://seesaw.com/blog/the-1-lms-for-elementary-students-and-why-it-matters/) (vendor) |

### Inferences
- **ManageBac vs. Toddle IA:** Both use a workspace > class > unit hierarchy, but ManageBac's IA is more admin/coordinator-oriented (settings-driven planner configuration) while Toddle's appears more teacher-oriented (in-context planning with AI assistance). ManageBac's navigation has been criticised in reviews as "hard to navigate," suggesting an older, more complex UI -- this is likely a UX opening Toddle exploits with its more modern interface.
- **Canvas vs. Toddle IA:** Canvas is fundamentally flat (course > modules > items) with no built-in hierarchy for programmes, subject groups, or standards alignment. For IB schools, this means curriculum planning, standards mapping, and POI management must all happen outside the LMS, creating a fragmented toolchain. This is precisely the gap Toddle fills.
- **Seesaw vs. Toddle IA:** Seesaw's simplicity is its strength for K-2 but its limitation for structured IB programmes. It has no curriculum planning, no standards-based assessment framework, and no multi-programme support. However, its student-facing UX (visual, touch-first, minimal text) sets a benchmark for how early learners should interact with an LMS -- relevant for Toddle's PYP Early Years offering.
- The key IA difference: Canvas models a "course" as the top-level container (instructor-defined, flexible structure), while Toddle and ManageBac model a "programme" as the top-level container (IB-defined, structured hierarchy). This programme-first IA is what makes IB-specific platforms necessary.

### Gaps
- Full ManageBac navigation menu structure could not be accessed (help.managebac.com blocked by network restrictions). The comparison relies on search snippets from help articles.
- Seesaw's actual navigation structure (menus, sections, information hierarchy) was not found in any accessible source. Only marketing claims about "simplicity" were available.
- No side-by-side IA comparison from an independent source (e.g., an edtech analyst or UX researcher) was found.
- How any of these platforms handle multi-campus or school-group-level navigation is not documented in accessible sources.

---

## Toddle Navigation Usability: User Reviews

### Takeaway
Toddle's navigation is generally praised as intuitive by users, with ISTE's seal review calling usability "one of Toddle's strongest dimensions." However, recurring complaints include near-identical screens for blueprint vs. teacher courses (causing irreversible errors), frequent UI changes disrupting learned workflows, and difficulty finding the messaging feature. The learning curve is moderate -- simple for core tasks but steeper for advanced features.

### Cited Findings

| Finding | Source |
|---|---|
| ISTE found "usability to be one of Toddle's strongest dimensions"; noted clear left-hand navigation, streamlined action bar, and powerful search and filtering | [Toddle Quality Certifications](https://www.toddleapp.com/quality-edtech-certifications/) (vendor, citing ISTE) |
| Users can customise dashboard by showing/hiding widgets, toggling between compact and spacious views | [ISTE Seal Findings 2025](https://cms-live-media.iste.org/iste-seal/reports/Toddle_Official_FindingsReport_September2025.pdf) |
| G2 reviewer: "Toddle's ease of navigation, finding tasks, and entering grades and assignments quickly won me over" | [G2 Toddle Pros/Cons](https://www.g2.com/products/toddle/reviews?qs=pros-and-cons) |
| SourceForge reviewer: "keyboard shortcuts are a fantastic touch for power users" | [SourceForge Toddle](https://sourceforge.net/software/product/Toddle-App/) |
| Capterra reviewer complaint: "screens for blueprint courses and teacher courses look nearly identical, which can lead to irreversible errors" | [Capterra Toddle](https://www.capterra.com/p/251547/Toddle/) |
| Capterra reviewer: "frequent interface changes make it hard to keep track of workflows" | [Capterra Toddle](https://www.capterra.com/p/251547/Toddle/) |
| Software Advice reviewer: "navigating between sections can occasionally be time-consuming" | [Software Advice Toddle](https://www.softwareadvice.com/product/503683-Toddle/) |
| Capterra reviewer: messaging feature "is hard to find" | [Capterra Toddle](https://www.capterra.com/p/251547/Toddle/) |
| Toddle Family app reviews: recurring complaints about app crashes after updates and limitation of one parent contact per child | [Apple App Store - Toddle Family](https://apps.apple.com/us/app/toddle-family/id1473392321) |
| Toddle overall G2 rating: 4.7/5 from 64 reviews; Capterra: 4.7/5 from 43 reviews | [G2 Toddle](https://www.g2.com/products/toddle/reviews); [Capterra Toddle](https://www.capterra.com/p/251547/Toddle/) |

### Inferences
- The "blueprint vs. teacher course" confusion is an IA problem, not just a UI problem. If two structurally different objects (template and instance) look identical, the system is failing to communicate the user's context. This is a high-priority design issue because errors are described as "irreversible."
- Frequent UI changes suggest Toddle is iterating rapidly (consistent with their Demo Day cadence), but this creates a usability tax on existing users. Schools need stability -- they train teachers once per year and cannot retrain mid-semester.
- Messaging being "hard to find" suggests it may be deprioritised in the navigation hierarchy. For a platform that claims family communication as a core module, this is a significant IA misalignment.
- The 4.7/5 ratings on both G2 and Capterra are strong relative to competitors (ManageBac 4.5, Canvas 4.5, Schoology 4.4), suggesting Toddle's UX is a genuine competitive advantage despite the noted issues.

### Gaps
- No task-completion-time data or formal usability study results are publicly available.
- Review volume is modest (64 G2, 43 Capterra), so individual negative reviews carry disproportionate weight.
- No data on usability specifically for the coordinator or admin personas -- most reviews appear to be from teachers.
- The ISTE Seal findings report could not be fully accessed due to network restrictions; only snippets from search results and Toddle's own summary are available.
