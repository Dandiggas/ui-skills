# ui-skills

UI design skills for coding agents, collected in one place. Each folder under `skills/` is one skill (a set of instructions an agent loads for a task).

None of these skills are mine. Each one is a copy from its author's public repo, and each keeps its own licence (see `LICENSES/`): MIT for the first three sources, Apache-2.0 for impeccable.

## Install

Copy the folders you want from `skills/` into your agent's skills folder. For Claude Code that folder is `~/.claude/skills/`.

```bash
git clone https://github.com/Dandiggas/ui-skills.git
cp -R ui-skills/skills/* ~/.claude/skills/
```

## What is here

| Skills | Author | Source | Copied |
|---|---|---|---|
| `design-taste-frontend` | Leon Lin | https://github.com/leonxlnx/taste-skill (`skills/taste-skill`) | 8 Dec 2026, commit `952435f` |
| `emil-design-eng`, `animate`, `animate-expo`, `animation-performance`, `animation-vocabulary`, `apple-design`, `ask-emil`, `ask-sonner`, `break-ui`, `choreograph`, `find-animation-opportunities`, `fix-layout-shift`, `gestures`, `improve-animations`, `learn-taste`, `mobile-native`, `pick-ui-library`, `remove-animations`, `review-animations`, `write-swift` | Emil Kowalski | https://github.com/emilkowalski/skill | 8 Dec 2026, commit `f2a50de` |
| `baseline-ui`, `improve-ui`, `extract-taste`, `create-design-md`, `component-canvas`, `create-canvas`, `fixing-accessibility`, `fixing-motion-performance`, `fixing-metadata` | Julien Thibeaut | https://github.com/ibelick/skills | 8 Dec 2026, commit `aa3806d` |
| `impeccable` | Paul Bakaus | https://github.com/pbakaus/impeccable (`.agents/skills/impeccable`), site https://impeccable.style | 8 Dec 2026, commit `9196bd7`, unmodified |

## Where to start

- A quick clean-up of a screen: `baseline-ui`.
- An audit with fix plans and no code edits: `improve-ui`.
- A full visual direction: `design-taste-frontend`.
- An all-round design pass with its own commands (polish, critique, audit): `impeccable`.
- Animation and interaction polish: `emil-design-eng`, then `review-animations`.
- A written record of a product's design rules: `create-design-md`.

For newer versions, go to the source repos above.
