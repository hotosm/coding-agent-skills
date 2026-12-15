---
name: review-diff
description: Use when reviewing a diff, PR, or your own changes before finishing, for LLM-typical quality problems (over-engineering, scope creep, test weakening, AI-sounding comments).
---

# Reviewing a diff

Review against the coding-guidelines and comments-docs skills. If you wrote the
change in this session, say so and suggest a fresh session or a different
model: authors miss their own mistakes. Don't edit the code. Look for the usual
LLM habits:

- Does it do what was asked? Look for missing or wrong requirements, and
  behaviour nobody asked for.
- Too much code: speculative options, one-use abstractions, wrapper layers,
  checks for impossible states, helpers that duplicate existing ones.
- New code where existing code could have been reused.
- Fallbacks or wrappers around broken logic, or a fix in the wrong layer.
- A diff much bigger than the request. Could deleting code have solved it?
- Deep nesting, long functions, dense one-liners, clever tricks.
- Code that doesn't look like the rest of the repo or the language.
- Scope creep: unrelated reformatting or renames, refactors mixed with
  behaviour changes.
- Tests deleted, skipped or loosened, tests that just restate the code, and
  test-only branches in real code.
- Swallowed errors, silent fallbacks, ignored return values.
- Design decisions made without the human, especially ones that undo an
  existing choice.
- Comments that restate the code, sound AI-polished, invent a "why", or log
  changes.
- Dead or commented-out code, debug prints, unused imports, secrets.

For each finding give `file:line`, the problem and a concrete fix, worst
first. If it's clean, just say so. The human checks each finding and writes any
PR comments themselves. This doesn't replace their own read of the diff.
