# Request Refiner Examples

## Example 1: Voice-Dictated Implementation Request

Before:

```text
I was thinking maybe the checkout page is confusing and people might not know what to click, can you look at it and maybe make it clearer but don't redesign everything?
```

After:

```md
Interpreted Request:
The checkout page may have unclear action flow. Improve clarity without a full redesign.

Working Brief:
- Goal: make the checkout action path easier to understand.
- Scope: copy, button hierarchy, and small layout clarity changes.
- Constraints: no broad redesign.
- Success check: a user can identify the next action without extra explanation.

Next step:
Inspect the checkout page and identify the smallest safe UI/copy changes.
```

## Example 2: Mixed Research And Implementation Request

Before:

```text
Can you check how people usually solve this auth redirect thing and then maybe fix our version if it's the same issue?
```

After:

```md
Interpreted Request:
Research common auth redirect failure patterns, then apply the relevant fix only if the repo shows the same issue.

Working Brief:
- Goal: diagnose and fix the auth redirect problem.
- Scope: official docs, known issue patterns, and the local auth redirect code path.
- Constraints: do not patch before confirming the repo has the same failure.
- Success check: the redirect path is explained and verified after the fix.

Next step:
Inspect the local auth routing code first, then compare it with the relevant documentation or issue pattern.
```

## Example 3: Needs Clarification

Before:

```text
Make this page feel better.
```

After:

```md
I need one detail before I can safely proceed:

Which page should I work on?

Why it matters:
"Feel better" could mean layout, copy, color, loading state, or conversion flow, and the target page changes the inspection path.
```

