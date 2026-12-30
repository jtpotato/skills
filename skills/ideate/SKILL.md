---
name: ideate
description: Use when the user wants ideas, hypotheses, directions, or "what should we do next" — not when they have already picked a goal. Swarms the local codebase and model knowledge, bans web search, and buys decisions with cheap first-hand experiments.
---

# Ideate

**The web is banned.** No web_search, no web_fetch, no external pages while ideating: it converges everyone on the same median ideas and stale priors. State in your final reply that ideate ran without web search. A missing fact comes from the repo, from model knowledge (label it), or from an experiment you run.

## Steps

1. **Read local truth first**, in parallel and cheaply: tree, README and AGENTS.md, recent git log, TODOs, tests, benchmarks, measured numbers. Good ideas sit next to real constraints — collect them.
2. **Fan out on lenses, not copies.** One read-only subagent per charge:
   - performance and cost
   - simplification and deletion
   - user-visible experience and taste
   - wildcard: rewrite the premise, different stack or approach
   - risk: which assumption are we wrong about
   Each returns 3–5 ideas, each as: mechanism (one line) · why nobody tried it · cheapest probe · what would kill it.
   Kickoff line 1: `Read <abs path to this SKILL.md> before anything else.`
3. **Dedupe by mechanism**, not wording. Kill anything unfalsifiable, or that is just "more of what we already do".
4. **Buy the contested ones with data.** For each top idea that could be wrong, run the cheapest probe — a script, a benchmark, a throwaway prototype, one test — and report the first-hand number. Prototype beats debate.
5. **Rank** by payoff ÷ cost. Each idea carries evidence labelled measured, inferred, or guess, and the next concrete move.

## Hard rules

- Ideators edit no product code. Probes go in scratch or an experiment folder.
- No memory files and no prose essays. The idea list is the deliverable.
- Three probes run beats thirty paragraphs written.
- When the user picks a direction, switch to `lock-in`.
