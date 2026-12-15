# Toddle Product Design Brief

## Summary

Toddle is a unified K-12 teaching-and-learning platform spanning curriculum planning, assessment, portfolios, progress reporting, family communication, and AI — built for IB schools (2,500+ schools, 200,000+ educators across 100+ countries) and expanding into Cambridge, American, and national curricula ([Toddle Homepage](https://www.toddleapp.com/)). It sells in three tiers — Planning Pro, Essentials, Ultimate — with AI features and the Communications Hub gated to the top tier ([Toddle Pricing](https://www.toddleapp.com/pricing)). The central design challenge is serving three personas with fundamentally different interaction models (teachers planning in documents, coordinators monitoring in dashboards, parents consuming in a mobile feed) across four IB programmes with structurally incompatible information architectures (PYP's theme-first POI matrix vs. MYP/DP's subject-first course hierarchy), while closing the DP feature gap against ManageBac's entrenched ecosystem. For competitive context, see the companion [Toddle competitor landscape](/home/user/design-knowledge-base/reports/Toddle competitor landscape.md).

---

## Three personas

| Persona | Mental model | Core JTBD | Key context |
|---|---|---|---|
| IB Classroom Teacher | Thinks in units of inquiry (PYP) or unit plans (MYP/DP) — planning starts from big ideas and works down to daily activities; expects the platform to know IB structure (ATL skills, key concepts, learner profile) without manual configuration | "Reduce the administrative overhead of IB-aligned planning, evidence capture, and assessment so I can focus on teaching" | Time-poor: IB adds a documentation layer (learner profile, ATL, conceptual understandings) on top of standard planning ([IBO TALIS](https://www.ibo.org/globalassets/new-structure/research/pdfs/talis-research-summary-eng.pdf)). High turnover at international schools means many teachers are new to IB each year. Only 18% of faculty explore advanced LMS features ([Anthology](https://www.dlt.com/sites/default/files/resource-attachments/2025-08/HE-Anthologys-2025-Thrive-Faculty-Survey.pdf)). Primary device: laptop for planning, tablet for classroom evidence capture, phone for parent messages. |
| IB Programme Coordinator (PYP/MYP/DP) | Sees the platform as an evidence system for IB compliance — the IB's Standards and Practices evaluation is a high-stakes event every 5 years; evaluates tools by how much manual follow-up they eliminate | "Ensure curriculum coherence across my programme and generate IB-ready evaluation evidence without manually compiling documents" | Pedagogical leader mandated by the IB for each programme ([IGBIS Job Description](https://igbis.edu.my/wp-content/uploads/2025/10/Job-Description-SS-MYP-Coordinator.pdf)). Most likely internal champion for Toddle adoption. Needs visibility across all teachers' planning. Desktop-primary. Reports to principal; serves as bridge between IB Geneva and teachers. |
| Parent / Family Member | Expects a consumer-grade mobile experience (Instagram/WhatsApp); wants a window into the child's school day, not a productivity tool; often unfamiliar with IB pedagogy | "See what my child is learning and understand their progress without navigating complex school systems" | Overwhelmingly mobile-first. Linguistically diverse: language differences are a major barrier to school-home connection ([ERIC](https://files.eric.ed.gov/fulltext/EJ1472966.pdf)). Toddle Family app rated **2.1/5** on US App Store from 46 ratings ([Apple App Store](https://apps.apple.com/us/app/toddle-family/id1473392321)). Complaints: crashes on notification tap, unreliable notifications, one-parent-per-child limit at some schools. |

**Purchasing:** The coordinator identifies the need and evaluates options; the Head of School approves budget. Only 38% of teachers are consulted during selection ([ISTE](https://iste.org/blog/experts-weigh-in-on-the-ed-tech-purchasing-process)). Schools typically pilot at PYP, then expand to MYP and DP — making PYP the "front door" to school-wide deals ([KiwiBee](https://kiwibee.io/en/blog/best-managebac-alternatives-international-schools)). Multi-campus school groups centralize purchasing at a regional level ([Toddle School Groups](https://www.toddleapp.com/?p=3271)). Migration from ManageBac requires 1-2 semesters of parallel-run and significant change management ([D2L](https://www.d2l.com/blog/lms-migration/)).

---

## Information architecture

**Content hierarchy:**

```
Organisation / School Group
  └── School
       └── Programme (PYP / MYP / DP / CP)
            ├── [PYP path] Transdisciplinary Theme > Unit of Inquiry > Lesson > Evidence
            └── [MYP/DP path] Subject Group > Course > Unit > Lesson/Task > Assessment > Evidence
```

PYP branches at the programme level into a theme-first structure (6 transdisciplinary themes: Who We Are, Where We Are in Place and Time, How We Express Ourselves, How the World Works, How We Organise Ourselves, Sharing the Planet); MYP uses 8 subject groups; DP uses 6 subject groups plus the DP Core (TOK, CAS, Extended Essay) as a parallel track ([IBO PYP](https://ibo.org/programmes/primary-years-programme/how-the-pyp-works/); [IBO MYP](https://ibo.org/programmes/middle-years-programme/curriculum/); [IBO DP](https://ibo.org/programmes/diploma-programme/curriculum/)). The IA must branch at programme selection — this is not a theming difference but a structural one. The POI is a two-dimensional matrix (grade levels x themes) with no parallel in general LMS platforms; it is closer to a collaborative spreadsheet than a course catalog.

### Teacher top-level
Entry point: Home dashboard with customizable widgets (compact/spacious toggle). Left-hand collapsible menu leads to Class > Planning (Unit, Lesson, Weekly, Yearly), Teaching (Assignments, Workbook), Assessment (Gradebook, Rubrics), Portfolios, Progress Reports ([Toddle Help Center](https://help.toddleapp.com/en/collections/9393725-planning)). PYP teachers navigate via the POI matrix, then drill into individual units; MYP/DP teachers navigate via course list > unit list. The unit planner has four tabs: Planner, Unit Flow, Evidencing, Reflections ([Toddle Support](https://support.toddleapp.com/en/articles/11494205-a-revamped-unit-planning-experience)). Keyboard shortcuts are available for power users ([SourceForge](https://sourceforge.net/software/product/Toddle-App/)).

Design recommendation: surface today's classes with status indicators (pending submissions, upcoming assessments) at dashboard top-left, following F-pattern scanning behavior. Group by class period first, then drill to individual students — teachers managing 100+ students need chronological class grouping on the home screen ([UX Design CC](https://uxdesign.cc/its-all-about-the-pace-a-case-study-in-product-design-for-classroom-teachers-c045695ada96)).

### Coordinator top-level
Entry point: Curriculum analytics at class, grade, whole-school, and district level; planning insights available separately for PYP, MYP, and DP curricula ([Toddle Curriculum Planning](https://www.toddleapp.com/product/curriculum-planning); [Toddle Coda](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-view-planning-insights-for-the-myp-curriculum-303)). PYP coordinators additionally access the Programme of Inquiry matrix view with real-time collaborative editing ([Toddle Blog](https://toddleapp.com/learn/resource_post/creating-and-refining-your-poi)). **ManageBac** comparison: "My Workspace" with Daily Calendar and Daily Timetable widgets, then My Classes with units and tasks; Curriculum Overview with Unit Calendar timeline; described by a G2 reviewer as "hard to navigate" ([ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360019107751); [G2](https://g2.com/products/managebac/reviews/managebac-review-7160826)).

Design recommendation: the coordinator's dashboard must show planning completion rates and standards coverage gaps as the primary visualizations — these are the data points that drive IB evaluation readiness. Cap at 6 visualizations per screen group. Export must be robust: IB evaluation documentation often needs to be shared as PDFs or printed.

### Parent top-level
Entry point: Toddle Family app home screen with Calendar card, Gradebook card, Messaging card, and Notifications tab ([Toddle Help Center](https://help.toddleapp.com/en/articles/8612344-how-to-navigate-toddle-on-the-app-as-a-family-member)). Web portal also available. One app for families with children across programmes (PYP through DP) — a differentiator against **ManageBac**, which historically treated each programme somewhat separately ([Toddle Blog](https://www.toddleapp.com/learn/?p=25994)). Family app access is restricted to schools on Toddle's premium plan ([Apple App Store](https://apps.apple.com/us/app/toddle-family/id1473392321)).

Design recommendation: portfolio feed should be the default view (not calendar) — parents check in to see what their child did today, and the portfolio is Toddle's most parent-visible differentiator. IB terminology (ATL, transdisciplinary themes) must be translated into plain language in every parent-facing context. The app experience must feel like a consumer app: fast, visual, reliable push notifications. Asia-Pacific accounts for 58% of international schools ([ISC Research](https://iscresearch.com/the-international-schools-market-in-2025/)), spanning both high-bandwidth urban schools and lower-bandwidth contexts — progressive loading (text first, images as available, video as optional) is essential.

---

## Core flows

Toddle's six flows form a connected data pipeline: Planning > Teaching > Evidence Collection > Assessment > Reporting > Communication. Data entered at the planning stage cascades forward — portfolio evidence feeds into the gradebook, the gradebook pre-fills progress reports, and reports are shared through the family channel. This pipeline model is Toddle's core value proposition: it eliminates duplicate data entry. The AI suite sits as an acceleration layer with one named tool per flow stage.

### 1. Unit planning (Teacher + Coordinator)
Teachers navigate to Class > Planning > Unit Planning; create or import a unit (from previous year, Toddle Community library, or school's shared library — imports copy everything except reflections) ([Toddle Support](https://support.toddleapp.com/en/articles/12538541-download-complete-units-and-import-units-with-more-flexibility)). The unit planner has four tabs: Planner (set goals, design assessments), Unit Flow (arrange content in hierarchical sections/sub-sections), Evidencing (link evidence to learning goals), Reflections (import/write reflections) ([Toddle Support](https://support.toddleapp.com/en/articles/11494205-a-revamped-unit-planning-experience)). AI Curriculum Design Assistant generates draft plans from course context. Coordinators view planning completion across all teachers via analytics.

**ManageBac** benchmark: single-page scrollable document planner with inline editing, "Unit Outline" progress sidebar, and @Mention for collaboration; real-time editing indicators show when others are editing a section. Strength is continuity; weakness is unwieldiness for large units ([ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360045550971); [ManageBac Blog](https://managebac.com/blog/meet-new-improved-myp-managebac)). Standards selection uses Subject + Grade filtering; schools can upload their own standards ([ManageBac MYP](https://help.managebac.com/hc/en-us/articles/360018800532)).

Design recommendation: offer a view-switcher on the same planning data — document view for deep authoring, timeline view for scope-and-sequence (like ManageBac's Unit Calendar), kanban view for lesson staging (plan > prepare > teach > review). No competitor provides all three views on the same data, and different tasks demand different views. The timeline view should support filtering by subject, teacher, or transdisciplinary theme, and highlight standards coverage gaps.

### 2. Classroom evidence capture (Teacher, mobile/tablet)
Teachers capture photos, videos, voice notes, and sketches during classroom activities; tag evidence to learning outcomes; evidence flows into student portfolios. Google Drive and OneDrive links can also be embedded. Evaluated worksheet responses can be added to portfolios individually or in bulk from the assignment view ([Toddle Product Overview](https://www.toddleapp.com/product/product-overview); [Toddle Support](https://support.toddleapp.com/en/articles/9699405-how-to-evaluate-worksheets-as-an-educator-on-toddle)). The portfolio spans PYP through DP in one continuous record — a differentiator against platforms that silo evidence by programme.

**Seesaw** benchmark: "capture anything" simplicity with multimodal input (photo, video, voice, drawing, text, PDFs, links) organized in student folders with sub-folders by theme — but no standards linkage. **97%** of teachers say Seesaw helps capture evidence of learning over time (vendor claim) ([Seesaw Digital Portfolios](https://seesaw.com/?p=262)). **Educa** benchmark: camera writes directly into learning record with dictation support, designed to capture learning while teachers are with children ([Educa Help Center](https://help.geteduca.com/en/articles/8681821-mobile-web-experience-for-teachers)). **Brightspace** pattern: student captures > teacher approves > moves into portfolio with commentary — a sensible gate for PYP early years ([THE Journal](https://thejournal.com/Articles/2017/06/07/D2L-Brings-Brightspace-LMS-to-All-of-K12.aspx)).

Design recommendation: mobile app must open to a camera/capture mode, not a miniaturized desktop interface. Every extra tap costs attention that belongs to students. Queue captures for offline sync — 87% of educators use personal devices in teaching ([K-12 Dive](https://www.k12dive.com/spons/87-of-educators-use-personal-devices-in-teaching-the-next-great-11-inves/874989/)), and classroom Wi-Fi is not always reliable. Add voice-to-text for anecdotal notes tagged to a student's portfolio. Consider a capture > teacher-approve > publish flow for PYP Early Years.

### 3. Assessment and grading (Teacher)
Teachers grade against learning standards from portfolio evidence; grades populate the Toddle Gradebook organized by learning standard. MYP uses criterion-based assessment (four criteria A-D per subject, each scored 1-8). External grade import is supported for NWEA MAP, NAPLAN, and PAT. Cross-subject student performance views and student workload management (cross-subject insights) are available ([Toddle Independent Schools](https://www.toddleapp.com/independent-schools/); [Toddle Help Center](https://help.toddleapp.com/en/articles/9964599-how-can-i-view-student-performance-across-all-subjects)). AI Feedback & Grading Assistant claims **80% faster grading** ([Toddle AI](https://toddleapp.com/ai)). The GrowHall integration adds IB DP exam-style question banks with full mark schemes and examiner-style feedback, priced EUR 25-120/student/year separately ([Toddle DP](https://www.toddleapp.com/dp/); [GrowHall Pricing](https://www.growhall.com/pricing/)).

**Canvas SpeedGrader** benchmark: rubric displayed inline alongside student submission; AI-generated rubric creation and AI-assisted grading suggestions available as an add-on ([UWM Canvas](https://kb.uwm.edu/154050)). **ManageBac** benchmark: IB-aligned rubrics with automatic grade calculations per MYP/DP criteria; recently shipped standards-based grading enhancements ([ManageBac Blog](https://managebac.com/blog/standards-based-grading-enhancement)). **Kuraplan** benchmark: rubric appears alongside student work, click through criterion levels to grade, score auto-calculated ([Kuraplan Blog](https://www.kuraplan.com/ie/blog/free-rubric-creators)).

Design recommendation: the gradebook must show a matrix (students as rows, criteria as columns, color-coded achievement levels) for IB criterion-referenced assessment. Rubric must appear alongside student work (split-pane, not modal); AI suggestions should surface in a sidebar with a review-before-insert pattern. Show provenance: "Generated from your PYP unit plan" with a citation indicator. Missing or low-scoring work should be "clearly and visually identified" ([CT State DOE](https://portal.ct.gov/-/media/sde/mbl/documents/gsp_selecting_online_grading_reporting_system-ahcomments-june-18.pdf)).

### 4. Progress reporting (Admin + Teacher + Parent)
Admin creates report templates and report sets, defining structure, timing, and recipients. For multi-grading-period reports, scores pre-fill from the gradebook; ATL skills pre-fill from the gradebook for configured skills; attendance auto-populates if the template uses automatic mode. Teachers fill in unlocked reports; admin locks, then shares with families. AI Report Writing Assistant generates evidence-based narrative comments ([Toddle Help Center](https://help.toddleapp.com/en/articles/10483526-how-can-i-create-a-multi-grading-period-report-as-a-school-administrator); [Toddle Support](https://support.toddleapp.com/en/articles/10756726-enhanced-progress-reports-experience)). This two-role workflow (admin owns format, teachers own content) mirrors how IB schools actually operate.

Design recommendation: the admin-teacher handoff (template design > teacher fills > admin locks > share) must have clear state indicators at every stage. A four-state model (draft / in-progress / locked / shared) should be visible at both the individual report and the report-set level. The coordinator must see at a glance which teachers have not yet completed their comments. The most common AI use case in K-12 is assessment creation ([Classroom Writer](https://www.classroomwriter.com/blog/ai-tools-k-12-integrating-ai-tools-k12-curriculum)); report writing is the second-highest-value AI opportunity because it touches every teacher, every term.

### 5. Family communication (Teacher + Parent)
Teachers post updates and portfolio evidence to families; parents view in the Toddle Family app or web portal. The Family app home screen shows Calendar, Gradebook, and Messaging cards plus a Notifications tab. Gradebook card shows academic performance across subjects; direct messaging enables one-on-one teacher conversations; push notifications are consolidated for multi-child families. School-wide announcements, school calendars, and policies are also surfaced ([Apple App Store](https://apps.apple.com/us/app/toddle-family/id1473392321); [Toddle Help Center](https://help.toddleapp.com/en/articles/8612344-how-to-navigate-toddle-on-the-app-as-a-family-member)).

**Seesaw** and **ClassDojo** benchmark: auto-translate messages into 100-130+ languages ([GetApp](https://www.getapp.com/education-childcare-software/a/seesaw/); [ClassDojo](https://www.classdojo.com/districts/roles/)). A study of 157 international school participants found parents in classrooms using mobile communication apps (Bloomz, ClassDojo, Seesaw) generally perceived their involvement motivations positively ([ProQuest](https://www.proquest.com/docview/2320976294)).

Design recommendation: message translation is non-negotiable for international schools with multilingual parent populations. Even imperfect auto-translation of teacher-to-parent messages would meaningfully increase engagement. The Family app's **2.1/5** rating must be treated as a business-critical UX issue — notification reliability, crash-free updates, and multi-guardian access are prerequisites before adding features. Parents who find the app unreliable will default to WhatsApp, creating a shadow communication channel the school cannot control or archive ([GHEA21](https://ghea21.bard.edu/media/osun-assets/user-assets/documents/Low%20Bandwidth%20Best%20Practices%202.17.26-edit.pdf)).

### 6. School onboarding and new-to-IB teacher experience (Admin + Coordinator + Teacher)
Toddle assigns each school a "Toddle Buddy" (implementation specialist) who meets the team and builds a customized implementation plan. Phases: kickoff and planning > mapping rollout to academic calendar > account setup, data migration, and SIS integrations > ongoing check-ins. Toddle claims schools are fully ramped in **3-4 weeks** with a **9.5/10** average onboarding rating (vendor claim — likely best-case; a school migrating from ManageBac with years of data would take longer) ([Toddle Change Management](https://www.toddleapp.com/?p=25359); [Toddle Blog](https://www.toddleapp.com/learn/?p=23609)). SIS integrations supported: PowerSchool, Blackbaud, Veracross, iSAMS, QuickSchools, Synergetic; two-way attendance and grades sync for Blackbaud ([Toddle Help Center](https://help.toddleapp.com/en/articles/8702998-sis-integrations-supported-by-toddle)).

Academic year transition: admin uses a setup page with status indicators; steps include mapping subjects to departments, setting grading periods, reviewing pre-created courses; changes remain in draft until "Complete setup" is pressed ([Toddle Coda](https://coda.io/@arti-gupta/toddle-2-0-help-center-content/how-can-i-transition-my-school-to-a-new-academic-year-using-todd-374)).

The new-to-IB teacher is a recurring onboarding challenge every school year. International schools have high teacher turnover (typical 2-3 year contracts), and IB teachers new to the framework face challenges with planning workload and adaptation to new pedagogical expectations ([ULEAM Repository](https://repositorio.uleam.edu.ec/bitstream/123456789/12197/1/ULEAM-POSG-PINE-24.pdf)). Toddle reviewers note the platform "can be overwhelming for new users" ([Capterra](https://www.capterra.com/p/251547/Toddle/)).

Design recommendations:
- The blueprint-vs.-teacher-course confusion noted in reviews ("screens look nearly identical, leading to irreversible errors" — [Capterra](https://www.capterra.com/p/251547/Toddle/)) is a critical IA failure. Templates and instances must be visually distinct in every context — different background color, persistent label, or structural chrome.
- Progressive disclosure for new users: do not front-load every feature. The platform must function as both a productivity tool and an IB onboarding aid, with built-in guidance, tooltips, and plain-language explanations of IB concepts within the planning interface.
- The AI Curriculum Design Assistant is well-positioned to help new-to-IB teachers if it includes IB pedagogical scaffolding (explaining why a central idea needs key concepts, what global contexts mean) alongside content generation.

---

## Design specifications

| Dimension | Recommendation | Benchmark |
|---|---|---|
| Typography | Humanist sans-serif (Plus Jakarta Sans or Inter) for teacher/admin UI; rounded variant (e.g., Mikado) for PYP student-facing interfaces. Rem-based scale. No responsive type resizing needed if base scale is well-chosen. Platform Neutral palette: 900-weight for headings, 800 for body. | **Khan Academy** Wonder Blocks uses Plus Jakarta Sans, medium weight, with rem-based font tokens ([Wonder Blocks Changelog](https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-tokens@16.1.0/CHANGELOG.md)). **Discovery Education** Comet uses Proxima Nova (regular, italic, bold); Droid Serif for content products; Mikado-chan paired with Proxima Vara for younger students ([Comet Typography](https://comet.discoveryeducation.com/visual-language/typography.html); [Discovery Education Design](https://design.discoveryeducation.com/design-1)). |
| Color system | Tokenized design system with three token domains (Core, Learning, Component) and four semantic layers per domain: Background, Border, Foreground, Shadow. Programme-specific accent colors to distinguish PYP, MYP, DP contexts at a glance. 60% neutral background / 30% secondary (cards, sections) / 10% primary brand accent. Cool neutral gray scale for structure; named hues for feedback states (success, error, warning). Inline error should be high-contrast (e.g., Discovery Education's #B42818). | **Khan Academy** Wonder Blocks exports: `semanticColor`, `sizing`, `border`, `boxShadow`, `font`, `breakpoint` tokens ([GitHub Wonder Blocks](https://www.github.com/Khan/wonder-blocks)). **Discovery Education** Comet: cool "slates" gray, named hues (Azure, Emerald, Midnight, Orchid) ([Comet Color](https://comet.discoveryeducation.com/visual-language/color.html)). 60-30-10 rule validated for educational apps ([ArXiv FEAD](https://arxiv.org/html/2412.06793v1)). |
| Spacing | 8px base grid for teacher/admin interfaces; 4px sub-grid for dense data views (gradebook, analytics). The competing density needs — information-dense teacher planning views vs. child-friendly student interfaces — require two spacing modes within one system. | Figma EdTech workflow: build color, type, spacing, and elevation as design variables before designing screens ([Figma Community](https://forum.figma.com/showcase-your-work-14/designing-a-distraction-free-learning-flow-for-an-education-app-our-figma-process-lessons-learned-56460)). **CZI Education Design System** publishes open-source design tokens for color and sizing as `@chanzuckerberg/eds` ([CZI EDS](https://cdn.jsdelivr.net/npm/@chanzuckerberg/eds@19.2.0/README.md)). |
| Accessibility | WCAG 2.1 AA minimum; aim for AAA on body text. RTL and CJK character set support (critical for schools in UAE, East Asia). Light, dark, and high-contrast modes. Screen reader support, keyboard navigation, sufficient color contrast, text resizing. | Required by many school procurement rubrics and by law in some jurisdictions. **Canvas** maintains a documented VPAT and WCAG 2.1 AA compliance. Emerging research on how typographic choices sustain attention in educational contexts ([ResearchSquare](https://www.researchsquare.com/article/rs-9569484)). |
| Dashboard density | Max 6 visualizations per group. Most urgent items (today's classes, pending feedback) at top-left. Role-aware default widgets: teacher sees class agenda, coordinator sees coverage gaps, leader sees school analytics. Customizable: users can add/remove widgets and toggle between compact and spacious views. | **Canvas** 2026 dashboard update: draggable widgets (To-Do, Recent Grades, Progress Overview, Inbox) for students ([Conroe ISD](https://kb.conroeisd.net/kb/personalizing-the-canvas-dashboard-with-student-widgets)). F-pattern scanning: users start across the top, then down the left side — most critical content belongs top-left ([Nielsen Norman Group](https://www.nngroup.com/)). |
| Mobile patterns | Teacher mobile: capture-first (camera/voice note), not planning-first. Group by class period on home screen. Offline queue for evidence capture. Dictation support for anecdotal notes. Parent mobile: portfolio feed as default view; progressive image loading; reliable push notifications. | **Educa**: camera writes directly into learning record with dictation ([Educa Help Center](https://help.geteduca.com/en/articles/8681821-mobile-web-experience-for-teachers)). **Google Classroom**: mobile student selector designed for phone/tablet from the start ([Google Blog](https://blog.google/products-and-platforms/products/education/mobile-apps-mobile-teachers-classroom/)). Teacher mobile apps should favor visual simplicity and what matters on the go ([UX Design CC](https://uxdesign.cc/its-all-about-the-pace-a-case-study-in-product-design-for-classroom-teachers-c045695ada96)). |
| AI patterns | Review-before-insert modal for all AI-generated content. Provenance indicators ("Generated from your MYP unit plan"). Progressive disclosure: start with low-stakes uses (rubric descriptors), advance to full generation (unit plans). Teacher-facing AI should use inline/contextual patterns (sidebar), not chat windows. Student-facing AI (Tutors) uses conversational chat. Five named tools map one AI tool per workflow: Curriculum Design (planning), Assignment Builder (teaching), Feedback & Grading (assessment), Report Writing (reporting), AI Tutors (student practice). | Vendor consensus: real-time preview modal for AI suggestions ([GetMagicBox](https://www.getmagicbox.com/?p=14313)). **Articulate 360**: inline text generation described as "the most intuitive" AI pattern ([Articulate Community](https://community.articulate.com/discussions/ai-cohort-q1-2026/week-1-discussion/1248558/replies/1252353)). 43% of teachers cite curriculum fit as AI barrier; "Does the AI work from our curriculum, or from the open internet?" is the key question ([Flint K12](https://flintk12.com/blog/is-your-ai-aligned-to-your-curriculum); [ITG Solutions](https://www.itgsolutions.com/ai-in-k-12-education-why-curriculum-aware-ai-wins/)). |

---

## Feature inventory

Status: ✅ Confirmed (vendor docs/reviews) · 🔶 Inferred (competitor parity, likely exists) · ❌ Gap (competitor has it, Toddle does not confirm)

**Curriculum Planning (Planning Pro+)**

| Feature | Status | Tier |
|---|---|---|
| Curriculum maps (whole-school, grade, subject) | ✅ | Planning Pro |
| Yearly / course planning | ✅ | Planning Pro |
| Unit planning with templates | ✅ | Planning Pro |
| Lesson planning + weekly planning | ✅ | Planning Pro |
| Curriculum analytics (alignment, pacing, coverage) | ✅ | Planning Pro |
| Standards library (IB, Common Core, NGSS, 100+ countries) | ✅ | Planning Pro |
| Custom standards upload | ✅ | Planning Pro |
| Collaborative planning (multi-teacher) | ✅ | Planning Pro |
| POI builder (PYP) | ✅ | Planning Pro |
| PYP Exhibition Planner | ✅ | Planning Pro |
| Accreditation management | ✅ | Planning Pro |
| Multi-view planner (document + timeline + kanban) | ❌ | — |

**Teaching & Assessment (Essentials+)**

| Feature | Status | Tier |
|---|---|---|
| Assignments and feedback | ✅ | Essentials |
| Interactive workbook | ✅ | Essentials |
| Rubrics and checklists | ✅ | Essentials |
| Formative + summative assessment | ✅ | Essentials |
| Integrated gradebook (by learning standard) | ✅ | Essentials |
| External grade import (NWEA MAP, NAPLAN, PAT) | ✅ | Essentials |
| Cross-subject student performance view | ✅ | Essentials |
| Student workload management | ✅ | Essentials |
| IBDP exam-style question bank (Toddle Library) | ✅ | Essentials |
| Discussion boards / forums | ❌ | — |
| Peer review workflows | ❌ | — |
| Question bank item analysis | ❌ | — |
| MasteryConnect-style benchmark testing | ❌ | — |

**Student Portfolios**

| Feature | Status | Tier |
|---|---|---|
| Multimodal evidence (photo, video, voice, sketch) | ✅ | Essentials |
| Google Drive / OneDrive embedding | ✅ | Essentials |
| Continuous portfolio spanning PYP–DP | ✅ | Essentials |
| Family viewing, liking, commenting | ✅ | Essentials |
| CAS portfolio with eCoursework submission to IBIS | ❌ | — |
| CAS tracking with coordinator approval | ❌ | — |
| Offline evidence capture and sync | ❌ | — |

**Progress Reports (Essentials+)**

| Feature | Status | Tier |
|---|---|---|
| Report cards with gradebook pre-fill | ✅ | Essentials |
| ATL skills auto-population | ✅ | Essentials |
| Attendance auto-population | ✅ | Essentials |
| Admin template → teacher fill → lock → share workflow | ✅ | Essentials |
| Multi-curricula report cards (IB + IGCSE + national) | ❌ | — |

**Family Communication (Ultimate)**

| Feature | Status | Tier |
|---|---|---|
| 1:1 messaging | ✅ | Ultimate |
| Group channels | ✅ | Ultimate |
| School-wide announcements | ✅ | Ultimate |
| Family mobile app (iOS + Android) | ✅ | Ultimate |
| One app for multi-programme families | ✅ | Ultimate |
| Message translation (100+ languages) | ❌ | — |
| Multiple guardian accounts per child | ❌ | — |

**AI Suite (Ultimate)**

| Feature | Status | Tier |
|---|---|---|
| Curriculum Design Assistant | ✅ | Ultimate |
| Report Writing Assistant | ✅ | Ultimate |
| Assignment Builder | ✅ | Ultimate |
| Feedback & Grading Assistant | ✅ | Ultimate |
| AI Tutors (student-facing) | ✅ | Ultimate |
| AI behaviour incident report writing | ✅ | Ultimate |
| AI early-warning / at-risk identification | ❌ | — |

**Operations & Integrations**

| Feature | Status | Tier |
|---|---|---|
| Attendance (daily, period, rotation) | ✅ | Essentials |
| Timetable and calendar | ✅ | Essentials |
| Behaviour management | ✅ | Essentials |
| SIS integrations (6: PowerSchool, Blackbaud, Veracross, iSAMS, QuickSchools, Synergetic) | ✅ | All |
| SSO/rostering (Clever, ClassLink) | ✅ | All |
| Productivity (Google Drive, MS 365, Zoom, Meet) | ✅ | All |
| Turnitin, H5P, Lex | ✅ | All |
| IBIS exam registration | ✅ | All |
| LTI 1.3 support | ❌ | — |
| OneRoster compliance | ❌ | — |
| IB Observer Mode for evaluation visits | ❌ | — |
| WCAG 2.1 AA compliance documentation | ❌ | — |

---

## Competitive gap analysis

### Teacher priorities
| Priority | Gap | Competitor benchmark |
|---|---|---|
| Critical | Message translation for multilingual parent communication | **Seesaw** (100+ languages), **ClassDojo** (130-190 languages) ([GetApp](https://www.getapp.com/education-childcare-software/a/seesaw/); [ClassDojo](https://www.classdojo.com/districts/roles/)) |
| Critical | Offline capture and sync for classroom evidence | **Quick Key** operates without network connection ([Quick Key App](https://apps.apple.com/us/app/-/id686229501)); no K-12 LMS has robust offline mode |
| High | Multi-view planning (document + timeline + kanban on same data) | **ManageBac** offers document + timeline views separately ([ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360018800612)); no competitor unifies all three |
| High | Voice-to-text anecdotal notes tagged to student portfolio | **Educa** supports dictation into learning records ([Educa Help Center](https://help.geteduca.com/en/articles/8681821-mobile-web-experience-for-teachers)) |

### Coordinator priorities
| Priority | Gap | Competitor benchmark |
|---|---|---|
| Critical | CAS portfolio with eCoursework submission to IBIS | **ManageBac** drag-and-drop IBeC tagging with background transfer ([ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/58325028625049)) |
| Critical | IB Observer Mode for evaluation visits | **ManageBac** integrates with IB Concierge ([ManageBac](https://www.managebac.com/?p=146478)) |
| High | Early-warning analytics (at-risk student identification) | **PowerSchool** investing heavily; 71% of district leaders value this ([PowerSchool EdTech Pulse 2026](https://pages.powerschool.com/rs/387-SBG-541/images/2026-K12-EdTech-Pulse.pdf)) |
| High | Multi-curricula report cards (IB + IGCSE + national in one report) | **ManageBac** explicitly supports mixed-curriculum reports ([ManageBac](https://www.managebac.com/?p=146478)) |

### Parent priorities
| Priority | Gap | Competitor benchmark |
|---|---|---|
| Critical | App stability and notification reliability (2.1/5 rating) | **Seesaw** and **ClassDojo** are the parent-app UX standard |
| Critical | Multiple guardian accounts per child with configurable access | Standard at consumer apps; complaint in Toddle Family reviews ([Apple App Store](https://apps.apple.com/us/app/toddle-family/id1473392321)) |
| High | Portfolio media loading on slow connections (progressive loading, compression) | In low-bandwidth contexts, parents default to WhatsApp ([GHEA21](https://ghea21.bard.edu/media/osun-assets/user-assets/documents/Low%20Bandwidth%20Best%20Practices%202.17.26-edit.pdf)) |
| High | Multilingual interface for the Family app (not just message translation) | International school parent communities are linguistically diverse; monolingual interfaces exclude families who don't read the school language ([Language on the Move](https://languageonthemove.com/monolingual-school-websites-as-barriers-to-parent-engagement/)) |

### Cross-cutting priorities (all personas)
| Priority | Gap | Competitor benchmark |
|---|---|---|
| High | LTI (Learning Tools Interoperability) support | **Canvas** (native LTI 1.3), **Schoology** (LTI support) ([Aristek](https://aristeksystems.com/blog/the-importance-of-lms-integration-for-k-12/)); LTI enables ecosystem extensibility |
| High | WCAG 2.1 AA compliance documentation | **Canvas** maintains a documented VPAT; increasingly a procurement gate for school buyers |
| Medium | Data privacy compliance documentation (FERPA, COPPA 2025 amendments, GDPR) | 2025 COPPA amendments add consent, biometric, and retention requirements ([YUSMP Group](https://yusmpgroup.com/blog/ferpa-coppa-compliance-edtech-2026)); schools in 100+ countries face a compliance matrix |

---

## Open questions

1. **Template vs. instance distinction:** Should blueprint courses use a structurally different chrome (persistent banner, different sidebar color) or a mode-switching metaphor? Reviews describe the current similarity as causing "irreversible errors" ([Capterra](https://www.capterra.com/p/251547/Toddle/)), but heavy visual differentiation could confuse teachers who work in both contexts.

2. **PYP POI editability:** Should the Programme of Inquiry matrix be a fully editable planning surface (coordinators create/delete units directly from the matrix) or a read-only overview that links to separate unit planners? A fully editable matrix is more powerful but risks accidental structural changes.

3. **AI provenance depth:** Should AI-generated content show its source chain (e.g., "Based on your Year 4 POI central idea + ATL focus") or just a binary AI/human label? Source chains build trust but add UI complexity; 43% of teachers already cite AI-curriculum fit concerns ([Flint K12](https://flintk12.com/blog/is-your-ai-aligned-to-your-curriculum)).

4. **Communications Hub tier placement:** Currently gated to Ultimate tier, but messaging is table-stakes for K-12 buyers. Should basic messaging (1:1, announcements) be available on Essentials, with group channels and advanced features on Ultimate? Lowering the gate increases adoption but reduces upsell pressure.

5. **IB jargon in parent interfaces:** Should the parent app translate IB terms automatically (e.g., "ATL skills" becomes "Learning skills your child is developing") or expose official IB terminology with tooltip definitions? Auto-translation is clearer but may not match the school's own language.

6. **Mobile capture as default view:** Should the teacher mobile app open to camera/capture mode or to a today-view dashboard? Capture-first optimizes for the classroom evidence use case but may confuse teachers who open the app outside of class.

7. **Coordinator dashboard scope in continuum schools:** Should a PYP coordinator see MYP/DP data to ensure transitions are smooth, or should programme boundaries be enforced to reduce information overload? The answer depends on whether coordinators in practice collaborate across programmes.

8. **Frequent UI changes vs. teacher stability:** Reviewers note that "frequent interface changes make it hard to keep track of workflows" ([Capterra](https://www.capterra.com/p/251547/Toddle/)). Schools train teachers once per year and cannot retrain mid-semester. Should Toddle adopt a release cadence that batches UI changes into predictable, opt-in updates (e.g., start of each semester), or continue shipping continuously? Batched updates reduce disruption but slow iteration.

---

## Conclusion

Toddle's core design opportunity is not being "the best IB LMS" — it is being the platform where IB-specific depth and modern UX converge, eliminating the trade-off schools currently make between ManageBac's IB compliance tools (CAS portfolio, eCoursework, Observer Mode) and consumer-grade usability (Toddle's 4.7/5 satisfaction scores vs. ManageBac's older, denser UI). The three priority design surfaces are:

1. **Teacher planning experience** — a multi-view architecture (document + timeline + kanban) on IB-aligned curriculum data would be a first in the market, serving the teacher's most time-intensive job while giving coordinators the scope-and-sequence visibility they need for IB evaluation.
2. **Coordinator analytics dashboard** — automated IB evaluation evidence generation (standards coverage, planning completion, assessment consistency) directly addresses the highest-stakes job in an IB school. This is the surface that wins coordinators, who are the internal champions for adoption.
3. **Parent Family app** — reliability, message translation, multi-guardian access, and progressive media loading must reach consumer-app standards before any new features are added. The 2.1/5 App Store rating is not a cosmetic problem; it undermines the school's trust in the platform at the persona level most likely to influence renewal decisions.

The sequencing question from the companion landscape report applies to design as well: deepening IB-native workflows (DP eCoursework, CAS tracking, Observer Mode) should take priority over broadening into non-IB curricula, because it is the IB continuum school — where switching costs are highest — that determines whether Toddle can displace Faria's ecosystem.
