---
name: design-handoff-spec
description: Write an engineering handoff spec from final designs - per screen, its purpose, linked flows and objects, components, every state, interactions, content, responsive behaviour, accessibility and data needs, plus edge cases and open questions for engineering. Reads Figma when connected. Use for "handoff spec", "dev handoff", "spec this for engineering".
---

# Design Handoff Spec

Gives engineering everything they need to build the designs without guessing. It is the last step in **product-dev-workflow**, and also works on its own. Follow the workspace's `product-truth/CONVENTIONS.md`.

The spec **explains the design**; it doesn't redraw it. Link Figma frames instead of copying visuals.

## 0. Read existing truth

Index first, then only what's needed:
- Screen map (`05-structure/screen-map.md`): which screens are in this release.
- Flows (`04-flows/`) and object registry (`03-domain/objects/`).
- Glossary: every label and message uses these terms.
- Decision log (especially decisions confirmed by testing) and open questions.
- The design system in use: the `## Design system summary` section of `research/*-design-system-audit.md` if the audit ran, otherwise a Design System artifact, a Figma library, or `patterns/` notes in the toolkit. Flag components the audit marked as drifted or missing. If the audit marked screen coverage *not yet checked*, check now that every screen in scope can be built from existing components, and list the new components needed.

## 1. Scope

Confirm with the user: the release or feature, the screens in scope (`SCR` IDs), and the Figma file or frames. If Figma is connected, follow the Figma tools' own skill instructions before reading designs; read only the frames in scope, using metadata first and full design context only for screens you're specifying.

## 2. Spec each screen

For each screen in scope:
- **Purpose** and the flows (`FL`) and requirements (`R`) it serves
- **Figma link** to the frame
- **Layout** and **components**, named as in the design system. Flag anything custom or detached
- **States:** default, loading, empty (first use and no results), error, partial, disabled, permission-limited, offline if relevant. Each state either linked to a frame or described
- **Interactions:** what each control does, validation rules, confirmations, undo, transitions that matter
- **Content:** labels, helper text, errors and empty-state copy, all using glossary terms; mark copy that's still a placeholder
- **Data:** each field or value mapped to its object (`OBJ`) and relationship; sorting, filtering, pagination; character limits
- **Responsive behaviour:** what changes at each breakpoint
- **Accessibility:** focus order, keyboard behaviour, labels for icons and inputs, announcements for dynamic changes, contrast or motion concerns

## 3. Cross-cutting

- **Edge cases:** long names, many or zero items, concurrent edits, timeouts, deleted related objects
- **Permissions:** what each persona can see and do on each screen
- **Analytics events** only if the client has asked for them
- **Dependencies:** what engineering needs from APIs or other teams

## 4. Open questions for engineering

List what design can't decide alone (technical limits, performance, data availability), each as `OQ-new-n` with who should answer.

## 5. Deliverable

**Handoff spec doc** (Docs type; fallback .docx), named `<Client> — Handoff Spec — <Release> — <YYYY-MM-DD>`:
1. Scope and links (Figma, flows, screen map)
2. Global rules: design system, breakpoints, accessibility baseline, content rules
3. One section per screen (section 2 fields, states as a table)
4. Edge cases and permissions matrix
5. Open questions
6. Change log, so engineering can see what changed between versions

If Figma is connected and the user agrees, add annotations or Dev Mode links to the frames as well.

## 6. Phase-end package

- **Spec link** in `ENGAGEMENT.md` deliverables.
- **Screen map updates:** status of each `SCR` (specified, in build).
- **Glossary entries** for any final UI terms that were new.
- **Draft OQs** for engineering; **draft DLs** for any decision made while specifying.
- **Case study notes:** what changed between the first flows and the final spec, for the case study.

## 7. Final check

- Every screen in scope has every state covered.
- Every label and message uses glossary terms.
- Every data field maps to an object.
- Components match the design system, and custom ones are flagged.
- Accessibility notes exist for every interactive screen.
- No decision in the spec contradicts a Confirmed DL.
