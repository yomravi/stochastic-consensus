---
name: stochastic-consensus
description: Get high-confidence answers or creative ideation by running the same question through multiple independent agents and finding consensus + outliers. Use for content ideation, business decisions with multiple valid approaches, or any problem where a single agent might miss something important.
---

# Stochastic Consensus Skill

## When to Use

When you need high-confidence answers or creative ideation by running the same question through multiple independent agents and finding consensus + outliers.

Best for:
- Content ideas (headlines, hooks, subject lines, titles)
- Business decisions with multiple valid approaches
- Strategies where you want to cover the full solution space
- Any problem where one agent might miss something important

**Trigger keywords**: "consensus", "best option from multiple", "brainstorm with agents", "poll agents", "stochastic"

## Pattern

```
Question → N agents (same/varied prompt) → Count frequency → Consensus list + outliers
```

## How to Execute

1. Formulate the core question
2. Spawn N agents (minimum 5, recommended 8-10) with slightly different framings:
   - Some: neutral framing
   - Some: specific personas (conservative expert, contrarian, first-principles thinker)
   - Some: constrained (budget-first, speed-first, quality-first)
3. Each agent generates minimum 5-10 independent answers
4. Aggregation step: count which answers appear in 3+ agents (consensus), flag unique ones (outliers)
5. Final scoring: consensus items get higher weight, outliers flagged for human review

## Output Format

Save to: `outputs/YYYY-MM-DD_consensus_[topic].md`

```
## Consensus (3+ agents agreed)
1. [item] — appeared in X/N agents
2. ...

## Strong candidates (2 agents)
- ...

## Outliers (1 agent, worth reviewing)
- ...

## Eliminated (appeared but weak reasoning)
- ...
```

## Example Use Cases

**Content ideation:**
"Use stochastic consensus with 8 agents to generate hook ideas for a post about AI automation replacing sales teams. Each agent: different target emotion (curiosity, fear, excitement, skepticism)."

**Cold email subjects:**
"Stochastic consensus: 10 agents, generate 5 cold email subject lines each targeting CFOs. Find consensus on which approaches work across all agents."

**Business strategy:**
"Stochastic consensus: 6 agents analyze whether we should raise our monthly retainer price. Each agent uses a different framework (market positioning, competitor analysis, client value, risk, etc.)"
