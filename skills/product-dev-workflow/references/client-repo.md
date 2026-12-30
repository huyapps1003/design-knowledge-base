# Client repo: structure and conventions

Every client engagement lives in its **own private repo**, created from the toolkit's `templates/project-workspace/`. The structure follows the `product-truth` model: state what is known, cite it, and turn every gap into an open question. Nothing client-specific ever goes into the public design-knowledge-base.

If the client repo already has its own `product-truth/CONVENTIONS.md`, **that file wins** over this one. Read it first and follow its IDs, headers and statuses exactly.

## Structure

```
<client-repo>/
├── ENGAGEMENT.md                 phase status, deliverable links, run log (the orchestrator owns it)
├── research/                     evidence only: findings, sources, confidence
│   ├── README.md                 rules + index
│   └── YYYY-MM-DD-<topic>.md     one file per study (competitor research goes here)
├── deliverables/                 synthesized reports and briefs (may hold recommendations)
├── product-truth/
│   ├── README.md                 rules + index
│   ├── CONVENTIONS.md            statuses, IDs, file header
│   ├── 01-context/
│   │   ├── product-brief.md
│   │   └── glossary.md           the terms screens must use
│   ├── 02-users/                 one file per persona, plus <persona>-journey.md
│   ├── 03-domain/
│   │   └── objects/              object registry (README.md) + one card per object (OBJ-nn-<slug>.md)
│   ├── 04-flows/                 flow index (README.md) + one file per flow (FL-nn-<slug>.md)
│   ├── 05-structure/
│   │   └── screen-map.md         screens (SCR-nn), hierarchy, navigation model
│   ├── 07-decisions/decision-log.md      DL-01…
│   └── 08-open-questions/open-questions.md   OQ-01…
└── case-study/
    └── YYYY-MM-DD-<project>.md   written at the end of the engagement
```

When you create a new client repo, create only the folders that a skill is about to write to. Don't add empty files.

## Statuses

Every statement in `product-truth/` has one of these statuses:

| Status | Meaning | Cite |
|---|---|---|
| **Known** | Stated by the client or lead designer, written in a source document, or found by research | The source, e.g. `Client brief §2`, `RES-F04`, `Lead designer, 13 Dec 2026` |
| **Assumed** | A working direction chosen so design can start | `DL-nn (Assumed)` |
| **Open** | Unknown | `OQ-nn` |

**Never fill a gap with an invented answer.** If something isn't known, it becomes an open question.

## IDs

| Prefix | What | Where |
|---|---|---|
| `RES-F01`… | Research findings | `research/` files. Numbering continues across files: read the highest existing number first |
| `DL-01`… | Decisions: Assumed, Confirmed, Superseded, Withdrawn | `product-truth/07-decisions/decision-log.md` |
| `OQ-01`… | Open questions: Open, Answered → DL-nn, Withdrawn | `product-truth/08-open-questions/open-questions.md` |
| `OBJ-01`… | Design objects | `product-truth/03-domain/objects/` |
| `FL-01`… | User flows | `product-truth/04-flows/` |
| `SCR-01`… | Screens | `product-truth/05-structure/screen-map.md` |
| `R-01`… | Requirements (local to a PRD) | the PRD deliverable |
| `J-01`… | Journey steps (local to one journey) | `product-truth/02-users/<persona>-journey.md` |
| `I-01`…, `C-01`… | Ideas and concepts (local to one ideation) | the concept ideation deliverable |

IDs are never reused or renumbered. When something is resolved, update its status and keep the row.

## Rules that skills must follow

1. **Research is evidence, not truth.** Research files record findings, sources and confidence only. They contain no recommendations and no solutions. Research never overrides product truth; only a DL entry changes product truth.
2. **Recommendations are not decisions.** They live in the client deliverables (doc and deck). A recommendation enters the repo only when the lead designer adopts it, as a DL entry (Assumed, or Confirmed if the client agreed) that cites its RES-F evidence.
3. **Answered questions.** When an open question is answered, add a DL entry and set the OQ row to `Answered → DL-nn`. Don't delete the row.
4. **File header.** Every product-truth and research file starts with a title, a status line (`**Status:** … · **Owner:** …`) and a `**Cites:**` line. If the client repo's conventions ask for a summary line in another language, include it.
5. **Confidence on sources.** Label every research source as one of: internal primary, our own assumption, public claim, vendor marketing, or secondary.
6. **Client language.** The glossary holds the names screens must use. Skills use them exactly.

## When the repo gets written to

Skills **don't write to the client repo mid-phase.** During a phase, the work lives in the deliverables and in the run notes.

At the **end of each phase**, the orchestrator writes the phase's results to the client repo:
- research files
- new DL and OQ entries
- OBJ cards
- glossary terms
- an updated `ENGAGEMENT.md`

It writes them on a branch named `phase-<n>-<yyyy-mm-dd>` and opens a pull request for the lead designer to review. It never pushes to the default branch.
