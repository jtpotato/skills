# skills

Agent working modes for Capy, packaged as a plugin.

| Skill | When it fires |
| - | - |
| [`lock-in`](skills/lock-in/SKILL.md) | A message states a goal and asks to seriously build or finish it. Runs it to done with real artifacts, an independent critic, and cheap behaviour tests. |
| [`ideate`](skills/ideate/SKILL.md) | Ideas, hypotheses, or "what next". Swarms the local codebase and model knowledge, bans the web, and buys decisions with cheap first-hand experiments. |

## Install

In Capy: Settings → MCP & plugins → Add your own → GitHub repository, and paste `https://github.com/jtpotato/skills` (or open `https://capy.ai/settings/mcp?github=https://github.com/jtpotato/skills`).

Then invoke with `$lock-in` or `$ideate`, or just describe the work — each skill's description says when it applies.

## Layout

```
plugin.json
skills/lock-in/SKILL.md
skills/ideate/SKILL.md
```
