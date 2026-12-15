# Deliverables and phase-end package

Loaded by `SKILL.md` only when this step starts. Section numbers match the skill.

## 6. Deliverables

Build all three, with identical names, definitions and relationships. Name them:
- `<Client> — Data Model Whiteboard — <YYYY-MM-DD>`
- `<Client> — Data Model — <YYYY-MM-DD>` (doc)
- `<Client> — Object Matrix — <YYYY-MM-DD>`

### Whiteboard

Use the Whiteboard artifact type. If it isn't available, fall back to a FigJam diagram (if Figma is connected) or a rendered Mermaid page.
- One box per core object, with its name, OBJ ID if it has one, and its one-line definition.
- Arrows labelled with the verb and the cardinality on each end (1, 0..1, 1..*, 0..*).
- Central objects in the middle, related objects grouped near each other.
- A legend for the cardinality marks.
- A sticky-note area for open questions, with their OQ IDs.

### Doc

Use the Docs artifact type, or a .docx file if that isn't available.
1. Summary: the model in 3–5 sentences, with the core object list
2. Glossary: name, definition, example, synonyms, "not to be confused with", and status
3. Relationships: cardinality and required or optional
4. Scenario walkthroughs
5. Decisions made this run (draft DL entries)
6. Set aside
7. Open questions (draft OQ entries)
8. Sources

### Object matrix

Use the Sheets artifact type, or an .xlsx file if that isn't available. Two tabs:
- **Objects:** OBJ ID, name, core or supporting, definition, example, synonyms, status, sources
- **Relationships:** an object × object grid. Each filled cell holds the verb and cardinality read row → column (for example "teaches · 1 → many"). Shade the core objects.

## 7. Phase-end package

Don't write to the client repo yourself. Hand the orchestrator (or the user, if running standalone) a package containing:
- **Object cards:** one file per new object, `product-truth/03-domain/objects/OBJ-nn-<slug>.md`, numbered from the highest existing OBJ. Use the repo's existing card format if it has one; otherwise YAML front matter with `id`, `name`, `definition`, `example`, `synonyms`, `relationships` (verb, target, cardinality, required) and `status`, plus `cites`.
- **Edits to existing cards:** only for changes the user confirmed this run, each citing its DL entry.
- **Registry rows:** for the object registry README.
- **Glossary entries:** term, meaning and status, in the glossary's existing table format.
- **Draft DL and OQ entries:** use `DL-new-n` and `OQ-new-n`; the orchestrator assigns the real numbers.
- **Case study summary:** 3–5 sentences on the core objects and key relationships, kept for the case study's "Conceptual data model" section.
