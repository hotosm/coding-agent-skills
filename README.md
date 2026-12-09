# Agent Skills

A few small skills to help AI coding agents write code we'd actually want to
merge: smaller diffs, less over-engineering, and comments that are readable.

They use the [Agent Skills](https://agentskills.io) format, so work in
OpenCode, Pi, Codex, Gemini CLI, Goose, Claude Code and others.

- `coding-guidelines`: the main rules, the others build on it
- `comments-docs`: comments, docstrings and docs
- `feature`: building something new
- `bugfix`: fixing bugs and failing tests
- `refactor`: cleanups and migrations that shouldn't change behaviour
- `review-diff`: checking a diff for the usual LLM habits

The agent helps, the developer decides. A project's own AGENTS.md or
contributing guide wins where they disagree. See the
[Responsible AI Guide](https://responsibleai.guide) for how we use AI tools.

## Install

Symlink the skills into your tool's skills folder:

```bash
git clone https://github.com/hotosm/agent-skills

# OpenCode, Pi, Codex
mkdir -p ~/.agents/skills
ln -s "$PWD"/agent-skills/skills/* ~/.agents/skills/

# Claude Code
mkdir -p ~/.claude/skills
ln -s "$PWD"/agent-skills/skills/* ~/.claude/skills/
```

Goose uses `~/.config/goose/skills`. For a single project, link into
`.agents/skills/` or `.claude/skills/` in that repo instead.

## Reading

- [LLMs write too much code](https://blog.stackademic.com/llms-write-too-much-code-and-its-becoming-a-problem-97c6ec674fc4)
- [Complexity-aware feedback for code generation](https://www.alphaxiv.org/abs/2505.23953)
- [Good code was already optimized for LLMs](https://felixdiez.com/blog/good-code-was-already-optimized-for-llms/)
- [Clean code is good for AIs too](https://articles.pragdave.me/p/clean-code-is-good-for-ais-too)
- [Clean code for humans and LLMs](https://dev.to/crazy_kimura/clean-code-for-humans-and-llms-without-killing-the-joy-of-coding-33h4)
- [BTTF readability model](https://arxiv.org/html/2610.04641v1)
- [FPEval (EMNLP 2026)](https://aclanthology.org/2026.findings-emnlp.710.pdf)
- [Karpathy-inspired guidelines](https://github.com/forrestchang/andrej-karpathy-skills)
- [Superpowers](https://github.com/obra/superpowers)
- [Matt Pocock's skills](https://github.com/mattpocock/skills)
