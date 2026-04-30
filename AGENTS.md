# AGENTS.md

This repository contains one public Codex skill: `request-refiner`.

When helping a user customize this repository, keep the package public-safe and small.

## Default Workflow

1. Read `CUSTOMIZE_WITH_CODEX.md`.
2. Inspect `request-refiner/SKILL.md`.
3. Ask only customization questions that affect behavior.
4. Propose a small patch plan before editing.
5. Keep examples aligned with the final skill behavior.
6. Check for private paths, secrets, and project-specific assumptions before finishing.

## Public Safety Rules

Do not add:

- API keys, tokens, passwords, or secrets
- local machine paths such as `/Users/...`
- private project names
- internal company or client data
- hidden personal workflow assumptions unless the user explicitly wants them published

## Scope Rules

This repo should stay focused on request refinement.

Do not turn this skill into:

- a full planning framework
- a QA gate
- a code review system
- a research orchestrator
- a general agent operating manual

If the user wants those behaviors, suggest creating a separate skill.

## Files You Usually Edit

- `request-refiner/SKILL.md`
- `request-refiner/agents/openai.yaml`
- `examples/before-after.md`
- `README.md`
- `CUSTOMIZE_WITH_CODEX.md`

## Done Check

Before saying the repo is ready:

- run a text scan for private paths and obvious secrets
- verify the skill directory still contains `SKILL.md`
- verify the install instructions in `README.md` still match the repo layout
- summarize what changed in plain language

