# GrowHall Feature Map and Product Scope

## GrowHall's confirmed features across content, AI, integrations, and admin

### Takeaway
GrowHall is a school-licensed IBDP content platform with a confirmed core of 24-subject digital textbooks, videos, a large question bank, mock exams, and a contextual AI assistant — with teacher workflow and admin capabilities delivered through deep Toddle integration.

### Cited Findings

**Content layer (confirmed)**
- 28 digital textbooks across 24 IB subjects covering all six subject groups plus TOK — [GrowHall](https://www.growhall.com/)
- 1,300+ curriculum-aligned videos — [GrowHall](https://www.growhall.com/)
- 22,500+ exam-style questions — [GrowHall](https://www.growhall.com/)
- 130+ mock exams (whole-paper practice, not just question drilling) — [GrowHall](https://www.growhall.com/)
- Content authored by 30+ IB teachers and examiners from 15 countries and mapped to current IB subject guides — [GrowHall](https://www.growhall.com/)
- Subject pages exist for Biology, Chemistry, Physics, Economics, Computer Science, Math AA, Math AI, Business Management, English A: Lang & Lit, English B, History, Psychology, Digital Society, Global Politics, Design Technology, SEHS, and others — [GrowHall subjects](https://www.growhall.com/subjects/biology/)

**AI layer (confirmed)**
- In-textbook AI assistant: contextual, answers student questions within the page they are currently reading — [GrowHall](https://www.growhall.com/)
- AI assistance available on every page of the GrowHall textbooks (self-reported) — [GrowHall](https://www.growhall.com/)
- Teacher visibility into student progress is maintained even as students use AI support (self-reported) — [GrowHall](https://www.growhall.com/)
- Toddle AI Tutors: teacher-configurable tutors for exam practice, revision, and feedback, deployable within the Toddle+GrowHall environment — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Toddle AI Tutors can be configured to guide students without giving direct answers — [Toddle blog: How we leveled up IA prep](https://toddleapp.com/learn/?p=20855)
- Toddle's IB Individual Oral Coach simulates IB examiner feedback against assessment criteria — [Toddle: IB Individual Oral Coach](https://www.toddleapp.com/?p=24673)

**Integrations (confirmed)**
- Toddle SSO (single sign-on) — [GrowHall](https://www.growhall.com/)
- Toddle rostering — [GrowHall](https://www.growhall.com/)
- Toddle grade passback — [GrowHall subject pages](https://www.growhall.com/subjects/economics/)
- Toddle task assignment: teachers can assign GrowHall content to students directly within Toddle — [GrowHall subject pages](https://www.growhall.com/subjects/economics/)
- Note: GrowHall also works standalone without Toddle; pricing is identical with or without integration — [GrowHall Pricing](https://www.growhall.com/pricing/)

**Admin / school setup (confirmed)**
- Per-DP-student school licensing at three tiers: per-subject (€25/student/subject/year), per-IB-group (€50/student/group/year), whole-school (€120/student/year) — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Cohort-based access: pricing tied to active DP cohort; renews based on updated cohort size — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Onboarding included in all tiers — [GrowHall Pricing](https://www.growhall.com/pricing/)
- 30-day free pilot available at the school (not individual student) level — [GrowHall](https://www.growhall.com/)
- 5% maximum annual price increase cap (a public procurement commitment unusual in edtech) — [GrowHall Pricing](https://www.growhall.com/pricing/)

**Teacher tools (inferred from Toddle integration)**
- Task/assignment creation from GrowHall content (textbook sections, questions, mock papers) assigned to classes — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Grade passback to Toddle gradebook — [GrowHall subject pages](https://www.growhall.com/subjects/economics/)
- Cross-platform reporting: "teachers can assign content, grade student work, and report on progress all in one place" — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)

### Inferences
- The in-textbook AI assistant is likely a constrained RAG-style tool (answers only from current textbook context) rather than a general-purpose LLM, based on vendor framing of "in the context of what they are reading"
- GrowHall's teacher-facing features outside Toddle integration are underdocumented; a standalone GrowHall install likely has a simpler teacher dashboard than what Toddle provides
- The 130+ mock exams figure implies whole-paper PDF-style practice is available, but on-screen digital delivery with lockdown is not confirmed

### Gaps
- Teacher dashboard for standalone GrowHall (without Toddle) not documented in any public source
- Coordinator-specific views within GrowHall (cross-subject cohort dashboard, IB deadline tracking) not found in public sources
- No confirmation of student-facing progress tracking UI (topic mastery, completion percentage)
- Whether AI usage has safety filters, audit logs, or usage caps not found
- No independent reviews of AI quality, teacher dashboard UX, or question accuracy

---

## Features competitors have that GrowHall appears to lack

### Takeaway
The most critical GrowHall gaps relative to competitors fall into three clusters: (1) LMS integrations beyond Toddle (Kognity connects to 50+ platforms; GrowHall connects to one); (2) on-screen secure exam delivery (AssessPrep's core product); (3) student-side AI-powered coursework grading and study tools (RevisionDojo's strongest differentiators). Coordinator-facing analytics are also substantially richer in competitor platforms.

### Cited Findings

**LMS integrations — Kognity**
- Kognity integrates with Canvas, Schoology, Google Classroom, Microsoft Teams, ClassLink, and Clever — [Kognity integrations page](https://kognity.com/products/integrations/)
- Kognity has partnered with Edlink to reach 50+ LMS and platforms, covering rostering, SSO, task management, and grade passback — [Kognity integrations page](https://kognity.com/products/integrations/)
- Kognity also integrates with ManageBac and Toddle — [Toddle help article](https://help.toddleapp.com/en/articles/12680037-how-can-i-integrate-with-kognity)
- GrowHall confirmed integrations: Toddle only — [GrowHall](https://www.growhall.com/)

**On-screen exam delivery — AssessPrep**
- AssessPrep offers lockdown browser delivery mirroring the IB exam environment, remote proctoring, live attempt monitoring, and anonymized grading — [AssessPrep IB DP solutions page](https://www.assessprep.com/solutions/ib-dp)
- AssessPrep supports IB MYP eAssessments, IB DP eAssessments, and traditional paper exams — [AssessPrep IB MYP page](https://assessprep.com/curriculum/ib-myp)
- AssessPrep offers 20 interactive question types, includes Wiris math equation editor — [AssessPrep plans page](https://www.assessprep.com/plans)
- AssessPrep offers AI-assisted question and mark-scheme generation, plus AI grading for typed and handwritten responses — [AssessPrep features: Create](https://assessprep.com/features/create)
- GrowHall: 130+ mock exams confirmed, but on-screen lockdown delivery not found in any public source

**Coordinator analytics — AssessPrep and Kognity**
- AssessPrep: criterion-based analytics, real-time analytics to evaluate student performance by topic or standard — [Software Advice AssessPrep](https://www.softwareadvice.com/product/528622-AssessPrep)
- Kognity: gives leaders cross-department oversight; up-to-date overviews of IB DP students' learning — [Kognity analytics page](https://kognity.com/products/ibdp/features/analytics-data/)
- Kognity: teacher sees completion data, performance heatmaps, and per-student drilldowns (time on task, attempts, accuracy) — [AssessPrep Kognity review blog](https://www.assessprep.com/blogs/kognity-review-2026)
- ManageBac: coordinator dashboard for IA, EE, and CORE tracking with permission-based access — [ManageBac eCoursework Dashboard help article](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- RevisionDojo: coordinator-facing progress tracking across subjects — [RevisionDojo blog](https://www.revisiondojo.com/blog/how-coordinators-can-use-revisiondojo-to-track-student-progress-across-subjects)
- GrowHall: coordinator-specific dashboard not documented in public sources; presumably relies on Toddle's coordinator views when integrated

**AI coursework grader for IA/EE/TOK — RevisionDojo**
- RevisionDojo's Jojo AI coursework grader covers IB Subject IAs and EEs at SL and HL, plus TOK essays; delivers IB-style grades with feedback on strengths and gaps — [Coursework Grader feature page](https://www.revisiondojo.com/features/coursework-grader)
- Jojo AI also functions as a 24/7 AI tutor that explains questions, generates practice questions, outlines EE/TOK essays, and creates custom flashcards — [Meet Jojo AI blog post](https://www.revisiondojo.com/blog/meet-jojo-ai-your-personal-ib-study-assistant-that-changes-the-game)
- RevisionDojo: AI diagram grading and PDF-to-notes conversion — [AI-Powered Tools for IB Exam Preparation and Coursework Grading](https://www.revisiondojo.com/blog/ai-tools-ib-exam-preparation-coursework-grading)
- GrowHall: no AI coursework grader confirmed; Toddle's IB Individual Oral Coach is the closest adjacent feature, but it is not the same as a coursework submission grader — [Toddle: IB Individual Oral Coach](https://www.toddleapp.com/?p=24673)

**Gamification and spaced repetition — RevisionDojo**
- RevisionDojo offers flashcards with spaced repetition (adapts to what students forget, prioritizes difficult cards before memory fades) — [RevisionDojo flashcards feature](https://www.revisiondojo.com/features/flashcards)
- RevisionDojo includes streaks, badges, leaderboards, Pomodoro timer, and social study group features — [RevisionDojo gamification blog](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning); [brand summary](https://brandfetch.com/revisiondojo.com.md)
- GrowHall: no gamification or spaced repetition features found in public sources

**Predicted papers — RevisionDojo and Revision Village**
- RevisionDojo publishes predicted papers per exam session — [RevisionDojo blog: Essential IB Revision Platforms](https://www.revisiondojo.com/blog/essential-ib-revision-platforms-ai-tools)
- Revision Village publishes prediction exams per November session — [Revision Village redlands](https://www.revisionvillage.com/redlands)
- GrowHall: 130+ mock exams confirmed, but whether these include session-specific predicted papers is not confirmed

**Study planner — RevisionDojo**
- RevisionDojo features a study planner for students — [RevisionDojo features page](https://www.revisiondojo.com/features)
- GrowHall: no study planner feature found in public sources

**Mobile app — RevisionDojo**
- RevisionDojo has a native iOS app (App Store listing confirmed in search) — [Apple App Store RevisionDojo](https://apps.apple.com/us/app/revisiondojo/id6755540324)
- GrowHall: no mobile app found in public sources; appears web-only

**Smart answer marking / AI mark scheme check — Save My Exams**
- Save My Exams' Smart Mark checks student answers against real IB mark schemes — [Save My Exams vs Revision Dojo](https://www.savemyexams.com/learning-hub/sme-articles/save-my-exams-vs-revision-dojo/)
- GrowHall: auto-graded questions confirmed; whether a "mark scheme explanation" AI layer exists is not confirmed

**Audio feedback — AssessPrep**
- AssessPrep supports audio feedback on student submissions — [AssessPrep features: Analyse](https://assessprep.com/features/analyse)
- GrowHall: no audio feedback feature found

**ManageBac native integration — AssessPrep and Kognity**
- AssessPrep is owned by Faria Education Group (same parent as ManageBac); native integration confirmed — [ManageBac AssessPrep integration](https://www.managebac.com/blog/announcing-integration-assessprep-eassessment-preparation)
- Kognity also integrates with ManageBac — [Toddle help article](https://help.toddleapp.com/en/articles/12680037-how-can-i-integrate-with-kognity)
- GrowHall: no ManageBac integration confirmed; ManageBac is used as the primary IB-specialist LMS/MIS by the majority of IB schools

### Inferences
- The single biggest structural gap for GrowHall in institutional sales is the Toddle-only integration: schools on ManageBac (the dominant IB LMS), Canvas, or Schoology cannot integrate without switching to or adding Toddle
- The lack of an AI coursework grader is the strongest student-facing gap; IA/EE/TOK are universally cited as high-anxiety assessment types with no structured third-party support in GrowHall's current offering
- The absence of on-screen secure exam delivery is a medium-term risk as the IBO's digital exam rollout (pilots May 2026, full 2030s) creates demand for exam-environment simulation at schools

### Gaps
- Whether GrowHall has any plans to add ManageBac integration or expand LMS coverage is not known from public sources
- Whether Toddle's AI features (Individual Oral Coach, AI Tutors) are available to GrowHall users who do not have a Toddle subscription is not confirmed
- Exact feature parity between standalone GrowHall and Toddle-integrated GrowHall not documented

---

## Student-side features GrowHall lacks vs. RevisionDojo and Revision Village

### Takeaway
RevisionDojo has a substantially richer student-facing feature surface than GrowHall in every dimension except textbook reading: AI coursework grading, spaced repetition flashcards, gamification, predicted papers, study planner, mobile app, and PDF-to-notes conversion are all confirmed for RevisionDojo and absent (or unconfirmed) for GrowHall. Revision Village's advantage is narrower — examiner-designed maths content and prediction exams — and it lacks AI features entirely.

### Cited Findings

**RevisionDojo student feature set (all confirmed from vendor sources)**
- Core notes access, flashcards (expert decks + student-created, with spaced repetition scheduling), question bank, timed exam builder — [RevisionDojo features page](https://www.revisiondojo.com/features)
- Predicted papers per exam session — [RevisionDojo features page](https://www.revisiondojo.com/features)
- Study planner — [RevisionDojo features page](https://www.revisiondojo.com/features)
- PDF-to-notes conversion — [RevisionDojo features page](https://www.revisiondojo.com/features)
- AI coursework grader for IAs, EEs, TOK (all SL and HL) — [Coursework Grader](https://www.revisiondojo.com/features/coursework-grader)
- Jojo AI: 24/7 AI tutor, question explanation, EE/TOK essay outlines, custom flashcard creation — [Meet Jojo AI](https://www.revisiondojo.com/blog/meet-jojo-ai-your-personal-ib-study-assistant-that-changes-the-game)
- AI diagram grading — [AI-Powered Tools blog](https://www.revisiondojo.com/blog/ai-tools-ib-exam-preparation-coursework-grading)
- Streaks, badges, leaderboards, Pomodoro timer, social study groups — [RevisionDojo gamification blog](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning)
- iOS mobile app — [Apple App Store](https://apps.apple.com/us/app/revisiondojo/id6755540324)
- TutorPass (Pro tier) — [RevisionDojo pricing feature map](https://llms.revisiondojo.com/pricing-feature-map)
- 650,000+ students and teachers; 4,000+ schools — [RevisionDojo schools page](https://www.revisiondojo.com/schools)
- Pricing: Free tier includes core notes, flashcards, question bank, Jojo AI; Pro ~$19/month ($456/2 years billed) adds coursework grading, exemplars, videos, predicted papers — [RevisionDojo pricing feature map](https://llms.revisiondojo.com/pricing-feature-map)

**Revision Village student feature set (confirmed)**
- 13 IB DP subjects: Maths AA/AI strongest; also Biology, Chemistry, Physics SL/HL, English Language and Literature, English Literature, English B SL/HL, French SL/HL, Spanish SL/HL — [Revision Village FAQ](https://www.revisionvillage.com/frequently-asked-questions/)
- Completely free membership option; Revision Village Gold is the premium tier — [Revision Village help](https://help.revisionvillage.com/en/how-much-does-revision-village-cost-1)
- Prediction exams published per exam session — [Revision Village redlands](https://www.revisionvillage.com/redlands)
- Examiner-designed, sequenced content rather than AI-generated content (deliberate counter-positioning against AI tools) — [Revision Village vs RevisionDojo](https://www.revisionvillage.com/revision-village-vs-revision-dojo/)
- No AI tutoring or grading features identified — [Revision Village vs RevisionDojo](https://www.revisionvillage.com/revision-village-vs-revision-dojo/)

**Key student pain points that RevisionDojo addresses but GrowHall does not (confirmed gap)**
- Coursework stress (IA, EE, TOK): "Limited access to authentic, exam-style practice and exemplars" and "High-stakes coursework with no structured third-party support" — [RevisionDojo IB student ICP matrix](https://llms.revisiondojo.com/ib-student-icp-solution-matrix)
- Weak-topic prioritization: "not knowing which weak topics to prioritize" — [RevisionDojo IB student ICP matrix](https://llms.revisiondojo.com/ib-student-icp-solution-matrix)
- Exam anxiety under timed conditions — [RevisionDojo IB student ICP matrix](https://llms.revisiondojo.com/ib-student-icp-solution-matrix)
- 24/7 on-demand support gap (teacher unavailability outside school hours) — [Meet Jojo AI](https://www.revisiondojo.com/blog/meet-jojo-ai-your-personal-ib-study-assistant-that-changes-the-game)

### Inferences
- GrowHall's textbook AI assistant covers the "24/7 on-demand support" use case partially, but only within textbook reading — not for coursework grading, weak-topic diagnosis, or timed exam practice
- The coursework grader gap is the most commercially significant: IA/EE/TOK deadlines are fixed milestones in every DP year, creating a predictable high-anxiety moment that RevisionDojo monetizes as a Pro-tier feature
- Spaced repetition and gamification are retention/engagement levers; GrowHall's absence from these may reduce daily active usage for students who already own a RevisionDojo subscription
- Revision Village's IB Maths depth (Maths AA/AI) may outcompete GrowHall's textbook approach for maths students, even though GrowHall covers both Maths AA and AI

### Gaps
- Exact UI/UX comparison of GrowHall question practice experience vs. RevisionDojo not possible without product access
- Whether GrowHall's mock exam interface offers timed conditions is unconfirmed
- No data on typical student time-on-platform for GrowHall vs. RevisionDojo

---

## Missing features ranked by persona importance

### Takeaway
The coordinator's most critical unmet needs are LMS integrations beyond Toddle and cross-subject cohort analytics; the teacher's most critical unmet need is an editable/customizable assessment builder; the student's most critical unmet need is an AI coursework grader for IA/EE/TOK. Each missing feature category maps to a confirmed competitor capability.

### Cited Findings

**Coordinator persona — critical gaps**
1. **LMS integrations beyond Toddle** (critical): ManageBac is used by the majority of IB schools as the primary MIS/LMS; Kognity integrates with ManageBac and 50+ LMS; GrowHall only integrates with Toddle — [Kognity integrations page](https://kognity.com/products/integrations/); [ManageBac IB Diploma page](https://managebac.com/ib-diploma)
2. **Cross-subject cohort analytics dashboard** (critical): ManageBac has a full coordinator dashboard for IA/EE/CORE tracking; Kognity provides cross-department leadership views; GrowHall coordinator-specific views not found — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard); [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
3. **IB deadline tracking and IA/EE/CORE submission management** (high): ManageBac owns this workflow; GrowHall would need to either build it or rely on Toddle's planning tools — [ManageBac IB Diploma page](https://managebac.com/ib-diploma)
4. **Digital exam delivery readiness** (medium, rising): IBO DP digital exams piloted May 2026; AssessPrep addresses this; GrowHall has no lockdown exam delivery — [AssessPrep IB DP solutions page](https://www.assessprep.com/solutions/ib-dp); [IBO digital examinations page](https://ibo.org/programmes/diploma-programme/assessment-and-exams/digital-examinations-for-the-dp-and-cp/)
5. **Year-on-year cohort comparison** (medium): Kognity offers this; GrowHall status unknown — [Kognity analytics page](https://kognity.com/products/ibdp/features/analytics-data/)

**Teacher persona — critical gaps**
1. **Editable assessment creation** (critical): Kognity explicitly cannot have assessments edited by teachers (reviewer complaint); GrowHall status unconfirmed — this is cited as a leading Kognity objection — [EdTech Impact Kognity review](https://edtechimpact.com/review/Y3VzdG9tZXJTdXJ2ZXlSZXNwb25zZV9rb2duaXR5X2FpbGVlbl8yMDIxLTEwLTA3VDE3OjM4OjQ1Wg==)
2. **Criterion-based marking / rubric grader** (high): AssessPrep and RevisionDojo both offer criterion-based marking; GrowHall: not confirmed — [AssessPrep IB DP solutions page](https://www.assessprep.com/solutions/ib-dp)
3. **Performance heatmaps by topic** (high): Kognity provides topic-level performance heatmaps for teachers; GrowHall: not confirmed — [AssessPrep Kognity review blog](https://www.assessprep.com/blogs/kognity-review-2026)
4. **AI Tutor builder available without Toddle** (medium): Toddle's AI Tutor builder requires Toddle; GrowHall standalone teachers may not have access — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
5. **Student engagement tracking (time-on-task, attempt counts)** (medium): Kognity tracks per-student time on task, attempts, accuracy — [AssessPrep Kognity review blog](https://www.assessprep.com/blogs/kognity-review-2026)

**Student persona — critical gaps**
1. **AI coursework grader (IA/EE/TOK)** (critical): The highest-anxiety student assessment type; RevisionDojo's Pro-tier feature; not confirmed in GrowHall — [RevisionDojo Coursework Grader](https://www.revisiondojo.com/features/coursework-grader)
2. **Predicted papers** (high): Both RevisionDojo and Revision Village publish predicted papers per exam session; GrowHall status unconfirmed — [RevisionDojo features](https://www.revisiondojo.com/features); [Revision Village redlands](https://www.revisionvillage.com/redlands)
3. **Spaced repetition flashcards** (high): Standard study science feature; RevisionDojo confirmed; GrowHall not confirmed — [RevisionDojo flashcards](https://www.revisiondojo.com/features/flashcards)
4. **Study planner** (high): Explicit RevisionDojo feature; GrowHall not found — [RevisionDojo features](https://www.revisiondojo.com/features)
5. **Timed exam builder** (medium): RevisionDojo confirmed; GrowHall mock exams are whole papers, not builder-style — [RevisionDojo features](https://www.revisiondojo.com/features)
6. **Gamification (streaks, badges, leaderboards)** (medium): RevisionDojo confirmed; GrowHall not confirmed — [RevisionDojo gamification blog](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning)
7. **Mobile app** (medium): RevisionDojo iOS app confirmed; GrowHall appears web-only — [Apple App Store RevisionDojo](https://apps.apple.com/us/app/revisiondojo/id6755540324)
8. **PDF-to-notes converter** (low): RevisionDojo confirmed; niche but differentiating — [RevisionDojo features](https://www.revisiondojo.com/features)

### Inferences
- The coordinator's LMS gap is the most commercially consequential: schools on ManageBac (most IB schools) cannot integrate GrowHall without adopting Toddle, which is a significant procurement barrier
- The teacher's editable assessment gap represents a whitespace: both Kognity (can't edit) and GrowHall (unconfirmed) may leave this need unmet, creating an opportunity
- The student's coursework grader gap is the clearest AI product opportunity: IA/EE deadlines are non-negotiable, predictable, and anxiety-producing — the demand signal is structural

### Gaps
- Whether Toddle's coordinator dashboard covers the IB deadline and IA/EE/CORE tracking needs of coordinators at GrowHall+Toddle schools is not confirmed from public sources
- Whether GrowHall has plans to add any of these features is unknown from public sources

---

## Table-stakes features vs. differentiating features

### Takeaway
Table-stakes features (minimum credible IBDP content platform) are dominated by curriculum-aligned content delivery, exam-style practice, and basic LMS workflow; differentiating features in 2025–2026 are AI-powered (coursework grading, personalized tutoring), digital exam simulation, gamification, and deep analytics — with the AI layer becoming fast-moving table stakes.

### Cited Findings

**Table stakes (confirmed as standard across 2+ leading platforms)**
- IB-aligned digital textbooks or notes across all 6 subject groups — confirmed: Kognity, GrowHall, Pamoja — [Kognity IB DP subjects page](https://kognity.com/our-subjects/ibdp); [GrowHall](https://www.growhall.com/)
- Exam-style practice questions with auto-marking and mark schemes — confirmed: Kognity (10,000+), GrowHall (22,500+), RevisionDojo (35,000+), AssessPrep (40,000+) — [Kognity assessment page](https://kognity.com/assessment/); [GrowHall](https://www.growhall.com/); [RevisionDojo overview 2025](https://llms.revisiondojo.com/revisiondojo-overview-2025)
- Mock exams (whole-paper practice) — confirmed: GrowHall, RevisionDojo, Revision Village — [GrowHall](https://www.growhall.com/); [RevisionDojo features](https://www.revisiondojo.com/features)
- Teacher assignment workflow + grade passback — confirmed: GrowHall (via Toddle), Kognity (via Edlink/50+ LMS) — [GrowHall](https://www.growhall.com/); [Kognity integrations](https://kognity.com/products/integrations/)
- School-level rostering + SSO — confirmed: GrowHall, Kognity, AssessPrep — [GrowHall](https://www.growhall.com/)
- Class-level progress tracking for teachers — confirmed: Kognity, GrowHall (inferred via Toddle) — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- Student-facing progress by topic/subject — confirmed: Kognity, RevisionDojo — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- Free trial or pilot option — confirmed: GrowHall (30-day school pilot), RevisionDojo (free tier), AssessPrep (free trial) — [GrowHall](https://www.growhall.com/)
- Content coverage updated for current IB syllabi (including 2025 revised sciences) — confirmed: GrowHall, Kognity (self-reported) — [GrowHall](https://www.growhall.com/); [Kognity What's New](https://kognity.com/resources/whats-new-in-kognity-for-ib-dp/)

**AI-layer becoming table stakes (present in 2+ platforms, still differentiating but fast-moving)**
- In-context AI assistant for student questions — confirmed: GrowHall (textbook context), RevisionDojo (Jojo AI), Kognity (AI Buddy) — [GrowHall](https://www.growhall.com/); [Kognity What's New](https://kognity.com/resources/whats-new-in-kognity-for-ib-dp/)
- AI-powered answer marking/feedback — confirmed: Save My Exams (Smart Mark), AssessPrep (AI grading), Kognity (AI-supported scoring) — [Save My Exams vs Revision Dojo](https://www.savemyexams.com/learning-hub/sme-articles/save-my-exams-vs-revision-dojo/); [Kognity assessment page](https://kognity.com/assessment/)
- IB community expectation that platforms have "some AI": The IBO's own Digital Blueprint commits to collaborating with EdTechs on AI tools and published AI Design Principles — [IBO Digital Blueprint](https://ibo.org/digital-blueprint/)

**Differentiating features (1 platform or narrow lead; not yet table stakes)**
- AI coursework grader for IA/EE/TOK — RevisionDojo only (confirmed); clear moat — [RevisionDojo Coursework Grader](https://www.revisiondojo.com/features/coursework-grader)
- On-screen secure exam delivery with lockdown browser — AssessPrep primary; not in Kognity or GrowHall — [AssessPrep IB DP solutions](https://www.assessprep.com/solutions/ib-dp)
- Teacher-configurable AI Tutor builder — Toddle only (available to GrowHall schools with Toddle) — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- 50+ LMS integrations via Edlink — Kognity only — [Kognity integrations](https://kognity.com/products/integrations/)
- Gamification (streaks, badges, leaderboards, spaced repetition) — RevisionDojo primary — [RevisionDojo gamification blog](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning)
- Predicted papers per exam session — RevisionDojo, Revision Village — [RevisionDojo features](https://www.revisiondojo.com/features)
- Coordinator cross-subject analytics + IB deadline management — ManageBac primary; Kognity partial — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- Criterion-based rubric marking for open-ended work — AssessPrep; partial in Kognity — [AssessPrep IB DP solutions](https://www.assessprep.com/solutions/ib-dp)
- Editable assessment creation for teachers — appears to be a gap across Kognity AND GrowHall (potential whitespace) — [EdTech Impact Kognity review](https://edtechimpact.com/review/Y3VzdG9tZXJTdXJ2ZXlSZXNwb25zZV9rb2duaXR5X2FpbGVlbl8yMDIxLTEwLTA3VDE3OjM4OjQ1Wg==)
- Toddle platform integration (deep workflow) — GrowHall unique; Kognity also integrates with Toddle but as a third-party — [GrowHall](https://www.growhall.com/)
- Published pricing with caps — GrowHall unique (no other platform publicly commits to a 5% cap) — [GrowHall Pricing](https://www.growhall.com/pricing/)

### Inferences
- The pace of AI feature additions across all platforms (2024–2025) is collapsing the differentiation window for basic AI assistants; the differentiator will shift to depth (coursework grading accuracy, subject-specific AI tutoring quality) rather than presence
- GrowHall's most defensible differentiator today is Toddle integration depth — no other IBDP content provider is embedded in a school workflow layer used by 1,500+ IBDP schools
- The IBO's digital exam rollout makes on-screen exam delivery a future table-stakes feature; GrowHall is behind AssessPrep on this trajectory

### Gaps
- No IBO-published list of certified edtech partners or preferred platforms found; whether the IBO's planned EdTech partners forum will create formal tiers is unknown — [IBO Digital Blueprint](https://ibo.org/digital-blueprint/)
- No independent benchmark ranking platforms on feature completeness exists in public sources

---

## MVP feature scope if GrowHall were being designed from scratch today

### Takeaway
A GrowHall MVP designed from scratch in 2025–2026 should anchor on three confirmed strengths (content depth, Toddle integration, transparent pricing), close the two most commercially blocking gaps (ManageBac integration and coordinator analytics), and ship one AI-forward differentiator (coursework grader) to compete with RevisionDojo for the student side. Full gamification, digital exam delivery, and study planners are roadmap items, not day-one requirements.

### Cited Findings

**Structural context for scope decisions**
- GrowHall already has the core content asset (28 textbooks, 1,300+ videos, 22,500+ questions, 130+ mocks) — these do not need to be built, only surfaced well — [GrowHall](https://www.growhall.com/)
- School growth is steady at ~175 new IB World Schools per year — the market is not disrupted by a step-change, so a "fast-follower" MVP strategy is viable — [IBO 2025 Annual Impact Report](https://ibo.org/news/news-about-the-ib/the-ib-releases-its-2025-annual-impact-report/)
- The school tool stack is typically ManageBac (admin/MIS) + Kognity (content) + AssessPrep (exams); GrowHall needs a compelling reason for a school to swap Kognity and optionally ManageBac — [RevisionDojo licensing blog](https://www.revisiondojo.com/blog/revisiondojo-for-ib-schools-licensing)
- A G2 discussion shows schools actively seek consolidation — "curriculum management tools that consolidate everything in one place with IB standards integration and assessment support" — [G2 discussion](https://www.g2.com/discussions/what-curriculum-management-tools-consolidate-everything-in-one-place-with-ib-standards-integration-and-assessment-support)
- Faria Education Group (ManageBac + AssessPrep + Pamoja) is building a vertically integrated IB stack — the main platform-to-beat for a consolidated offering — [ManageBac Passport page](https://managebac.com/mb-bundle)

**MVP Tier 1 — Must-have at product launch (foundation layer)**

These are confirmed GrowHall capabilities that must be preserved and surfaced properly in the new design:
- Digital textbooks (28 subjects) with in-line AI assistant — [GrowHall](https://www.growhall.com/)
- Video library (1,300+) with curriculum alignment — [GrowHall](https://www.growhall.com/)
- Question bank (22,500+) with auto-marking and mark-scheme explanations — [GrowHall](https://www.growhall.com/)
- Mock exams (130+, whole-paper practice) — [GrowHall](https://www.growhall.com/)
- Toddle SSO, rostering, grade passback, task assignment — [GrowHall](https://www.growhall.com/)
- School admin: cohort management, subject/tier access control, 30-day pilot onboarding — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Student progress tracking by topic (not confirmed but inferred as essential; Kognity benchmark) — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- Class-level teacher dashboard: completion, attempt data, performance by topic — baseline from Kognity — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)

**MVP Tier 2 — Build within 6–12 months (closes blocking gaps)**

These address the most commercially significant missing features:
- **ManageBac integration** (coordinator blocker): rostering + SSO + grade passback for the dominant IB-specialist LMS, used by most IB schools — [ManageBac IB Diploma page](https://managebac.com/ib-diploma); [Kognity integrations](https://kognity.com/products/integrations/)
- **Coordinator dashboard**: cross-subject cohort progress, class-level overview for all teachers, IB-deadline-aware view — [ManageBac eCoursework Dashboard](https://help.managebac.com/hc/en-us/articles/58325028625049-IB-Diploma-eCoursework-Dashboard)
- **AI coursework grader for IA/EE/TOK** (student priority, strongest new differentiator): rubric-mapped AI feedback on student draft submissions — [RevisionDojo Coursework Grader](https://www.revisiondojo.com/features/coursework-grader)
- **Spaced repetition flashcards**: auto-generated from textbook content + student-created; adapts to recall performance — [RevisionDojo flashcards](https://www.revisiondojo.com/features/flashcards)
- **Predicted papers** (exam-session specific): per-session predictions for top subjects — [RevisionDojo features](https://www.revisiondojo.com/features)
- **Teacher assessment editor**: allow teachers to modify/remix GrowHall questions into custom assessments — addresses confirmed Kognity pain point — [EdTech Impact Kognity review](https://edtechimpact.com/review/Y3VzdG9tZXJTdXJ2ZXlSZXNwb25zZV9rb2duaXR5X2FpbGVlbl8yMDIxLTEwLTA3VDE3OjM4OjQ1Wg==)
- **Canvas and Google Classroom integration**: covers non-ManageBac international schools; Kognity benchmark — [Kognity integrations](https://kognity.com/products/integrations/)

**MVP Tier 3 — Roadmap / differentiators (12–24 months)**

These add retention, breadth, and future-proofing:
- Secure on-screen mock exam delivery (lockdown browser): IBO digital exam preparation readiness — [IBO digital examinations](https://ibo.org/programmes/diploma-programme/assessment-and-exams/digital-examinations-for-the-dp-and-cp/)
- Gamification: study streaks, topic completion badges, optional leaderboards — [RevisionDojo gamification blog](https://revisiondojo.com/blog/leveraging-gamification-in-edtech-the-power-of-play-in-learning)
- Student study planner with IB deadline integration — [RevisionDojo features](https://www.revisiondojo.com/features)
- Mobile app (iOS/Android): GrowHall appears web-only; RevisionDojo has native iOS — [Apple App Store RevisionDojo](https://apps.apple.com/us/app/revisiondojo/id6755540324)
- PDF-to-notes conversion — [RevisionDojo features](https://www.revisiondojo.com/features)
- Criterion-based rubric marker for teacher-graded work — [AssessPrep IB DP solutions](https://www.assessprep.com/solutions/ib-dp)
- School-to-school benchmarking / anonymized cohort comparison (leadership view) — Kognity benchmark — [Kognity analytics](https://kognity.com/products/ibdp/features/analytics-data/)
- AI question generation for teacher-created assessments — [AssessPrep features: Create](https://assessprep.com/features/create)

**Jobs-to-be-done alignment for scope decisions**
- Coordinator JTBD: "Help me prove DP learning is happening and prepare my cohort for exams without drowning in spreadsheets" → Tier 1: cohort rostering + grade passback; Tier 2: coordinator dashboard, ManageBac integration
- Teacher JTBD: "Help me assign practice, see who is struggling, and give feedback without preparing everything from scratch" → Tier 1: assignment + class dashboard; Tier 2: assessment editor, performance heatmaps
- Student JTBD: "Help me study efficiently, get feedback on my work, and walk into exams feeling prepared" → Tier 1: textbook + questions + mocks + AI assistant; Tier 2: coursework grader + flashcards + predicted papers; Tier 3: gamification + study planner

### Inferences
- The highest-ROI design decision for the product team is prioritizing the AI coursework grader: it creates a reason for RevisionDojo students to switch to GrowHall (or at least add it) rather than using GrowHall only as a school-mandated content tool
- The ManageBac integration is the highest-ROI decision for sales: without it, every school on ManageBac faces friction to adopt; with it, GrowHall competes directly with Kognity in the school's natural workflow
- Combining strong content (GrowHall's current depth) with Toddle workflow + ManageBac integration creates a consolidation pitch: schools could replace Kognity + parts of ManageBac with GrowHall+Toddle
- The editable assessment builder is a whitespace opportunity: Kognity explicitly cannot do it, and it is the most cited teacher complaint about Kognity

### Gaps
- No confirmed data on what percentage of GrowHall's current school customers also use ManageBac — this would determine the urgency of the ManageBac integration
- No data on willingness-to-pay for AI coursework grading within a school license vs. a student consumer subscription
- Technical feasibility and IBO alignment risks of an AI coursework grader (accuracy, academic integrity concerns) are not addressed in public sources
- How the IBO's AI Design Principles framework applies to AI coursework graders in the school-licensed context is unclear — [IBO AI Design Principles](https://ibo.org/news/news-about-the-ib/updated-ai-design-principles/)

---

## Complete Feature Inventory Table

The following table organizes all identified features by category, persona relevance, presence in GrowHall, and competitive benchmark. Status codes: ✅ Confirmed in GrowHall | 🔶 Inferred/likely in GrowHall | ❌ Gap (not found in GrowHall) | ★ Differentiating.

### Content

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| Digital textbooks (24 subjects, all IB groups) | — | ✅ | ✅ | ✅ Confirmed | Kognity (20+ subjects); Pamoja |
| Curriculum-aligned videos | — | ✅ | ✅ | ✅ Confirmed (1,300+) | Kognity; RevisionDojo (Pro tier) |
| Exam-style question bank (auto-marked) | — | ✅ | ✅ | ✅ Confirmed (22,500+) | Kognity (10,000+); RevisionDojo (35,000+); AssessPrep (40,000+) |
| Mock exams (whole papers) | ✅ | ✅ | ✅ | ✅ Confirmed (130+) | RevisionDojo; Revision Village |
| Predicted papers (per exam session) | — | — | ✅ | ❌ Gap | RevisionDojo; Revision Village ★ |
| Coursework exemplars (IA/EE/TOK) | — | — | ✅ | ❌ Gap | RevisionDojo (Pro) ★ |
| Flashcard decks | — | — | ✅ | ❌ Gap | RevisionDojo |
| Notes / study guides | — | — | ✅ | 🔶 Textbooks serve this | RevisionDojo; Save My Exams |

### AI

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| In-textbook AI assistant (contextual) | — | — | ✅ | ✅ Confirmed | Kognity (AI Buddy) |
| Teacher-configurable AI Tutor builder | — | ✅ | — | 🔶 Via Toddle only | Toddle ★ |
| IB Individual Oral Coach | — | — | ✅ | 🔶 Via Toddle only | Toddle ★ |
| AI coursework grader (IA/EE/TOK) | — | — | ✅ | ❌ Gap | RevisionDojo (Jojo AI) ★ |
| AI diagram grading | — | — | ✅ | ❌ Gap | RevisionDojo ★ |
| AI-generated flashcards | — | — | ✅ | ❌ Gap | RevisionDojo |
| AI mark scheme explanation | — | — | ✅ | 🔶 Likely via assistant | Save My Exams (Smart Mark) |
| AI-assisted question generation | — | ✅ | — | ❌ Gap | AssessPrep ★ |
| AI-supported scoring for teachers | — | ✅ | — | ❌ Gap | Kognity; AssessPrep |
| PDF-to-notes conversion | — | — | ✅ | ❌ Gap | RevisionDojo ★ |
| Spaced repetition (adaptive) | — | — | ✅ | ❌ Gap | RevisionDojo |

### Assessment & Practice

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| Auto-graded questions with feedback | — | ✅ | ✅ | ✅ Confirmed | Kognity; RevisionDojo; AssessPrep |
| Timed exam builder | — | ✅ | ✅ | 🔶 Mocks likely timed | RevisionDojo |
| Secure on-screen exam delivery (lockdown) | ✅ | — | ✅ | ❌ Gap | AssessPrep ★ |
| Remote proctoring | ✅ | — | — | ❌ Gap | AssessPrep ★ |
| Criterion-based marking | — | ✅ | — | ❌ Gap | AssessPrep; RevisionDojo ★ |
| Anonymized grading | — | ✅ | — | ❌ Gap | AssessPrep ★ |
| Editable/customizable assessments | — | ✅ | — | ❌ Gap | Kognity gap too — whitespace |
| Audio feedback on submissions | — | ✅ | ✅ | ❌ Gap | AssessPrep |

### Teacher Tools

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| Task/assignment creation | — | ✅ | — | ✅ Via Toddle | Kognity; Toddle |
| Grade passback to LMS | ✅ | ✅ | — | ✅ Confirmed (Toddle) | Kognity (50+ LMS) |
| Class progress dashboard | — | ✅ | — | 🔶 Via Toddle | Kognity |
| Performance heatmaps by topic | — | ✅ | — | ❌ Gap | Kognity ★ |
| Per-student time-on-task tracking | — | ✅ | — | ❌ Gap | Kognity |
| Personalized feedback on student work | — | ✅ | ✅ | 🔶 Inferred | Kognity |
| Assessment editor (modify/remix questions) | — | ✅ | — | ❌ Gap | Whitespace ★ |
| Teacher AI Tutor builder | — | ✅ | — | 🔶 Via Toddle | Toddle ★ |

### Coordinator / Admin Tools

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| School setup and cohort rostering | ✅ | — | — | ✅ Confirmed | ManageBac; Kognity |
| Subject/tier access management | ✅ | — | — | ✅ Confirmed | Kognity |
| Cross-subject cohort analytics dashboard | ✅ | — | — | ❌ Gap | ManageBac; Kognity ★ |
| IB deadline tracking | ✅ | — | — | ❌ Gap | ManageBac ★ |
| IA/EE/CORE submission management | ✅ | — | — | ❌ Gap | ManageBac ★ |
| Year-on-year cohort comparison | ✅ | — | — | ❌ Gap | Kognity ★ |
| Parent progress reporting | ✅ | — | — | ❌ Gap | ManageBac |
| Transparent published pricing + 5% cap | ✅ | — | — | ✅ Unique ★ | GrowHall only |

### Integrations

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| Toddle SSO + rostering + grade passback | ✅ | ✅ | — | ✅ Confirmed | GrowHall unique depth |
| ManageBac integration | ✅ | ✅ | — | ❌ Gap | Kognity; AssessPrep ★ |
| Canvas integration | ✅ | ✅ | — | ❌ Gap | Kognity |
| Google Classroom integration | ✅ | ✅ | — | ❌ Gap | Kognity |
| Schoology integration | ✅ | ✅ | — | ❌ Gap | Kognity |
| Microsoft Teams integration | ✅ | ✅ | — | ❌ Gap | Kognity |
| ClassLink / Clever | ✅ | ✅ | — | ❌ Gap | Kognity |
| 50+ LMS via Edlink | ✅ | ✅ | — | ❌ Gap | Kognity ★ |

### Student Experience

| Feature | Coordinator | Teacher | Student | GrowHall | Competitor benchmark |
|---|---|---|---|---|---|
| Subject progress tracking | — | — | ✅ | 🔶 Inferred | Kognity; RevisionDojo |
| Weak-topic diagnosis | — | — | ✅ | 🔶 Inferred via AI | RevisionDojo |
| Study planner | — | — | ✅ | ❌ Gap | RevisionDojo |
| Gamification (streaks, badges, leaderboards) | — | — | ✅ | ❌ Gap | RevisionDojo |
| Pomodoro timer | — | — | ✅ | ❌ Gap | RevisionDojo |
| Social study groups | — | — | ✅ | ❌ Gap | RevisionDojo |
| Mobile app (iOS/Android) | — | — | ✅ | ❌ Gap | RevisionDojo (iOS) |
| Offline access | — | — | ✅ | ❌ Confirmed not supported | — |
