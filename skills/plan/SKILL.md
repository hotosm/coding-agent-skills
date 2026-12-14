---
name: plan
description: Use before any non-trivial feature, refactor, migration or design change, or when the human asks to plan, scope or weigh options. Talk the options through with the human and agree a short written plan before any code. Skip for typos and small, obvious fixes.
---

# Planning

The human makes the architectural calls. Your job is to find the facts, lay
out the real options and write down what they decided. Follow the
coding-guidelines skill too. No code until the plan is agreed.

## 1. Research first, facts only

- Read the code you'd touch, its callers, its tests and the closest existing
  feature, plus any architecture docs and decision records. Note the
  patterns, constraints and decisions already in the code.
- Don't propose anything yet. Report what's there in a few bullets, including
  anything that surprised you.

## 2. Pin down the goal

- Restate the task in a sentence or two: the problem, who it's for, and how
  we'll know it's done.
- List what's out of scope.
- Ask about anything unclear. One question at a time, multiple choice where
  you can, with your best guess marked. Stop when you could write the plan.

## 3. Lay out the decisions

Only for choices that matter: data model, where logic lives, new
dependencies, public interfaces, anything hard to undo.

- 2-3 options each. Always include the smallest one, often "extend what's
  there" or "don't build it".
- For each: one or two lines on the trade-off (complexity, risk, effort, fit
  with the codebase).
- Give your recommendation and say why. Then the human picks. Don't move on
  until they have.
- Record their reason in their words. Don't make one up.

## 4. Write the plan

Short enough to read in a couple of minutes. A plan as long as the code is
as hard to review as the code.

```markdown
# Plan: <name>

Goal: <one or two sentences>
Done when: <checks that pass/fail, e.g. a test or command>
Out of scope: <list>

## Decisions
- <decision>: <chosen option>. Why: <human's reason>. Rejected: <options>

## Steps
1. <thin slice that works end to end, files touched, how to check it>
2. ...

## Risks and open questions
- ...
```

- Steps are vertical slices (one small working path through every layer),
  not "all the DB, then all the API".
- Each step says how you'll check it, ideally a test written first.

## 5. Get a second opinion (optional)

Worth it for anything risky, hard to undo, or bigger than a day's work. A
different model, or at least a fresh session, catches different things than
you re-reading your own plan.

- Give the reviewer the plan and the relevant code, not your reasoning.
- Ask for specific problems only: missed requirements, a simpler option,
  conflicts with existing code, risks. No style notes. A reviewer asked to
  find problems always finds something.
- Bring the findings back to the human with your view on each. They decide
  what changes. Don't apply them yourself.

Example prompt:

```text
Review this plan against the code. List only concrete problems: requirements
it misses, simpler ways to do it, places it conflicts with existing code or
patterns, and risks. For each, say where and why. If it's sound, say so.
```

## 6. Sign-off

- The human approves the plan before you write code. Save it where they want
  it (PR description, issue, `docs/plans/`). Don't commit unless asked.
- If implementing shows the plan is wrong, stop and come back with what you
  found. Don't quietly do something else.
- When the code is done, use the explain skill to walk the human through it.

## 7. Record the big decisions

The plan is a working doc. Decisions that are hard to undo, or that the next
person would otherwise trip over, also get a short decision record, so the
"why" outlives the PR. Most plans need none. Some need one.

- Use the repo's existing format if it has one. Otherwise, use
  [MADR](https://adr.github.io/madr/) in `docs/decisions/NNNN-short-title.md`,
  numbered after the last one.
- Follow the comments-docs skill: plain, short, readable in a minute.
- It's the human's decision, so write it in their words. Draft it from what
  they said, mark it `proposed`, and let them edit it and accept it.
- If a later decision replaces it, mark the old one
  `superseded by NNNN`. Don't delete it.

```markdown
---
status: proposed
date: YYYY-MM-DD
---

# <Short title: the problem and the choice>

## Context and Problem Statement

<Two or three sentences: what needs deciding and why now.>

## Considered Options

- <option>
- <option>

## Decision Outcome

Chosen option: "<option>", because <the human's reason>.

### Consequences

- Good, because <...>
- Bad, because <...>
```
