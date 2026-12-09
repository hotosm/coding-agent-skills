---
name: bugfix
description: Use before fixing a bug, error, crash, regression, or failing test/CI job.
---

# Bug fixes

Follow the coding-guidelines skill, plus:

1. Reproduce it first, with a failing test or a command that shows the bug.
   No repro, no fix. Dig further or ask.
2. Logs and stack traces are where you're most useful. Read them properly and
   narrow down where it goes wrong. Keep any secrets or user data in them out
   of external tools.
3. Find the root cause: where the bad value or state starts. Don't hide it
   with a guard where it crashed, a workaround or a second code path.
4. Make the smallest fix at the root cause. Often it's a line or two. Note
   nearby cleanups for later rather than doing them now.
5. Keep the repro as a regression test. It should fail before the fix and
   pass after.
6. Never go green by editing the test, skipping it, loosening assertions,
   swallowing the error or special-casing the test input.
7. If a fix doesn't work, re-read the error and question your assumptions.
   Don't just try the same thing again.
8. Anything touching live infra (restarts, migrations, config changes): tell
   the human what to run, don't run it yourself.
9. Search for the same bug elsewhere and mention it. Only fix what's in scope.
10. Report the root cause in a sentence or two, the fix, and how you know it
    works.
