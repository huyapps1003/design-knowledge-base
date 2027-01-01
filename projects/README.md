# Demo projects

Practice projects the team uses to learn and test the AI design workflow. Each folder is a full project workspace, built from [`templates/project-workspace/`](../templates/project-workspace/README.md), so it shows what a real engagement looks like end to end.

**These are not clients.** Every demo uses public sources only and says `(demo, not a client)` in its `ENGAGEMENT.md`. Real client work goes in a separate private repo.

| Project | Domain | Phase reached | Skills run |
|---|---|---|---|
| [GrowHall](./growhall/ENGAGEMENT.md) | IB Diploma content platform | 1 Discover (early Define trial) | competitor-research, interview-prep, journey-map, problem-framing, concept-ideation, concept-storyboard, stakeholder-pitch |
| [Toddle](./toddle/ENGAGEMENT.md) | IB / K-12 teaching and learning platform | 1 Discover | competitor-research |

## Using a demo

- **To learn the workflow:** read `ENGAGEMENT.md`, then `research/`, then `deliverables/`.
- **To train on the workflow:** follow [`team/training.md`](../team/training.md). GrowHall is the worked example, Toddle the exercise.
- **To practise the next step:** branch `project/<name>`, run the next skill (both demos are ready for `competitor-ux-research` on their top competitors, then `conceptual-data-model`) and open a PR, just as you would on a client repo.
- **To test a skill change:** rerun the skill on a demo and compare the output with what's already there.

## Starting a new demo

Copy `templates/project-workspace/` (without its README) to `projects/<name>/`, fill in `ENGAGEMENT.md` with `(demo, not a client)`, and add a row to the table above.
