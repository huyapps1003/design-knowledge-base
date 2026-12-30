# Conventions

AI tools and people follow these exactly. If you change them for this project, say so in a DL entry.

## Statuses

| Status | Meaning | Cite |
|---|---|---|
| **Known** | Stated by the client or lead designer, written in a source document, or found by research | The source, e.g. `Client brief §2`, `RES-F04`, `Lead designer, 13 Dec 2026` |
| **Assumed** | A working direction chosen so design can start | `DL-nn (Assumed)` |
| **Open** | Unknown | `OQ-nn` |

Never fill a gap with an invented answer. If something isn't known, it becomes an open question.

## IDs

| Prefix | What | Where |
|---|---|---|
| `RES-F01`… | Research findings | `research/` |
| `DL-01`… | Decisions: Assumed, Confirmed, Superseded, Withdrawn | `07-decisions/decision-log.md` |
| `OQ-01`… | Open questions: Open, Answered → DL-nn, Withdrawn | `08-open-questions/open-questions.md` |
| `OBJ-01`… | Design objects | `03-domain/objects/` |
| `FL-01`… | User flows | `04-flows/` |
| `SCR-01`… | Screens | `05-structure/screen-map.md` |
| `R-01`… | Requirements (local to a PRD) | the PRD deliverable |
| `J-01`… | Journey steps (local to one journey) | `02-users/<persona>-journey.md` |
| `I-01`…, `C-01`… | Ideas and concepts (local to one ideation) | the concept ideation deliverable |

IDs are never reused or renumbered. When something is resolved, update its status and keep the row.

## File header

Every product-truth and research file starts with:

```
# <Title>

**Status:** Known | Assumed | Open | Mixed · **Owner:** @name
**Cites:** RES-F01, DL-02, Client brief §3
```
