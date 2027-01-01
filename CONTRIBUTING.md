# Contributing

Everyone, people and AI agents alike, changes this repo through pull requests. Nobody pushes to `main`.

## The flow

1. Branch from `main`: `skill/<name>`, `pattern/<name>`, `workflow/<name>`, `project/<name>` or `chore/<what>`.
2. Make the change. New notes start as `status: draft`.
3. Open a pull request and fill in the template checklist.
4. The owner in [`.github/CODEOWNERS`](./.github/CODEOWNERS) reviews it. Agents can open PRs but never approve them.
5. Merge with squash.

## Status lifecycle

| Status | Meaning | Who sets it |
|---|---|---|
| `draft` | Written, not yet proven | Author |
| `reviewed` | Read by someone else and used on at least one real project | Reviewer |
| `final` | Used on two or more projects with a good rating; AI tools should prefer it | Owner |
| `outdated` | Superseded; keep as history and link to the replacement | Anyone, in a PR |

## Adding a skill

1. Put it in `skills/<phase>/<skill-name>/SKILL.md` (`1-discover`, `2-define`, `3-design`, `4-validate`), or `skills/standalone/` if it runs outside the phase workflow.
2. Add a row to [`skills/README.md`](./skills/README.md) and, for phase skills, to the orchestrator's table.
3. Link it so Claude Code loads it: `ln -s ../../skills/<phase>/<skill-name> .claude/skills/<skill-name>`.
4. Add an owner line to CODEOWNERS.
5. Test it on one real run and log that run in `workflows/`.
6. Add an entry to [`CHANGELOG.md`](./CHANGELOG.md).

## Writing token-efficient skills

The team runs on plan usage limits, and every skill's text is loaded into every run. When adding or changing a skill:

- **Keep `SKILL.md` under about 6 KB.** It holds the core steps. Specs, templates and end-of-run steps go in `references/`, and the skill says when to read each one.
- **Subagents use the cheapest model that works.** Research and drafting subagents use `model: "sonnet"`. The main session handles judgement and synthesis.
- **Give every subagent a budget:** max tool calls and max output length.
- **Pass paths, not contents.** Agents read indexes first and open only what they need.
- **Support partial reruns.** A user fixing one section shouldn't have to rerun the whole skill.
- **Write an `INDEX.md`** in any folder of notes the skill creates, one line per file.

## Changing a skill

Skill changes alter what everyone's AI does, so:
- describe what changed in behaviour, not just in text
- add a CHANGELOG entry (`Added`, `Changed`, `Fixed`, `Removed`) with the PR link
- if outputs got worse after a change, the CHANGELOG is where to look first

## The feedback loop

After running a skill on a project, log it in `workflows/` from the `_template.md`: inputs, rating 1–5, token use, what worked, what to watch out for. In Claude Code, `/cost` gives the token figure; in the Claude app, note roughly how much of your usage the run took. Keep it generic. A rating of 3 or below should become a `skill-bug` issue against that skill.

## Demo projects

To start a demo or practice project, copy `templates/project-workspace/` (without its README) to `projects/<name>/`, mark it `(demo, not a client)` in `ENGAGEMENT.md`, and use public sources only. Branch as `project/<name>`.

## The one hard rule

**No confidential client data.** No real client names, URLs, briefs, research, screenshots or decisions. Rewrite the lesson as a generic pattern, or put the work in the client's private project workspace. Demo projects are fine because they use only public sources and are labelled as demos.

**Anonymise people too.** No real names, emails, usernames or handles of anyone, team members included. Use roles ("the workspace lead", "Participant A").
