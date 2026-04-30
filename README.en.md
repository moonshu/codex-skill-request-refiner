# Codex Skill: Request Refiner

Request Refiner is a small Codex skill that turns messy, long, or voice-dictated requests into clear executable briefs before Codex acts.

It is useful when a prompt has the right intent but not enough structure yet.

## What It Does

- extracts the real goal from a rough request
- separates scope, constraints, and success criteria
- asks only blocking clarification questions
- avoids over-planning simple requests
- helps Codex proceed from a clean working brief

## Quick Example

User prompt:

```text
I kind of want to clean up this repo and maybe make the README better and also check if the build still works, but don't overdo it.
```

With Request Refiner:

```md
Interpreted Request:
You want a light cleanup pass focused on README clarity and basic build confidence, without broad refactoring.

Working Brief:
- Goal: improve README clarity and verify the repo still builds.
- Scope: docs and minimal verification only.
- Constraints: avoid unrelated refactors.
- Success check: README reads clearly and the build command passes or reports a clear blocker.

Next step:
Inspect the repo README and package scripts, then propose the smallest safe cleanup.
```

## Install

Copy the `request-refiner/` folder into your Codex skills directory.

Typical local setup:

```bash
mkdir -p ~/.codex/skills
cp -R request-refiner ~/.codex/skills/request-refiner
```

If you keep skills in a version-controlled folder, use a symlink instead:

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/codex-skill-request-refiner/request-refiner ~/.codex/skills/request-refiner
```

Restart Codex if the skill does not appear immediately.

## How To Use

In Codex, call it explicitly:

```text
$request-refiner
```

Or paste a rough request and ask:

```text
Use Request Refiner on this before acting:
<your rough request>
```

## Customize It With Codex

This repository includes a Codex-readable customization guide:

- [CUSTOMIZE_WITH_CODEX.md](CUSTOMIZE_WITH_CODEX.md)

Open this repo in Codex and say:

```text
Read CUSTOMIZE_WITH_CODEX.md and help me adapt request-refiner for my own workflow.
```

## Repository Layout

```text
request-refiner/
  SKILL.md
  agents/openai.yaml
  assets/
    request-refiner.png
    request-refiner-small.png
    request-refiner-small.svg
examples/
  before-after.md
CUSTOMIZE_WITH_CODEX.md
```

## What To Edit First

If you want to customize the skill, start with these sections in `request-refiner/SKILL.md`:

- `When To Use`
- `Core Behavior`
- `Clarification-First Mode`
- `Output Shape`

## Notes

- This repository does not include API keys, local machine paths, or private workflow data.
- The skill is intentionally small. It should refine requests, not replace planning, review, or QA skills.

## License

MIT

