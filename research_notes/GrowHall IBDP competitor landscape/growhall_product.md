# GrowHall Product Architecture — IBDP Digital Content Platform

## What subjects and content types does GrowHall cover?

### Takeaway
GrowHall offers a comprehensive IBDP content library across 24 subjects, delivered as digital textbooks, curriculum-aligned videos, exam-style questions, and mock exams — built by IB teachers and examiners rather than general publishers.

### Cited Findings
- GrowHall covers 24 subjects across all six IB subject groups and Theory of Knowledge (TOK) — [GrowHall](https://www.growhall.com/)
- The platform includes 28 digital textbooks, 1,300+ curriculum-aligned videos, 22,500+ exam-style questions, and 130+ mock exams — [GrowHall](https://www.growhall.com/)
- Subject pages exist for: Biology (1,850+ questions), Chemistry (2,000+ questions), Physics, Economics, Computer Science, Math AA, Math AI, Business Management, English A: Lang & Lit, English B, History (950+ questions), Psychology, Digital Society, Global Politics, Design Technology, SEHS, and others — [GrowHall subjects](https://www.growhall.com/subjects/biology/); [GrowHall Chemistry](https://www.growhall.com/subjects/chemistry/); [GrowHall History](https://www.growhall.com/subjects/history/)
- Content was built by 30+ IB teachers and examiners from 15 countries — [GrowHall](https://www.growhall.com/)
- Content is mapped to current IB subject guides and updated when the IB revises them (self-reported) — [GrowHall](https://www.growhall.com/)
- Note: Individual subject pages show slightly inconsistent question counts (e.g., Biology listed as both 1,850+ and 1,720+ questions in different locations), suggesting numbers may be rounded or periodically updated

### Inferences
- The 24-subject scope (covering all IB groups) differentiates GrowHall from narrower competitors such as Revision Village, which focuses only on IB Maths
- The 130+ mock exams figure implies whole-paper practice is available, not only question-bank drilling

### Gaps
- Could not directly access growhall.com (domain blocked in this session's network); question counts come from search engine result snippets and secondary reports
- Exact list of all 24 covered subjects with SL/HL distinction not confirmed from a primary source
- Whether TOK content includes mock essays or only notes/videos was not found

---

## What is the exact pricing structure?

### Takeaway
GrowHall uses a three-tier, per-DP-student annual pricing model denominated in euros, with a free 30-day pilot and a cap on annual price increases — pricing is the same whether or not the school also uses Toddle.

### Cited Findings
- **Per-subject tier:** €25 per DP student per subject per year — [GrowHall Pricing](https://www.growhall.com/pricing/)
- **Subject group tier:** €50 per DP student per IB group per year (covers all GrowHall subjects within that group) — [GrowHall Pricing](https://www.growhall.com/pricing/)
- **Whole-school tier:** €120 per DP student per year (all 24 GrowHall subjects) — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Pricing is based on the active DP cohort; if the cohort shrinks, current-year pricing holds and renewal pricing reflects the updated cohort size — [GrowHall Pricing](https://www.growhall.com/pricing/)
- GrowHall commits to a maximum 5% annual price increase per student — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Onboarding is included in the per-student price across all tiers — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Every school can run a free 30-day pilot with full access to all 24 subjects — [GrowHall](https://www.growhall.com/)
- GrowHall bills in euros (EUR) by default — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Pricing is the same regardless of whether the school uses Toddle — [GrowHall Pricing](https://www.growhall.com/pricing/)
- The company's marketing claims schools pay "half the cost of what schools pay today," but no comparison baseline is named; this claim is unverified — [GrowHall](https://www.growhall.com/)

### Inferences
- The whole-school rate of €120/student/year positions GrowHall as a full-curriculum replacement or complement to physical textbooks; at a typical DP cohort of ~100 students, this is €12,000/year
- The 5% price-increase cap is an unusual public commitment and likely a trust signal aimed at procurement decision-makers (DP coordinators and business managers) who face multi-year budget planning
- EUR-only billing suggests primary market focus on European IB schools, though the platform is used globally

### Gaps
- No confirmed USD, GBP, or other currency pricing found
- No confirmed information on individual student pricing (B2C), if any exists — all pricing language found is B2B/school-license only
- No information on whether multi-year contracts exist or whether discounts apply for large cohorts

---

## What AI features does GrowHall/Toddle offer?

### Takeaway
GrowHall includes a built-in contextual AI assistant for students reading textbooks, while Toddle (the parent platform) offers a separate AI Tutor builder that lets teachers create custom exam-practice tutors — both are vendor self-reported.

### Cited Findings
- GrowHall's built-in AI assistant answers students' questions in the context of what they are currently reading — [GrowHall](https://www.growhall.com/)
- AI assistance is available on every page of the GrowHall textbooks (self-reported) — [GrowHall](https://www.growhall.com/)
- Teachers retain visibility into student progress even as students use AI support (self-reported) — [GrowHall](https://www.growhall.com/)
- Toddle lets teachers build AI Tutors for targeted exam practice, revision, feedback, and immersive learning experiences — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Toddle's AI Tutors can be configured to guide students without giving direct answers (e.g., SQL practice, pseudocode reasoning) — [Toddle blog: How we leveled up IA prep](https://toddleapp.com/learn/?p=20855)
- Toddle offers an IB Individual Oral Coach that simulates IB examiner feedback against assessment criteria — [Toddle: IB Individual Oral Coach](https://www.toddleapp.com/?p=24673)
- Toddle's question bank (separate from GrowHall) also includes quizzes and mock papers with mark schemes — [Toddle IBDP question bank](https://www.toddleapp.com/?p=7473)

### Inferences
- The GrowHall in-textbook AI is likely a constrained RAG-style assistant (answers only from the current textbook context) rather than a general-purpose LLM, given the emphasis on "in the context of what they are reading"
- Toddle's AI Tutor builder (teacher-created) and GrowHall's textbook AI (platform-provided) appear to be separate systems — the degree of integration between them is unclear

### Gaps
- No independent reviews of the AI features were found; all claims are from vendor sources
- Full offline mode is confirmed as not currently supported, but the scope of AI availability offline is unconfirmed
- No information found on whether the AI assistant has safety filters, usage limits, or audit logs for teachers

---

## What does the Toddle integration enable?

### Takeaway
The Toddle integration connects GrowHall's content library to Toddle's school workflow layer — enabling SSO, rostering, task assignment, and grade passback in a single environment — but GrowHall also works as a standalone product without Toddle.

### Cited Findings
- GrowHall works as a standalone content platform for any IB school, and integrates seamlessly with Toddle for schools that use both — [GrowHall](https://www.growhall.com/)
- Integration features include: rostering, single sign-on (SSO), task assignment, and grade passback — [GrowHall subject pages](https://www.growhall.com/subjects/economics/)
- Teachers using both platforms can assign content, grade student work, and report on progress all in one place — [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Pricing is the same with or without Toddle integration — [GrowHall Pricing](https://www.growhall.com/pricing/)
- Toddle's FAQ cites 1,500+ IB schools worldwide using Toddle; a LinkedIn post from Toddle staff cites 2,500+ schools across all programmes — [GrowHall](https://www.growhall.com/); contradicted by [LinkedIn (Toddle staff post)](https://www.linkedin.com/)
- Toddle was backed by Sequoia Capital India in a $17M Series A round (January 2023) — [PeakXV / Sequoia](https://www.peakxv.com/companies/toddle)

### Inferences
- The grade passback feature is significant for DP coordinators who need to track cohort-wide performance; it removes the need to manually export data between systems
- The fact that pricing doesn't change with Toddle integration means GrowHall is not a bundle upsell — the integration is a workflow value-add, not a commercial hook
- The discrepancy between 1,500 IB schools (GrowHall FAQ) and 2,500+ schools (Toddle staff LinkedIn) likely reflects that Toddle serves non-DP programmes (PYP, MYP) in addition to IBDP — the 1,500 figure is probably IBDP-specific

### Gaps
- No documentation of the actual setup workflow (how admin links the two systems, who manages rostering) was found in public sources
- No confirmation of whether Toddle integration is available on all GrowHall tiers or only whole-school

---

## Who buys it and who uses it?

### Takeaway
GrowHall is a B2B school-license product; the primary buyer is the DP Coordinator or school administrator, with teachers and students as end users — no B2C (individual student subscription) model was found.

### Cited Findings
- GrowHall is priced per DP student and sold to schools, not individual students — [GrowHall Pricing](https://www.growhall.com/pricing/)
- EdQwest (predecessor) was described as having a B2B and B2C business model — [StartupRise/Crunchbase: EdQwest](https://startuprise.co.uk/companies/edqwest/)
- GrowHall's current pricing page, subject pages, and all marketing language found uses school-license framing — [GrowHall](https://www.growhall.com/)
- The free 30-day pilot is offered at the school level ("every school can run a free 30-day pilot"), not to individual students — [GrowHall](https://www.growhall.com/)
- The DP Coordinator role is the standard school-side contact for IBDP platform procurement at IB-authorized schools — [IB.org](https://ibo.org/)
- Teachers are positioned as content assigners and progress monitors; students are the primary platform users for reading, practice, and AI-assisted study

### Inferences
- The transition from EdQwest's B2B+B2C model to GrowHall's apparent school-only model may be a deliberate strategic shift post-Toddle acquisition, moving toward institutional sales
- DP Coordinators are the gatekeepers for purchase decisions; teacher adoption (driven by integration with existing Toddle workflows) is likely the usage driver

### Gaps
- No confirmed information on whether individual student subscriptions remain available after the GrowHall rebrand
- No customer testimonials or case studies from named schools found in public sources

---

## What is GrowHall's origin story (EdQwest → GrowHall → Toddle)?

### Takeaway
GrowHall was founded as EdQwest in 2021 by Sankalp Vaid, a former IBDP student turned IB teacher, starting as a DIY video library and evolving into a full content platform before being acquired by Toddle.

### Cited Findings
- GrowHall was founded by Sankalp Vaid, listed as founder and CEO on Crunchbase — [Crunchbase: EdQwest](https://www.crunchbase.com/organization/edqwest)
- Vaid was a former IBDP student who became an IB teacher of Economics and Math AA — [GrowHall Our Story](https://www.growhall.com/our-story/)
- The origin: as a student, Vaid assembled learning from scattered resources; as a teacher, he watched students face the same problem — [GrowHall Our Story](https://www.growhall.com/our-story/)
- Early EdQwest was described as "just a library of IBDP videos that a few of us recorded from our homes" — [LinkedIn (GrowHall team member)](https://www.linkedin.com/)
- EdQwest was headquartered in Geneva, Switzerland, with 10–20 employees — [StartupRise](https://startuprise.co.uk/companies/edqwest/)
- EdQwest was founded in 2021 — [StartupRise](https://startuprise.co.uk/companies/edqwest/)
- The company rebranded from EdQwest to GrowHall (exact date not confirmed in sources)
- GrowHall was subsequently acquired by Toddle; the acquisition was announced on Toddle's platform — [GrowHall](https://www.growhall.com/); [LinkedIn (Toddle staff)](https://www.linkedin.com/)
- Toddle's announcement framed the acquisition as "GrowHall joining Toddle" to combine content with workflow tools for the IBDP — [LinkedIn (Toddle staff)](https://www.linkedin.com/)
- Exact acquisition date was not confirmed; LinkedIn post timestamps ranged inconsistently, suggesting sometime in 2024–2025

### Inferences
- The EdQwest → GrowHall rebrand likely coincided with the platform's expansion beyond video-only content to textbooks, question banks, and mocks
- The founder's IB teaching background (Economics + Math AA) explains why Economics and Math AA appear to have among the most polished content on the platform

### Gaps
- Exact rebrand date (EdQwest → GrowHall) not found
- Exact Toddle acquisition date and terms not found in public sources
- No press release or independent news coverage of the acquisition was found; all acquisition references are LinkedIn posts from Toddle and GrowHall staff

---

## What is GrowHall's stated differentiation vs. competitors?

### Takeaway
GrowHall positions itself as the only IBDP content platform that integrates with a school workflow layer (Toddle), with a full 24-subject scope, teacher/examiner-authored content, transparent pricing, and a built-in AI assistant — while competitors are either student-direct, subject-specific, or workflow-only.

### Cited Findings
- GrowHall describes itself as "the complete IBDP content platform built by 30+ IB teachers and examiners" — [GrowHall](https://www.growhall.com/)
- The platform claims to cost "half what schools pay today" for comparable resources, though no comparison baseline is provided — [GrowHall](https://www.growhall.com/) (unverified self-reported claim)
- GrowHall integrates with Toddle for schools already using it, a feature not shared by Kognity or Revision Village — [GrowHall](https://www.growhall.com/); [Toddle for IBDP](https://www.toddleapp.com/ib-dp/)
- Main IBDP competitors and their positioning (from review/comparison sources, not from GrowHall itself):
  - **Kognity**: school-licensed digital IBDP textbooks with assignments and analytics; described as the closest feature-equivalent competitor — [RootTutor](https://www.roottutor.com/blog/best-ib-study-resources)
  - **Revision Village**: dominates IB Maths revision; student-direct subscription; not a full-curriculum offering — [RootTutor](https://www.roottutor.com/blog/best-ib-study-resources)
  - **IB Questionbank**: official IB archive of past papers and mark schemes; typically free through schools; not a textbook or video platform — [RootTutor](https://www.roottutor.com/blog/best-ib-study-resources)
  - **RevisionDojo**: DP-wide notes + question bank + mocks + AI; targets individual students; also offers school licensing — [RevisionDojo](https://www.revisiondojo.com/ib)
  - **Save My Exams**: multi-subject revision resources; largely student-direct — [Tutopiya](https://www.tutopiya.com/blog/complete-ib-study-resources-guide-2026/)
  - **GradePod**: free IB Physics resource, praised for depth; not full-curriculum — [GradePod](https://gradepod.com/blog/best-ib-physics-resources/)
- GrowHall's AI assistant differentiates it from static digital textbooks like Kognity; RevisionDojo also has an AI assistant (Jojo), making this table-stakes in 2025–2026 — [RevisionDojo](https://www.revisiondojo.com/blog/ai-study-assistants-ib-exam-prep-coursework)

### Inferences
- GrowHall's most defensible differentiation is the Toddle integration: no other IBDP content provider is embedded in a school workflow/LMS used by 1,500+ IBDP schools
- The "30+ IB teachers and examiners" authorship claim is a trust signal targeting school buyers who are skeptical of crowdsourced or AI-generated content
- The 5% price-increase cap and transparent published pricing are procurement trust signals rarely seen in edtech

### Gaps
- No independent head-to-head comparison of GrowHall vs. Kognity content quality or depth was found
- No G2, Capterra, or EdTech Impact reviews for GrowHall were found in public search results (platform may be too new or too small to have a review presence on these sites yet)
- No information on GrowHall's market share or number of paying schools found
