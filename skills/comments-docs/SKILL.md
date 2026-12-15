---
name: comments-docs
description: Use when writing or reviewing code comments, docstrings, READMEs or other docs. Keeps comments few, short and human, and leaves the "why" to the person who made the decision.
---

# Comments and docs

## Comments

- Keep them minimal. Default to none.
- Add one when the code isn't obvious to a future developer, or to someone
  coming back in a few months: why a decision was taken, a gotcha, a
  constraint, a trade-off.
- Don't explain what the code already says.
- One line is usually enough, two at most. But don't cut it down so far it
  stops making sense.
- Plain, simple English. Short words, short sentences. A reviewer should get
  it at a glance.
- Slightly messy and human beats polished and AI-sounding. No filler, no
  "This function...", no em dashes.
- No changelog comments ("added X", "fixed Y"). That's what git is for.

## The "why" belongs to the human

You can explain *what* code does. *Why* it was built that way is the
engineer's call, and it's what stops the next change trampling over the
design. Don't make up a rationale. If a why-comment would help, say where and
let them write it. Putting the reason into words is how they check it holds up.

## Docstrings

- Can be a bit longer than comments if it helps.
- Cover the contract: inputs, outputs, errors, side effects.
- Follow the repo's existing docstring style.
- Skip them on small, obvious private helpers.

## Other docs

- Technical docs explaining how things work: fine to draft. Keep them plain
  and skimmable, bullets over paragraphs.
- Decision records, PR descriptions, review comments and replies should be in
  the human's voice. Act as an editor (typos, gaps, inconsistencies) rather than
  the author, unless asked.

## Before you finish

Re-read every comment you added. Delete the ones the code already shows.
Shorten the rest.

Bad:

```python
# Loop through each user in the list of users and check if they are active
for user in users:
```

Good:

```python
# Upstream API returns soft-deleted users too, filter them here
for user in users:
```
