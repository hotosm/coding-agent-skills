---
name: refactor
description: Use before any refactor, restructure, cleanup, "simplify", "split this file", code migration or code-health task. Behaviour-preserving changes only.
---

# Refactors and migrations

A refactor changes structure, not behaviour. Follow the coding-guidelines
skill, plus:

1. Lock in behaviour first. Find the tests that cover the code. If there
   aren't enough, add tests that pin down what it does now (bugs included),
   and get them green before touching anything.
2. State the goal in one line, and drop anything that doesn't serve it.
3. Go in small steps (extract, inline, rename, move) and run the tests after
   each one.
4. A good refactor usually shrinks the code. Inline premature helpers, remove
   unneeded state, merge duplicates. If yours grows, justify it.
5. No abstractions with a single implementation, interfaces just "for
   testability", or layers that only pass calls through.
6. Keep public interfaces stable unless changing them is the point. If they
   change, update every caller in the same change.
7. Stay in the area you were asked to touch.
8. Found a bug? Report it, don't fix it quietly in the same change.
9. For big repetitive migrations, lean on the test suite and automated
   checks, and keep each change small enough for a human to review.
10. Report before and after: lines, max nesting, function length, files
    touched.

Done when the tests are unchanged and green, the code is simpler, and the
diff reads as pure structure.
