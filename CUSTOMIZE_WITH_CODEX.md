# Customize Request Refiner With Codex

This file is a launcher-style guide for adapting `request-refiner` to your own workflow.

Open this repository in Codex, then paste one of the prompts below.

## Quick Customization Prompt

```text
Read this repository and customize request-refiner for my workflow.

Keep the skill small. Do not turn it into a planning framework.

Ask me only the questions that change the skill behavior. Then update:
- request-refiner/SKILL.md
- request-refiner/agents/openai.yaml
- examples/before-after.md if the examples should match my workflow

Preserve the core purpose:
- refine messy requests into executable briefs
- ask only blocking clarification questions
- proceed when safe

Before editing, show me:
1. what you think my workflow needs
2. what sections you will change
3. what you will not change
```

## Questions Codex Should Ask You

If you want Codex to interview you first, use this prompt:

```text
Use request-refiner's own rules to interview me before customizing this skill.

Ask up to 5 practical questions about:
- what kind of requests I usually give Codex
- when I want Codex to ask before acting
- when I want Codex to proceed without asking
- what output format I prefer
- which tools or repositories Codex should inspect first

After I answer, propose a small patch plan before editing files.
```

## Common Customization Targets

Adjust these in `request-refiner/SKILL.md`:

- `When To Use`: make triggers match your work style
- `Skip this skill for`: prevent overuse
- `Context Lookup Rules`: add your preferred local tools
- `Clarification-First Mode`: define when Codex must pause
- `Output Shape`: match your preferred brief format

Adjust this in `request-refiner/agents/openai.yaml`:

- `display_name`
- `short_description`
- `default_prompt`
- `allow_implicit_invocation`

## Safe Customization Rules

When adapting this skill:

- do not add private local paths
- do not add API keys or secrets
- do not include private project names unless you intend to publish them
- do not make the skill ask too many questions by default
- do not make it block every simple task

## Validation Prompt

After customization, ask Codex:

```text
Review this request-refiner customization.

Check for:
- private paths or secrets
- unclear trigger conditions
- too many mandatory questions
- output format that is too heavy
- examples that do not match the skill

Then run a lightweight repo inspection and tell me whether it is ready to commit.
```

