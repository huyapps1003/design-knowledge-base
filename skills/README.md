# Skills: AI product design workflow

Agent skills for running a client product design engagement. Each skill is a folder with a `SKILL.md`, the standard skill format, so Claude and other agent tools can load it directly.

These files are **instructions to follow, not knowledge notes**. They contain no client data.

**Loading:** each skill is linked from `.claude/skills/`, so Claude Code finds it when this repo is open. Other tools can open the `SKILL.md` directly. On Windows, clone with `git config --global core.symlinks true` and Developer Mode on, or the links arrive as plain text files.

## Workflow

`product-dev-workflow` is the orchestrator. It tracks the phase, checks that each skill has its inputs, runs the skills, and at the end of each phase saves results to the client's private repo as a pull request.

| Phase | Skill | Status |
|---|---|---|
| — | [product-dev-workflow](./product-dev-workflow/SKILL.md) | built |
| 1 Discover | [competitor-research](./1-discover/competitor-research/SKILL.md): market landscape + shortlist, optional design brief | built |
| 1 Discover | [competitor-ux-research](./1-discover/competitor-ux-research/SKILL.md): UX teardown of the shortlist | built |
| 1 Discover | [media-scan](./1-discover/media-scan/SKILL.md): what people already say in public about a problem | built |
| 1 Discover | [interview-prep](./1-discover/interview-prep/SKILL.md): interview guide, screener and note sheet for users or stakeholders | built |
| 1 Discover | [research-synthesis](./1-discover/research-synthesis/SKILL.md): interviews and test notes → RES-F findings | built |
| 1 Discover | [journey-map](./1-discover/journey-map/SKILL.md): how a persona does it today, and the moments worth designing for | built |
| 2 Define | [problem-framing](./2-define/problem-framing/SKILL.md): problem, personas, scope, PRD | built |
| 2 Define | [concept-ideation](./2-define/concept-ideation/SKILL.md): many ideas → 1–3 testable concepts | built |
| 2 Define | [concept-storyboard](./2-define/concept-storyboard/SKILL.md): a concept as a six-frame story, and a short session to get reactions | built |
| 2 Define | [concept-review](./2-define/concept-review/SKILL.md): continue, change, pause or stop a concept, based on the evidence | built |
| 2 Define, or any phase | [stakeholder-pitch](./2-define/stakeholder-pitch/SKILL.md): a short pitch for one decision, with prep notes and a decision record | built |
| 2 Define | [conceptual-data-model](./2-define/conceptual-data-model/SKILL.md) | built |
| 2 Define | [user-flows](./2-define/user-flows/SKILL.md): key flows per persona, validated against objects | built |
| 3 Design | [ia-navigation](./3-design/ia-navigation/SKILL.md): screen inventory, sitemap, navigation | built |
| 3 Design | [design-system-audit](./3-design/design-system-audit/SKILL.md): maturity profile of an existing design system, and its fit to this product | built |
| 4 Validate & deliver | [usability-test-plan](./4-validate/usability-test-plan/SKILL.md): tests Assumed decisions | built |
| 4 Validate & deliver | [design-handoff-spec](./4-validate/design-handoff-spec/SKILL.md): per-screen spec for engineering | built |

New phase skills go in the folder for their phase: `1-discover/`, `2-define/`, `3-design/` or `4-validate/`.

## Standalone skills

Skills that work independently of the phase workflow go in `skills/standalone/`. There are none yet.

## The Discover chain

```
competitor-research ──shortlist──▶ competitor-ux-research ──findings──▶ competitor-research (brief, optional)
 market + who competes              UX teardown of 3-5 rivals             personas, IA, flows, specs
```

Start with `competitor-research` when you only have a product URL. Skip straight to `competitor-ux-research` when you already know the competitors.

## Where client knowledge goes

Never in this repo. Each client has its own **private project workspace**, created from [`templates/project-workspace/`](../templates/project-workspace/README.md), using the product-truth structure:
- research as evidence
- Known/Assumed/Open statuses
- DL decisions, OQ open questions and OBJ object cards

See [client-repo.md](./product-dev-workflow/references/client-repo.md).

## Handoffs

- **competitor-research** produces RES-F market findings and a shortlist. `competitor-ux-research` reads the shortlist.
- **competitor-ux-research** produces RES-F findings, a feature matrix and a vocabulary list. The data model and the optional design brief read them.
- **media-scan** produces a sheet of anonymised observations that `research-synthesis` reads, and topics for `interview-prep`.
- **interview-prep** produces an interview guide and a note sheet. `research-synthesis` reads the filled note sheet; `problem-framing` also reads stakeholder notes.
- **research-synthesis** produces RES-F findings that `problem-framing` reads, and after a test it confirms or overturns Assumed DLs. When people reacted to a concept, `concept-review` reads the result.
- **journey-map** produces a journey file per persona. `problem-framing` and `concept-ideation` read its focus moments; when it's an assumption map, `interview-prep` reads its riskiest guesses.
- **problem-framing** produces the product brief, personas and `R` requirements. The data model and user flows read them.
- **concept-ideation** produces a chosen concept (a draft DL) and riskiest assumptions. The data model and user flows read the concept; the test plan reads the assumptions.
- **concept-storyboard** produces a storyboard and a session guide. `research-synthesis` reads the session notes; the data model and user flows read the holes it finds.
- **concept-review** produces a one-page review and a draft DL on what to do with a concept.
- **stakeholder-pitch** produces a deck or one-pager, private prep notes, and a decision record that can confirm, change or withdraw a DL.
- **The data model** produces OBJ cards and glossary terms. User flows and IA read these.
- **user-flows** produces `FL` flows. IA, the test plan and the handoff spec read them.
- **ia-navigation** produces the `SCR` screen map. The test plan and handoff spec read it.
- **design-system-audit** produces RES-F findings and a design system summary. IA and the handoff spec read the summary; the audit reads objects, flows and the screen map to check the system fits the product.
- **usability-test-plan** produces an observation sheet that `research-synthesis` reads.
- **Every skill** returns a phase-end package. The orchestrator numbers its IDs and opens one pull request per phase.
