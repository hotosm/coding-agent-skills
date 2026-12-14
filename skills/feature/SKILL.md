---
name: feature
description: Use before implementing a new feature, endpoint, module, script, or any substantial new code.
---

# New features

Follow the coding-guidelines skill, plus:

1. Restate what's being asked and how we'll know it's done. If inputs,
   outputs, errors or scope are unclear, ask. Design choices are the human's.
2. Find the closest existing feature (handler, model, test, migration) and
   copy its shape and naming.
3. If there are real design choices, use the plan skill first. Plan the
   smallest change to this codebase that does the job, not "build X from
   scratch". List files touched and any new types. Cut anything the
   requirement doesn't need, including "future-proofing".
4. Keep entry points thin and explicit, validating input there. Put the logic
   in a core that doesn't do IO, so it's easy to test.
5. Test as you go: happy path, edge cases, errors, using the repo's test
   style. If the human has written tests, code against those.
6. Use the dependencies already there. Ask before adding a package.
7. Check the "before you finish" list, then report what you built, how you
   checked it, and what you deliberately left out.
