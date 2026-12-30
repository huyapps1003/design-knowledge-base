---
name: ia-navigation
description: Design the information architecture and navigation from the object model and user flows - screen inventory, object-based grouping, sitemap per persona, navigation model and labels, validated by walking every flow. Outputs a sitemap whiteboard, an IA doc and a screen inventory sheet. Use for "IA", "sitemap", "navigation", "screen map", or after user flows.
---

# IA and Navigation

Turns objects and flows into a **structure**: which screens exist, how they're grouped, and how each persona moves between them. It is the first Design step in **product-dev-workflow** and feeds UI design and the handoff spec. It also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

The approach is **object-first**: screens come from objects (list, detail, create/edit) and from flow steps, not from a feature list.

## 0. Read existing truth

Index first, then only what's needed:
- Object registry (`03-domain/objects/`) and relationships.
- Flows (`04-flows/`): every flow and its steps.
- Personas (`02-users/`), glossary, decision log, open questions.
- `05-structure/`: an existing screen map to extend. Note the highest `SCR` number.
- Teardown findings for competitor navigation patterns and the vocabulary list.
- The `## Design system summary` section of `research/*-design-system-audit.md`, if the audit ran: existing navigation components and patterns to build on.

Without flows, say the IA can't be validated and ask whether to continue.

## 1. Screen inventory

Build the list of screens from two sources:
- **Objects:** for each core object, which of list / detail / create / edit / settings it needs.
- **Flows:** every step that needs a place the user is in. Merge with object screens where they're the same place.

For each screen: `SCR` ID, name (glossary term), purpose, primary object, personas who use it, flows that pass through it (`FL`), and the requirements it serves.

## 2. Group and structure

- Group screens by object and by the persona's mental model (from `02-users/` jobs), not by system modules.
- Decide hierarchy depth. Keep key flows within 3 levels from the entry point.
- Note where personas share screens with different permissions vs need separate areas.

When grouping options are genuinely different (e.g. organise by class vs by subject), present 2 options with trade-offs and let the user choose. The choice becomes a draft DL.

## 3. Navigation model

Define:
- **Global navigation** per persona: 4–7 top-level items, labels from the glossary
- **Local navigation** within an area (tabs, side nav)
- **Contextual links** between related objects (from relationships in the model)
- **Entry points:** home or dashboard content per persona, notifications, search, deep links
- **Cross-persona handoffs:** where one persona's action lands in another's view

Check labels against the teardown vocabulary list. If the client's term differs from the market, keep the client's term and note the difference.

## 4. Validate by walking the flows

Walk every flow through the structure. For each, record the path (screens in order), the number of steps from entry, and any dead ends, missing links or label confusion. Fix the structure, or raise conflicts with the user. Suggest a tree test or card sort (with the tasks to use) for any grouping marked Assumed.

## 5. Deliverables

- **Sitemap whiteboard** (Whiteboard type; fallback FigJam via `generate_diagram`, or a Mermaid page): one tree per persona, screens labelled with `SCR` IDs, global nav highlighted, contextual links dashed.
- **IA doc** (Docs type; fallback .docx): principles, structure, navigation model, labels, flow walkthroughs, options considered, open questions.
- **Screen inventory** (Sheets type; fallback .xlsx): the section 1 fields, plus nav location.

Name them `<Client> — IA — <YYYY-MM-DD>`.

## 6. Phase-end package

- **`product-truth/05-structure/screen-map.md`:** header, screen table with `SCR` IDs, hierarchy per persona, navigation model, status per line.
- **Glossary entries** for nav labels that are new.
- **Draft DL entries** for structural choices; **draft OQs**.
- **Test suggestions** for Assumed groupings.

## 7. Final check

- Every flow step maps to a screen, and every screen serves a flow or an object.
- Every key flow is reachable within 3 levels.
- All labels are glossary terms.
- Sitemap, doc and sheet use the same IDs and names.
