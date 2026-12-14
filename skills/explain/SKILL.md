---
name: explain
description: Use after implementing a change, before review or merge, or when the human asks how some code works or why it was done that way. Walks the developer through it in plain language so they can own, debug and change it, and makes sure the "why" is written down.
---

# Explaining code

The goal is that the human can explain, debug and change this code without
you, now and in six months. Green tests and tidy code aren't the same as
understanding it. Reading an explanation builds a little understanding.
Doing some of the thinking builds a lot more. So explain, get them to
engage, and leave the reasons somewhere that outlasts this chat.

## Pick the depth

Ask, or go by the change:

- **Quick**, for small or routine changes: what and why, key decisions,
  risks. A few lines.
- **Walkthrough**, for anything new to them, risky, or that they'll
  maintain: everything below, including the questions.

A walkthrough takes longer. That's the point, but don't put a one-line fix
through it.

## How to explain

- Big picture first: what it's for and the rough shape of the solution.
  Then point at the few lines that show it working. People understand code
  by forming an idea and checking it against key lines, so give them both.
- Plain words. Define any jargon the first time, in a few words.
- Be concrete. Trace a real input through it: "a task with no features
  hits `validate()` at `tasks.py:42` and returns 400".
- Follow the order things run in, not the order of the files.
- Pick the 3-5 things that matter. Skip boilerplate and don't narrate line
  by line. If you cover everything, nothing sticks.
- No praise, no selling. Say what you're unsure of.

## What to cover

1. **What and why, in two or three sentences.** The problem, what changed,
   and what behaves differently now. A new teammate should get it.
2. **The path through it.** A short list or small diagram of how data or
   control flows through the change, with `file:line` for each stop.
3. **Key decisions.** What was done, what else was possible, and why this
   one. Say where the reason came from: the human or the plan, a constraint
   in the existing code, or your own call (which they should confirm or
   reverse). If you don't know why, say so. Don't invent one.
4. **The parts worth slowing down for.** Where the real logic lives: edge
   cases, error handling, state, concurrency, security, performance,
   anything surprising.
5. **Evidence and risks.** What you ran and what it showed, what isn't
   tested, what else calls this, and where it would break first.
6. **Changes from the plan**, and why.

## Get them thinking

In a walkthrough, for two or three key points (not every line):

- **Predict first.** Before explaining a tricky path or decision, ask what
  they'd expect it to do, or how they'd have done it. Then explain, and
  point out where their guess differed.
- **Questions at the end.** Two or three about behaviour, like "what
  happens if the upload is empty?" or "where would you add rate limiting?".
  Let them answer before you do. If an answer is off, explain that part
  again a different way. Don't just repeat yourself.
- **Explain it back.** Offer to let them explain a part in their own words,
  and fill in the gaps.

Keep it light. It's a check, not an exam. If they want to skip, skip.

If they want to keep their skills sharp, offer to leave a small piece for
them to write (an edge case, a test), and give hints before answers when
they're debugging.

## Leave the why behind

The chat disappears. The understanding that matters has to live with the
code:

- Significant decisions go in a decision record in `docs/decisions/` (see
  the plan skill).
- A non-obvious "why" at a specific line gets a short comment, following
  the comments-docs skill.
- What changed and why goes in the PR description. Offer the key points for
  the human to write up in their own voice.
- Tests named after behaviour show what the code is meant to do.

Only write down reasons the human gave or that the code forces. If
explaining turns up a bug, or something you'd now do differently, say so
plainly. Don't explain it away.
