# Agent skills

Personal skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Skills

| Skill | Description |
|---|---|
| [agent-sdlc](./skills/agent-sdlc/) | Lifecycle for AI coding agents: a router that sends each role or task to a few short, sourced files (spec, writing code, testing, review, delegation, harness) |
| [artifact](./skills/artifact/) | Publish a report, explainer, dashboard, table, or mockup as a live here.now page |
| [durable-quality](./skills/durable-quality/) | Standing quality baseline for AI-assisted coding: intent, proof, structure, ownership, and risk-scaled review |
| [mtg-deckbuilding](./skills/mtg-deckbuilding/) | Build, tune, audit, and upgrade Magic: The Gathering decks from a fixed card collection across 60-card, Commander, Limited, and variant formats |
| [x-dev-launch](./skills/x-dev-launch/) | Structure developer tool launch posts, benchmark posts, and 45-second product demo scripts for X |

`artifact` routes the form, then loads `here-now` to host the page. Form rules live in `references/`. HTML shells live in `templates/`.

`durable-quality` includes references, checklists, playbooks, and examples. Load it before writing code to prevent vibe rot and keep quality high.

## Install

Clone the repository, then symlink each skill so this repo stays the source of truth:

```bash
git clone https://github.com/watzon/agent-skills ~/Projects/personal/agent-skills
ln -s ~/Projects/personal/agent-skills/skills/agent-sdlc ~/.agents/skills/agent-sdlc
ln -s ~/Projects/personal/agent-skills/skills/artifact ~/.agents/skills/artifact
ln -s ~/Projects/personal/agent-skills/skills/durable-quality ~/.agents/skills/durable-quality
ln -s ~/Projects/personal/agent-skills/skills/mtg-deckbuilding ~/.agents/skills/mtg-deckbuilding
ln -s ~/Projects/personal/agent-skills/skills/x-dev-launch ~/.agents/skills/x-dev-launch
```

For `agent-sdlc`, also paste the two-line pointer from [its README](./skills/agent-sdlc/README.md#point-to-it-from-your-project) into each project's `AGENTS.md` or `CLAUDE.md`, so agents find it.

`artifact` also needs the `here-now` skill:

```bash
npx skills add heredotnow/skill --skill here-now -g
```


## Contributing

Add each skill under `skills/<skill-name>/` with a required `SKILL.md`. Put detailed material in `references/`, reusable templates in `examples/`, and deterministic utilities in `scripts/`.

## License

MIT © Chris Watson
