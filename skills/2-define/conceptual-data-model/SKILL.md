---
name: conceptual-data-model
description: Clarify a product's conceptual data model (core objects, relationships, cardinality) from PRDs, screens, notes or a client URL. Outputs a whiteboard, a doc and an object matrix.
---

# Conceptual Data Model

This skill turns messy product inputs into a clear conceptual model: the **core objects** and the **relationships** between them, with their **cardinality**.

The model serves four uses:
- Informing UX and IA, where objects drive screens and navigation
- Aligning designers with engineers
- Running client workshops
- Designing AI and agent workflows

Scope is conceptual only. Do not add attributes, CTAs, states or business rules unless the user asks. Write every deliverable in English.

It is part of **product-dev-workflow** (Define phase), and also works on its own. When a client repo exists, it follows the conventions in `product-dev-workflow/references/client-repo.md`, or the repo's own `product-truth/CONVENTIONS.md`, which wins.

## 0. Read existing truth first

If a client repo or Engagement Hub exists, read these before extracting anything:
- **`product-truth/01-context/glossary.md`:** the agreed terms. These names are already settled, so never re-ask them.
- **`product-truth/03-domain/objects/`:** the existing object registry and cards. If the product already has objects, this run **extends or corrects** the registry. It never rebuilds it from scratch. Note the highest `OBJ` number.
- **Decision log:** Confirmed and Assumed decisions about naming and structure. Never contradict a Confirmed DL silently; raise it as a conflict instead.
- **Open questions:** questions that touch the model. Don't answer them by guessing.
- **`research/`:** findings and the competitor vocabulary list, if they exist.

## 1. Gather inputs

Accept any mix of the following, and use whatever the user provides or the repo links to:
- **PRD or brief:** read it in full.
- **Existing screens:** Figma links (use the Figma tools if connected) or screenshots. Nouns in headers, tabs, list titles, cards and buttons are strong object signals.
- **Interview notes:** listen for the nouns people repeat and the verbs that connect them.
- **Client website URL:** read the public pages for the client's own vocabulary.
- **Competitor research:** use the feature matrix and vocabulary list to spot missing objects and terms that clash with the market. Competitor words never override the client's naming; raise a clash as a conflict instead.

If nothing is provided and no repo exists, ask for at least one input.

## 2. Extract candidates

Record each candidate in `notes/candidates.md` with:
- the term exactly as written
- where it came from (source and location)
- the sentence or screen it appears in

Record relationship candidates too, as verb phrases ("a teacher *grades* a submission").

Then separate them:
- **Objects:** things users create, find, view or manage, with their own identity and more than one instance.
- **Not objects:** attributes, states, actions, UI containers, and system internals. Keep these in a "set aside" list with a reason for each.

## 3. Resolve conflicts with the user (mid-run)

Whenever inputs disagree or are unclear, **stop and ask before going on**. Never guess. Conflicts to raise:
- **Synonyms:** different words for what may be the same object.
- **Homonyms:** one word used for different things.
- **Object or not:** whether a noun is its own object or an attribute of another.
- **Unclear cardinality:** one or many.
- **Contradiction with a Confirmed DL entry.**

How to ask:
- Use AskUserQuestion when available; otherwise ask in plain text.
- Group up to 4 conflicts per round.
- Show the evidence (source and exact wording), and offer the likely readings as options.

How to record the answer:
- **Settled:** draft a DL entry with the decision, its reason, and a status. Use **Confirmed (name, date)** if the person answering has authority, otherwise **Assumed**.
- **The user can't answer:** draft an **OQ** entry (question, why it matters for design, evidence, who can answer). The model then marks that element **Open** and keeps it generic.

**Naming rule:** always use the client's business language, never technical or invented terms. Keep other words as synonyms.

## 4. Build the model

**Core objects:** keep **5–15**. List other genuine objects as **supporting**; they appear in the doc and matrix but are not drawn on the whiteboard. If more than 15 look core, ask which to demote. In an existing registry, mark which registry objects are core for this model.

**Define each object** in one plain sentence plus one example instance. Give each statement a status: Known (with its source), Assumed (with its DL) or Open (with its OQ).

**Write each relationship** as plain verbs with cardinality, in both directions:
- "One **Teacher** teaches many **Classes**"
- "Each **Class** is taught by one **Teacher**"

Use only one-to-one, one-to-many and many-to-many. For a many-to-many relationship, check whether a hidden object sits between the two (Student ↔ Course often hides an **Enrollment**), and ask before adding one. Mark each side **required** or **optional**.

## 5. Validate with user scenarios

Pick **3–5 key user tasks** from the inputs. Trace each one through the model:
- Is every noun the task needs an object or a relationship?
- Can the user move from object to object the way the task requires?
- Does each cardinality hold?

Fix the gaps, asking the user if a fix changes an earlier decision. Record each scenario and its result.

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

## 8. Final check

- Every object traces back to at least one input or an existing product-truth file.
- Every statement has a status, and every Assumed or Open one cites a DL or OQ.
- No Confirmed decision is contradicted without being raised.
- Every relationship is written in both directions with cardinality.
- There are 5–15 core objects.
- Names are identical across the whiteboard, doc, matrix and glossary entries.

When you deliver, give one line on the shape of the model (for example "9 core objects centred on Enrollment"), then the three deliverables, then the most important open question, then a note that the phase-end package is ready.
