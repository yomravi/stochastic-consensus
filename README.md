# stochastic-consensus

A [Claude Code](https://claude.com/claude-code) skill for high-confidence answers and richer ideation: run the same question through multiple independent agents with varied framings, then find consensus and outliers instead of trusting a single pass.

## Why

A single agent's answer is one sample from a distribution. For decisions with multiple valid approaches, or ideation where you want breadth, one pass tends to converge on the most obvious answer and misses the tail. Polling several independently-framed agents and counting agreement surfaces both the safe consensus picks and the outliers worth a second look.

## Pattern

```
Question → N agents (same/varied prompt, different framings) → count frequency → consensus + outliers
```

- Minimum 5 agents, recommend 8-10 for real decisions
- Vary framing: neutral, persona-based (contrarian, conservative expert, first-principles), constraint-based (speed-first, budget-first, quality-first)
- Answers appearing in 3+ agents = consensus; answers appearing once = outliers worth human review

## Install

Drop `SKILL.md` into your Claude Code skills directory (`~/.claude/skills/stochastic-consensus/SKILL.md` for a global skill, or `.claude/skills/stochastic-consensus/SKILL.md` for a project-scoped one).

## Usage

Describe the question and ask for stochastic consensus, e.g.:

> "Use stochastic consensus with 8 agents to generate hook ideas for a LinkedIn post about AI automation replacing sales teams. Each agent: different target emotion."

See [SKILL.md](./SKILL.md) for the full pattern, execution steps, and output format.

## License

MIT
