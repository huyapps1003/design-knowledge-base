---
name: user-flows
description: Map the key user flows for each persona from the PRD requirements and the conceptual data model - trigger, steps, decisions, alternate and error paths, and the objects each step touches. Outputs flow diagrams on a whiteboard and a flow spec doc. Use for "map the user flows", "task flows", or after the data model.
---

# User Flows

Maps how each persona gets their key jobs done, step by step, through the product's objects. It is the last Define step in **product-dev-workflow** and feeds IA and navigation. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

Flows are **task-level**, not screen designs. For what people go through today, use `journey-map`. A step says what happens, not what it looks like.

## 0. Read existing truth

Index first, then only what's needed:
- `product-truth/01-context/product-brief.md` and the PRD requirements (Must and Should).
- `product-truth/02-users/`: personas and jobs.
- `product-truth/03-domain/objects/` registry: object names and relationships. Open individual cards only when a flow needs a relationship detail.
- Glossary, decision log, open questions.
- `product-truth/04-flows/`: existing flows. Extend or correct; never duplicate. Note the highest `FL` number.
- Teardown findings (`competitor-ux-research`) for benchmark flows, if relevant.

If there's no PRD or object model, say which flows will be weaker and ask whether to continue.

## 1. Pick the flows

Choose **3–7 key flows**: every Must requirement should be covered by at least one. For each, note persona, job, the requirements it covers (`R-nn`), and why it's key. Confirm the list with the user before mapping (one AskUserQuestion round).

## 2. Map each flow

For each flow:
- **Trigger:** what starts it (a need, a notification, a deadline).
- **Entry points:** where the user can start from.
- **Preconditions:** what must already exist (objects, permissions).
- **Happy path:** numbered steps. Each step is one of: **user action**, **system response**, or **decision** (with its branches). Name the object (`OBJ`) and the verb from the data model.
- **Alternate paths:** valid other routes (e.g. bulk vs single).
- **Error, empty and edge cases:** nothing to show yet, no permission, validation failure, partial completion, interruption.
- **Exit:** the end state, and what the user sees or gets.
- **Handoffs:** where another persona continues the flow.

## 3. Validate against the model

For every step, check:
- each noun is an object or relationship in the registry
- the relationship and cardinality allow the move (e.g. one class → many students)
- the persona has a reason and permission to be there

Gaps → ask the user. A missing object becomes a note for `conceptual-data-model`; an unanswerable question becomes `OQ-new-n`. Never add objects silently.

## 4. Deliverables

- **Flow whiteboard** (Whiteboard type; fallback FigJam via `generate_diagram`, or a Mermaid page): one flowchart per flow. Rectangles for user actions, rounded for system responses, diamonds for decisions, red-outlined paths for errors. Label each with its `FL` ID and persona.
- **Flow spec doc** (Docs type; fallback .docx): per flow, the section 2 fields as a table, plus the validation notes.

Name them `<Client> — User Flows — <YYYY-MM-DD>`.

## 5. Phase-end package

- **Flow files** `product-truth/04-flows/FL-nn-<slug>.md`, numbered from the highest existing `FL`: header, persona, requirements covered, trigger, steps (with OBJ references), alternates, error cases, exit, status per step (Known / Assumed / Open).
- **Flow index rows** for `product-truth/04-flows/README.md`.
- **Model gaps** for `conceptual-data-model`.
- **Draft DL and OQ entries** (`DL-new-n`, `OQ-new-n`).
- **Coverage table:** requirement → flows, with any Must left uncovered.

## 6. Final check

- Every Must requirement is covered by a flow.
- Every step names a real object and a verb from the model.
- Every flow has error and empty cases.
- Glossary terms only; no invented names.
- Diagrams and spec doc match step for step.
