# UI Patterns and Design Benchmarks for Toddle

## Dashboard Patterns in K-12 LMS Platforms

### Takeaway
K-12 LMS dashboards are converging on widget-based, role-aware layouts. Canvas leads with a configurable student widget system (To-Do, Recent Grades, Progress Overview, Announcements); teacher dashboards across all platforms remain underdeveloped relative to student-facing ones. Research consistently finds that teacher dashboards should surface at-risk students, enable action (not just display), and reduce data fatigue through customization.

### Cited Findings

| Finding | Source |
|---|---|
| Canvas 2026 dashboard update introduces draggable widgets: To-Do List, Recent Grades and Feedback, Progress Overview, and Inbox as default student widgets | [Conroe ISD Knowledge Base](https://kb.conroeisd.net/kb/personalizing-the-canvas-dashboard-with-student-widgets) |
| Canvas customization flow: open "Customize dashboard" control, add/remove widgets, drag to rearrange, then save; classic card or list view can be restored at any time | [Rutgers Canvas Updates](https://canvas.rutgers.edu/2026/05/25/canvas-student-dashboard-changes/) |
| Canvas teacher course home page options are limited to front page, syllabus, or modules list; no configurable teacher-specific dashboard widgets found | [Notre Dame Teaching with Technology](https://learning.nd.edu/resource-library/optimizing-your-canvas-course-site/) |
| Teacher-centered dashboard co-design study found most teacher dashboards fail in real-time classroom contexts; proposed customizable mobile dashboards that adapt to context | [NSF Research](https://par.nsf.gov/biblio/10329326-developing-dynamic-dashboards-classroom-orchestration) |
| Teacher dashboards developed through participatory design significantly alleviate data fatigue and foster greater adoption | [Springer Education & IT](https://link.springer.com/article/10.1007/s10639-025-13389-9) |
| Systematic review of teacher-facing learning analytics dashboards found most lack evaluation; proposes checklist for planning, designing, and evaluating | [Educational Technology Journal](https://Educationaltechnologyjournal.springeropen.com/counter/pdf/10.1186/s41239-023-00394-6.pdf) |
| ManageBac provides a whole-school curriculum overview under Insights > Curriculum, with a timeline view (Unit Calendar) showing units across programmes and grades | [ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360018800612) (vendor) |
| NN/g eye-tracking research (232 users): users scan dashboards in F-shaped pattern, starting across top, then down the left side; most critical content belongs top-left | Secondary sources citing [Nielsen Norman Group](https://www.nngroup.com/) |
| Dashboard design consensus: cap at 6 visualizations per group; color should carry semantic meaning; labels and section titles group related content | [ThoughtSpot](https://www.thoughtspot.com/data-trends/dashboard-design-examples-best-practices); [UXPilot](https://uxpilot.ai/blogs/dashboard-design-principles) |

### Inferences
- Teacher dashboards are an underserved design opportunity. Canvas, the market leader, offers teacher home pages as simple course-entry points (front page or modules), not actionable workspaces. Toddle can differentiate by building a teacher home screen that surfaces the day's agenda, pending assessments, at-risk students, and planning tasks in a single glanceable view.
- Widget-based architecture is becoming the standard for personalization. Canvas's drag-and-drop widget system sets user expectations. Toddle should consider a modular dashboard where teachers, coordinators, and leaders each see role-appropriate default widgets (e.g., coordinator sees curriculum coverage gaps; leader sees school-wide analytics; teacher sees class-level to-do).
- The participatory design finding is actionable: dashboard design for multi-persona products (teacher, coordinator, leader, parent) should involve each persona in co-design sprints, not just user testing after the fact.
- The NN/g F-pattern finding means the most urgent items (today's classes, pending feedback, alerts) should anchor at top-left of any dashboard layout.

### Gaps
- No independent usability study of ManageBac's coordinator dashboard was found
- Canvas's widget system is student-only as of late 2026; whether a teacher-facing version is planned is unclear
- No data on what parent-facing dashboards look like across competitors (most parent portals appear to be read-only grade views)
- Could not fetch NN/g dashboard articles directly due to network restrictions

---

## Curriculum Planning UI Patterns

### Takeaway
Curriculum planning interfaces across EdTech span four main patterns: (1) long-form document planners (ManageBac's single-page unit planner), (2) calendar/timeline views for scope and sequence, (3) kanban boards for lesson staging, and (4) nested outlines for hierarchical curriculum mapping. ManageBac uses a document + timeline hybrid. No competitor offers all four views on the same data, which is a design opportunity.

### Cited Findings

| Pattern | Implementation | Source |
|---|---|---|
| Document-style unit planner | ManageBac: single continuous document with an "Unit Outline" menu showing completion progress and quick-links to each section; sections editable in place without tab switching | [ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360045550971) (vendor) |
| Standards selection with filtering | ManageBac: educators filter through Standards Sets, Subject, and Grade to select standards within the planner; schools can upload their own standards | [ManageBac MYP Unit Plans](https://help.managebac.com/hc/en-us/articles/360018800532-Creating-MYP-Unit-Plans) (vendor) |
| Timeline / calendar view | ManageBac: Curriculum Overview with Unit Calendar timeline showing units plotted across the school year for scope-and-sequence visibility | [ManageBac Help Center](https://help.managebac.com/hc/en-us/articles/360018800612) (vendor) |
| Kanban for lesson stages | Open-source React lesson-planner block: drag-and-drop lesson cards across columns (Curriculum, Preparing, Teaching, Review, Archived) with materials checklists and learning-objective tracking | [Shadcn Kanban Lesson Planner](https://www.shadcn.io/blocks/kanban-lesson-planner) |
| Horizontal weekly timeline | UBC visual syllabus project: horizontal layout showing week-by-week course structure, helping students anticipate workload; proposed swimlane matrix doubling as progress checklist | [UBC Visual Syllabus](https://blogs.ubc.ca/rankang/course-schedule/) |
| Period view for workload planning | Instructure community proposal: extend calendar from due-date markers to "period view" showing when work starts and ends, enabling workload distribution planning | [Instructure Community](https://community.instructure.com/en/discussion/665426/could-timeline-visualization-be-the-key-to-improving-the-student-calendar) |
| Branching curriculum paths | ASU Digital Culture Visual Planner: non-linear curriculum paths for proficiency-based programs where students choose different routes | [Academia.edu](https://www.academia.edu/165665194/Visual_planner) |
| Atlas + ManageBac integration | Atlas curriculum maps pre-associated with ManageBac classes; units from maps appear in ManageBac and can be edited within an iframe | [Atlas Features](https://www.onatlas.com/atlas-features) (vendor) |
| Collaboration in planning | ManageBac: @Mention colleagues in unit reflections; real-time editing indicators showing when others are editing a section | [ManageBac Blog](https://managebac.com/blog/meet-new-improved-myp-managebac) (vendor) |

### Inferences
- ManageBac's document-style planner is the benchmark for IB curriculum planning UIs. Its strength is a single-page, scrollable format with inline editing and progress tracking. Its weakness (not documented but inferable) is that this approach becomes unwieldy for large units with many sections, since it lacks view switching.
- The kanban pattern is well-suited to lesson lifecycle management (plan > prepare > teach > review) and is familiar to teachers who use tools like Trello. Toddle could adopt this for weekly/daily lesson staging while keeping the document planner for unit-level design.
- The timeline view is essential for coordinators doing scope-and-sequence work. The current state of the art (ManageBac's Unit Calendar) is a Gantt-like horizontal bar chart. Toddle could improve on this with filtering by subject, teacher, or transdisciplinary theme, and by showing curriculum coverage gaps (standards not yet addressed).
- No competitor currently offers a view-switcher that lets the same curriculum data appear as document, timeline, kanban, or outline depending on the user's task. This multi-view architecture would be a significant differentiator.

### Gaps
- Toddle's own curriculum planning UI could not be directly evaluated (toddleapp.com pages could not be fetched)
- No usability research comparing document-style vs. kanban vs. timeline for curriculum planning was found
- Atlas (Faria's standalone curriculum mapping tool) was not evaluated in depth; it may offer patterns worth studying

---

## Portfolio Documentation Patterns

### Takeaway
Portfolio UX in K-12 falls into three tiers: (1) lightweight sharing tools (ClassDojo: photo-and-caption sharing), (2) multimedia student journals (Seesaw: photo, video, voice, drawing, text with folder organization), and (3) curriculum-connected evidence portfolios (Toddle, Brightspace: artifacts linked to learning outcomes and standards). The gap between tiers is the connection between evidence and curriculum framework. Seesaw dominates elementary portfolio UX with its "capture anything" simplicity; no competitor matches that ease while also linking artifacts to IB-specific learning outcomes.

### Cited Findings

| Platform | Portfolio Pattern | Source |
|---|---|---|
| Seesaw | Multimodal capture: photo, video, voice recording, drawing, text, PDFs, links; organized in student folders with sub-folders by theme; teacher can tag to standards optionally | [Seesaw Digital Portfolios](https://seesaw.com/?p=262) (vendor); [GetApp](https://www.getapp.com/education-childcare-software/a/seesaw/) |
| Seesaw | Portfolio as assessment evidence: "helps support IEP/504 documentation and parent-teacher conferences"; 97% of teachers say Seesaw helps capture evidence of learning over time (vendor claim) | [Seesaw Digital Portfolios](https://seesaw.com/digital-portfolio/) (vendor) |
| ClassDojo | Free digital portfolio sharing: students share classwork with teachers and families; lightweight capture without rubric or standards linkage | [Teach Us Technology](https://teachustechnology.com/classdojo-free-classroom-communication-with-parent-ai-tools/) |
| Brightspace (D2L) | Students (including non-readers) capture evidence via photos/audio; teacher approves; moves into portfolio with optional commentary; parent-facing app for viewing | [THE Journal](https://thejournal.com/Articles/2017/06/07/D2L-Brings-Brightspace-LMS-to-All-of-K12.aspx) |
| Toddle | Continuous portfolio spanning PYP through DP; accepts photos, videos, voice notes, sketches, Google Drive and OneDrive links; curriculum-connected with learning outcome tagging | [Toddle Product Overview](https://www.toddleapp.com/product/product-overview) (vendor) |
| Transparent Classroom | Montessori-specific: observation-based portfolios tied to Montessori lesson plans; tracks lessons, observations, progress on a learner timeline; parent-facing view | [Guidepost Montessori](https://guidepostmontessori.com/blog/transparent-classroom-a-window-into-your-child-s-montessori-day) |

### Inferences
- The key differentiator for Toddle's portfolio is the curriculum connection. Seesaw's UX strength is capture simplicity (student-led, any media type, minimal steps). Toddle must match that simplicity while adding the layer Seesaw lacks: each artifact is tagged to specific IB learning outcomes, ATL skills, or learner profile attributes.
- The Brightspace pattern (capture > teacher approval > portfolio) is a sensible flow for PYP/early years where student agency varies. The teacher gate ensures quality without blocking the capture moment.
- Seesaw's folder structure is a limitation for schools needing structured views by learning outcome or time period. A better pattern would be a faceted portfolio view: filter by student, subject, learning outcome, date range, or media type, while keeping the simple capture flow.
- The parent-facing portfolio experience is underdocumented across all competitors. How parents browse, search, and are notified about new portfolio entries is a design area where Toddle can set the standard.

### Gaps
- No independent usability research comparing portfolio capture workflows across these platforms
- Seesaw's G2 reviewer flagged "clunky interface" and "limited media resolution" but this is a single review, not systematic
- Toddle's portfolio UX could not be evaluated directly due to network restrictions
- How these platforms handle the longitudinal view (multi-year portfolio spanning programmes) is not documented anywhere

---

## Assessment and Gradebook Interfaces

### Takeaway
Assessment UIs split into two camps: traditional gradebook (points-based, spreadsheet-style, exemplified by Canvas SpeedGrader) and standards-based/mastery gradebook (outcome-level tracking, exemplified by ManageBac's IB criteria matrices). The trend is toward standards-based grading with AI-assisted rubric generation. The rubric builder is a critical sub-pattern: best-in-class implementations show the rubric alongside student work, let teachers click through criterion levels, and auto-calculate scores.

### Cited Findings

| Finding | Source |
|---|---|
| Canvas SpeedGrader: inline rubric grading alongside student submission; AI-generated rubric creation and AI-assisted grading suggestions available as an add-on | [UWM Canvas AI Tools](https://kb.uwm.edu/154050) |
| ManageBac: IB-aligned rubrics with automatic grade calculations per MYP/DP criteria; customizable report cards; standards-based grading enhancements recently shipped | [ManageBac Blog](https://managebac.com/blog/standards-based-grading-enhancement) (vendor) |
| Kuraplan rubric builder: rubric appears alongside student work; click through criterion levels to grade; score auto-calculated and pushed to gradebook | [Kuraplan Blog](https://www.kuraplan.com/ie/blog/free-rubric-creators) |
| Common Goal: each learning target's rubric auto-attaches to assignments when that target is selected; rubric levels match the standards-based grading scale | [Common Goal](https://www.common-goal.com/app/news/article/Standards-based-Rubrics) (vendor) |
| Brightspace AI Design Assistant: generates draft rubrics from text descriptions; teacher then edits criterion levels and descriptors | [BCM Blackboard Ultra AI](https://cdn.bcm.edu/education/academic-faculty-affairs/faculty-resources/faculty-ed-tech/learning-management-systems/blackboard/blackboard-ultra-course-view/artificial-intelligence-ai-design-assistant) |
| Connecticut state guidance for grading system selection: interface should be "attractive, intuitive, easy to navigate"; missing or low-scoring work should be "clearly and visually identified" | [CT State DOE](https://portal.ct.gov/-/media/sde/mbl/documents/gsp_selecting_online_grading_reporting_system-ahcomments-june-18.pdf) |
| Canvas MasteryConnect: separate product for standards-based assessment alignment; not integrated into the core Canvas gradebook by default | [Canvas K-12](https://www.instructure.com/canvas-lms-k12) (vendor) |
| Schoology: standards alignment for state and Common Core tracking; mastery reporting; question banks, randomization, item analysis | [LMS-Guide Schoology Review](https://lms-guide.com/reviews/schoology/) |

### Inferences
- For IB schools, the gradebook must support criterion-referenced assessment (MYP 1-7 scale per criterion, not aggregate points). ManageBac is the benchmark here. Toddle's gradebook should show a matrix: students as rows, criteria as columns, with color-coded achievement levels.
- The rubric-beside-work pattern (Kuraplan, Canvas SpeedGrader) is the standard for grading efficiency. Teachers should not need to navigate between the rubric definition and the student's submission.
- AI-generated rubrics are becoming table stakes (Brightspace, Canvas, Toddle all offer some version). The pattern is: teacher provides a brief description or selects a standard, AI generates a draft rubric with criteria and descriptors, teacher edits before saving. The critical UX detail is making the edit step feel lightweight, not like starting over.
- Standards-based grading requires both formative and summative views: how is the student progressing toward mastery over time (formative) vs. what is their current level on each standard (summative)? The trend line or mastery progression chart is an emerging pattern.

### Gaps
- No independent comparison of ManageBac vs. Toddle gradebook UX
- MYP and DP specific assessment workflow patterns are not documented publicly
- How AI-assisted grading suggestions are presented in the teacher workflow (inline vs. sidebar vs. modal) varies and is not standardized
- Report card generation UX (how assessment data translates to parent-facing reports) is poorly documented across all competitors

---

## Mobile and Tablet Patterns for Classroom Use

### Takeaway
Mobile EdTech UX for teachers centers on three patterns: (1) quick media capture (camera, voice, screenshot) that writes directly into a learning record, (2) glanceable class status (which students are on-track, behind, or done), and (3) offline tolerance for environments with unreliable connectivity. The key design principle is "pace" -- teachers move through rooms and interactions rapidly; every extra tap costs attention that belongs to students.

### Cited Findings

| Finding | Source |
|---|---|
| UX case study: the core teacher need on mobile is seeing at a glance which students are ahead or behind pace; copying the desktop UI to mobile was a dead end; design should favor visual simplicity and what matters on the go | [UX Design CC](https://uxdesign.cc/its-all-about-the-pace-a-case-study-in-product-design-for-classroom-teachers-c045695ada96) |
| With 100+ students, mobile views must group by class period first, then drill to individual students | [UX Design CC](https://uxdesign.cc/its-all-about-the-pace-a-case-study-in-product-design-for-classroom-teachers-c045695ada96) |
| Google Classroom's mobile student selector was designed for phones and tablets from the start, not adapted from desktop | [Google Blog](https://blog.google/products-and-platforms/products/education/mobile-apps-mobile-teachers-classroom/) |
| Educa: teachers add photos or video from camera directly into a learning record; dictation supported for written notes; designed to capture learning while teachers are with children | [Educa Help Center](https://help.geteduca.com/en/articles/8681821-mobile-web-experience-for-teachers) |
| Edutopia: screenshots as a quick-capture method for student work on tablets -- simple but effective for preserving work | [Edutopia](https://www.edutopia.org/blog/simple-power-of-a-screenshot-monica-burns) |
| Samsung Screen Write: capture and annotate directly on the tablet screen for later reference | [Samsung Education](https://www.samsung.com/ph/business/samsung-for-education/educators-corner/practical-tips-from-educators-using-galaxy-tab-in-the-classroom-and-beyond/) (vendor) |
| Quick Key grading app: works on a single device without network connection; offline operation critical for classroom use | [Quick Key App](https://apps.apple.com/us/app/-/id686229501) |
| PhD thesis on tablet classroom management: design should be "simple and learnable with minimal training"; teachers must keep control of their own data | [Flinders University Thesis](https://theses.flinders.edu.au/view/8a27d291-e3b0-41e6-a90e-4ebb5cf953cd/1) |

### Inferences
- Toddle's mobile experience should be capture-first, not planning-first. In-class mobile use is about documenting (photo, video, voice note of student work) and quick status checks, not writing unit plans. The mobile app should open to a camera/capture mode or a glanceable class overview, not a miniaturized version of the desktop planning interface.
- The class-period grouping pattern is essential for teachers who teach multiple sections. The home screen should show today's classes in chronological order, with a status indicator for each (e.g., 3 submissions pending review, 1 student absent).
- Offline tolerance is non-negotiable for schools with inconsistent Wi-Fi, common in developing markets where Toddle is growing (India, Southeast Asia, Africa). The app should queue captures and sync when connectivity returns.
- Parent mobile apps have different needs: Seesaw and ClassDojo both auto-translate messages into 100-130+ languages for families. Toddle's parent app should similarly default to the family's preferred language for all communications and portfolio entries.
- Dictation as a capture method is underused but highly practical: a teacher can narrate an observation while circulating, without typing. Voice-to-text anecdotal notes that tag to a student's portfolio would be a differentiating feature.

### Gaps
- No systematic usability research on teacher mobile app use patterns in K-12 (most evidence is case studies or vendor claims)
- Toddle's existing mobile app UX could not be evaluated due to network restrictions
- Parent app UX patterns (beyond translation) are poorly documented across competitors
- Tablet-specific interaction patterns (larger screen, stylus support, split-screen) are not addressed in any source found

---

## AI-Assisted Features in EdTech UIs

### Takeaway
AI in EdTech UIs follows three main presentation patterns: (1) generative wizards for content creation (rubric builders, lesson plan generators, quiz creators), (2) inline suggestions within existing workflows (grading assistance in SpeedGrader, writing feedback), and (3) conversational chat interfaces (student-facing AI tutors, teacher-facing course assistants). The critical UX requirement across all patterns is a human review step -- teachers must approve or edit AI output before it reaches students.

### Cited Findings

| AI Pattern | Implementation | Source |
|---|---|---|
| Generative wizard: course creation | Blackboard Ultra AI Design Assistant: generates modules with titles, descriptions, suggested images; generates rubrics and test questions from descriptions | [BCM Blackboard Ultra](https://cdn.bcm.edu/education/academic-faculty-affairs/faculty-resources/faculty-ed-tech/learning-management-systems/blackboard/blackboard-ultra-course-view/artificial-intelligence-ai-design-assistant) |
| Inline text generation/rewrite | Articulate 360: inline text generation and rewrite suggestions described as "the most intuitive and immediately useful" AI feature | [Articulate Community](https://community.articulate.com/discussions/ai-cohort-q1-2026/week-1-discussion/1248558/replies/1252353) |
| Review-before-insert modal | Vendor pattern: real-time preview modal lets users review and refine AI-generated suggestions before inserting or replacing content | [GetMagicBox](https://www.getmagicbox.com/?p=14313) (vendor) |
| Conversational chat interface | York University eClass: AI Course Assistant block; students chat with SAVY to find resources and get answers | [York University eClass](https://www.yorku.ca/eclass/?p=530) |
| Toddle's AI suite | Five named tools: Curriculum Design Assistant (course-to-lesson plan generation), Report Writing Assistant, Assignment Builder, Feedback & Grading Assistant, AI Tutors for students | [Toddle AI](https://toddleapp.com/ai) (vendor) |
| Canvas AI grading | AI-generated rubric creation and AI-assisted grading suggestions in SpeedGrader | [UWM Canvas AI Tools](https://kb.uwm.edu/154050) |
| Microsoft Learning Accelerators | AI features in Learning Accelerators for education: reading fluency, math practice with AI coaching | [Microsoft Education Blog](https://www.microsoft.com/en-us/education/blog/2024/08/explore-new-ai-features-in-learning-accelerators/) (vendor) |
| Curriculum alignment barrier | 43% of K-12 teachers say fitting AI tools with existing curricula is a barrier; 61% cite time to learn tools; 48% cite lack of training (spring 2026, n=1,011) | [Flint K12](https://flintk12.com/blog/is-your-ai-aligned-to-your-curriculum) |
| Key evaluation question | "Does the AI work from our curriculum, or from the open internet?" -- curriculum-aware AI is the emerging differentiator | [ITG Solutions](https://www.itgsolutions.com/ai-in-k-12-education-why-curriculum-aware-ai-wins/) |

### Inferences
- The review-before-insert pattern should be Toddle's default for all AI-generated content. Whether it is a lesson plan, rubric, or report card comment, the teacher sees a preview, edits in-place, and then confirms. This builds trust and addresses the 43% curriculum-alignment concern.
- Toddle's advantage for AI features is curriculum awareness. Generic AI tools generate from the open internet; Toddle's AI can generate from the school's own standards library, unit plans, and assessment criteria. This should be surfaced in the UI: "Generated from your PYP unit plan" with a provenance indicator.
- The conversational chat pattern (AI Tutor) is best suited for student-facing features. For teacher-facing features, the inline/contextual pattern is more efficient -- a teacher grading in the rubric view should see AI suggestions in a sidebar, not need to open a separate chat window.
- Progressive disclosure of AI features is important for the 48% of teachers lacking AI training. Features should start with simple, low-stakes uses (suggesting a rubric descriptor) and progressively introduce more complex generation (full unit plans) as teachers build comfort.

### Gaps
- No usability research comparing generative wizard vs. inline suggestion vs. chat interface for teacher AI tools
- Toddle's AI UI could not be evaluated directly
- How AI-generated content is flagged or labeled (transparency about AI origin) is not standardized across EdTech; no industry convention found
- Student-facing AI tutor UX patterns are especially underdocumented; most sources focus on teacher-facing tools

---

## Typography, Color, Spacing, and Visual Conventions in EdTech

### Takeaway
Leading EdTech platforms converge on a set of visual conventions: sans-serif body type (Proxima Nova, Plus Jakarta Sans, or system fonts), warm/friendly color palettes with a primary blue or green, subject-specific accent colors, high-contrast accessibility compliance (WCAG AA minimum), and 4px or 8px spacing grids. Khan Academy and Discovery Education have the most documented design systems. The trend is toward tokenized design systems with semantic color layers (background, border, foreground, shadow).

### Cited Findings

| Dimension | Platform / Source | Detail | Source |
|---|---|---|---|
| Color system architecture | Khan Academy (Wonder Blocks) | Three token domains: Core, Learning, Component; Core tokens in four layers: Background, Border, Foreground, Shadow; full primitives palette for all hues in the system | [Khan Academy Blog](https://blog.khanacademy.org/how-we-rebuilt-khan-academys-color-system-from-the-ground-up) (vendor) |
| Typography | Khan Academy (Wonder Blocks) | Font tokens use rem-based scale; `thunderblocks` theme uses Plus Jakarta Sans, medium weight | [Wonder Blocks Tokens Changelog](https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-tokens@16.1.0/CHANGELOG.md) |
| Design tokens | Khan Academy (Wonder Blocks) | Exports: `semanticColor`, `sizing`, `border`, `boxShadow`, `font`, `breakpoint` tokens | [GitHub Wonder Blocks](https://www.github.com/Khan/wonder-blocks) |
| Color palette | Discovery Education (Comet) | Cool neutral "slates" gray scale; named hues: Azure, Emerald, Midnight, Orchid; feedback colors for success/error/warning; inline error red #B42818 | [Comet Color](https://comet.discoveryeducation.com/visual-language/color.html) |
| Typography | Discovery Education (Comet) | Primary typeface: Proxima Nova (regular, italic, bold); Droid Serif for Techbook products; no responsive type resizing | [Comet Typography](https://comet.discoveryeducation.com/visual-language/typography.html) |
| Early-learner font | Discovery Education (Brand) | Mikado-chan paired with Proxima Vara for products targeting younger students; Interactive Blue for clickable elements; Platform Neutral palette with 900 for headings, 800 for body | [Discovery Education Design](https://design.discoveryeducation.com/design-1) |
| Design system (open source) | Chan Zuckerberg Initiative (EDS) | Education Design System: design tokens for color, sizing; open-source React components; published as `@chanzuckerberg/eds` | [CZI EDS on jsdelivr](https://cdn.jsdelivr.net/npm/@chanzuckerberg/eds@19.2.0/README.md) |
| Color balance rule | Academic research | 60-30-10 color distribution rule applied to educational app design (60% dominant, 30% secondary, 10% accent) | [ArXiv FEAD Paper](https://arxiv.org/html/2412.06793v1) |
| Accessibility | Figma EdTech workflow | EdTech Figma templates include text styles, color contrast levels, and spacing that comply with WCAG standards; build color, type, spacing, and elevation as variables before designing screens | [Figma Community](https://forum.figma.com/showcase-your-work-14/designing-a-distraction-free-learning-flow-for-an-education-app-our-figma-process-lessons-learned-56460) |
| Accessibility | General | Inclusive typography: designing text so more students can read it comfortably and understand it quickly; emerging research on how typographic choices sustain attention | [ResearchSquare](https://www.researchsquare.com/article/rs-9569484) |
| Design modes | Figma EdTech workflow | Education apps should ship in multiple modes: light, dark, and high-contrast accessibility mode | [Figma Community](https://forum.figma.com/showcase-your-work-14/designing-a-distraction-free-learning-flow-for-an-education-app-our-figma-process-lessons-learned-56460) |

### Inferences
- Toddle should invest in a tokenized design system early. Khan Academy's Wonder Blocks and Discovery Education's Comet are the EdTech benchmarks. A token-based system (semantic colors, type scales, spacing grid) enables consistent multi-platform delivery (web, iOS, Android, parent app) and supports theming (light/dark/high-contrast).
- Subject-specific accent colors (Discovery Education's Science green, Social Studies orange) are a proven pattern for multi-subject platforms. For IB schools, Toddle could use color to distinguish PYP, MYP, and DP programme contexts, as well as subject areas within each.
- The font choice should prioritize readability for both teachers (long planning sessions) and students (varying ages). A humanist sans-serif like Plus Jakarta Sans or Inter works for teacher-facing UI; a rounded/friendly variant like Mikado may be appropriate for PYP-age student-facing interfaces.
- WCAG AA compliance is the minimum standard; several sources recommend aiming for AAA on body text. Given Toddle's international user base (100+ countries, multilingual families), the design system should handle RTL languages and CJK character sets.
- The 60-30-10 rule provides a practical framework: 60% neutral background, 30% secondary (cards, sections), 10% primary brand accent. This keeps the interface from becoming visually noisy, which is critical for a platform used daily by teachers already experiencing screen fatigue.

### Gaps
- Toddle's current visual design language could not be evaluated due to network restrictions
- No public design system documentation found for ManageBac, Seesaw, or ClassDojo
- Color accessibility testing data specific to K-12 users (younger students, users with color vision deficiency) is sparse
- No research on optimal spacing/density for the competing needs of information-dense teacher planning views vs. child-friendly student interfaces
- Khan Academy blog post and Discovery Education Comet site could not be fetched directly; findings rely on search snippets and package documentation
