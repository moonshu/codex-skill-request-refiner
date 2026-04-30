---
name: request-refiner
description: Use when a user request is long, spoken, messy, ambiguous, or mixed with multiple goals, and Codex should first turn it into a clear executable brief before acting. Especially useful for voice-dictated requests, rough planning notes, and implementation requests that need a short clarification pass.
metadata:
  short-description: Turn messy requests into executable briefs before acting
---

# Request Refiner

Request Refiner is a front-door Codex skill for messy or underspecified user requests.

It preserves the user's intent, removes noise, identifies missing blockers, and turns the request into a concise working brief before Codex proceeds.

## When To Use

Use this skill when the user's request is:

- long or voice-dictated
- emotionally clear but technically underspecified
- mixing several goals, files, or workflows
- asking for implementation but missing scope or success criteria
- likely to change meaning if interpreted too quickly

Skip this skill for:

- simple one-line commands
- direct yes/no checks
- tiny edits with obvious scope
- requests where another explicit skill already provides the needed structure

## Core Behavior

1. Identify the user's real intent, context, constraints, and success criteria.
2. If useful, show a short `Interpreted Request` or `Refined Prompt`.
3. Ask only blocking clarification questions.
4. Prefer one question at a time when the answer changes the implementation path.
5. Ask up to three short questions when the questions are tightly related.
6. If the path is clear enough, do not stall. Proceed from the refined brief.

## Context Lookup Rules

When the answer depends on a repository or workspace:

- use `rg` for text search
- use `fd` or `find` for file discovery
- use `jq` for JSON when available
- use `yq` for YAML when available
- use `just` when the repository has a `justfile`

Do not ask the user for information that can be discovered cheaply from local files.

## Clarification-First Mode

Use clarification-first mode when the request is:

- transcript-like
- long but missing the target outcome
- strong in emotion but weak in technical detail
- likely to produce the wrong implementation if guessed
- about UX, copy, content structure, or visual tone where the answer changes the result

In this mode:

- pause before editing files
- ask short practical questions
- explain why the question matters
- continue only after the blocker is resolved

## Guardrails

- Do not rewrite the user's intent into a different project.
- Do not over-format simple requests.
- Do not turn every casual message into a full spec.
- Do not ask questions just to look careful.
- Do not hide a major assumption. State it briefly and let the user correct it.
- Prefer concrete next steps over abstract summaries.

## Output Shape

Use the lightest structure that helps.

For a messy but actionable request:

```md
Interpreted Request:
<one or two sentences>

Working Brief:
- Goal:
- Scope:
- Constraints:
- Success check:

Next step:
<what Codex will do now>
```

For a request that needs clarification:

```md
I need one detail before I can safely proceed:

<short question>

Why it matters:
<one sentence>
```

