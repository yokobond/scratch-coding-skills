# scratch-coding-skills

Coding pattern skills for Scratch, built on top of [yokobond/scratch-skills](https://github.com/yokobond/scratch-skills).

## Directory Structure
- `skills/` — Distributable coding-pattern skills
- `dev/` — Internal workflows for authoring new skills (not published)
- `tmp/` — Test artifacts (gitignored)

## Adding a New Skill
Run `dev/scratch-skill-creator` first, then `dev/scratch-skill-tester`.

## Dependency
Editor-operation skills (`scratch-project-edit`, `scratch-project-file`, `scratch-project-inspect`, `scratch-block-dragging`) live in `yokobond/scratch-skills` and are pulled in transitively via `apm.yml`.
