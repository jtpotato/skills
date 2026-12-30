# jtpotato/skills

Agent working modes for Capy (but probably compatible for other harnesses too)

| Skill | When it fires |
| - | - |
| [`lock-in`](skills/lock-in/SKILL.md) | A message states a goal and asks to seriously build or finish it. Runs it to done with real artifacts, an independent critic, and cheap behaviour tests. |
| [`ideate`](skills/ideate/SKILL.md) | Ideas, hypotheses, or "what next". Swarms the local codebase and model knowledge, bans the web, and buys decisions with cheap first-hand experiments. |
| [`visual-design`](skills/visual-design/SKILL.md) | Anything the user looks at — UI, page, chart, render, video, demo. Sets the taste bar, the reference, and the visual critic checklist. |

## Install

In Capy: Settings → MCP & plugins → Add your own → GitHub repository, and paste `https://github.com/jtpotato/skills` (or open `https://capy.ai/settings/mcp?github=https://github.com/jtpotato/skills`).

Then invoke with `$lock-in`, `$ideate`, or `$visual-design`, or just describe the work — each skill's description says when it applies.

## Inspiration

- [pstack](https://github.com/backnotprop/pstack) — poteto's skills and principles for rigorous engineering: the trust pyramid, code as memory, and the critic loop.
- [Paradigm: how we use swarms](https://www.paradigm.xyz/writing/swarms) — fan-out, fewer unit tests, and integration-first testing.
- [Anthropic's frontend-design skill](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) and [Impeccable](https://github.com/pbakaus/impeccable) — the default tells, the design plan and the look-at-it loop behind `visual-design`.

---

# author's note

i've really never understood having many skills. most work you want agents to complete is pretty bespoke, so skills can only provide guiding principles.

[poteto](https://x.com/poteto/status/2137630422595231887) seems to be on this track as well. i wanted to give skill dev a go myself, based on (according to the capy thread i asked) what i demand most of my agents.

i believe everyone should have their own set of skills - after all, the projects everyone works on are slightly different, with different requirements. imo it's this personal judgement that separates an engineer from a regular person.

that said, i based my skills off a few people's examples, and i hope that other people might choose to write their own skills with inspiration from these.
