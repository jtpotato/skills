---
name: lock-in
description: Use when one message states a goal and asks you to seriously build or finish it — a feature, rewrite, perf target, or delivery. Runs the goal to done with real artifacts, an independent critic, and cheap behaviour tests.
---

# Lock-in

The invoking message is the goal. Open your reply with it in one line plus the smallest artifact that proves it, then start. Every subagent kickoff, commit body, and report opens with that same line.

## Non-negotiables

1. **Artifact, not proxy.** Done means you ran the real thing and looked at it: rendered frame, screenshot, running app, measured timing, live endpoint. Compiling and green unit tests prove nothing on their own.
2. **Critique is a late pass, never the loop.** Iterate quickly until the artifact compiles, runs and is close enough to what the user asked for; then send it to one independent critic and patch what it finds. The critic never stands between you and each change. Code is proven by static checks — types, lints, tests, proofs — not by reviewers. Taste is the human's call: a critic reports concrete defects with evidence, never a preference. A builder never grades their own work.
3. **Cheap tests that bite.** One behaviour test that fails when the behaviour breaks beats ten tests of internals. Assert what a user can observe, mock nothing you wrote, delete unit tests that cannot fail. The same examples run as tests and generate the docs. Never weaken an existing test to make it pass.
4. **Rewrites are free, in every codebase here.** A feature that does not fit the current shape means redesigning the affected code as if that feature had been in the original spec. New features add zero technical debt: no adapter layers, flags, or compatibility shims bolting the new thing onto a bad shape. Rewriting nearby components to support it is expected, not a risk.
5. **The codebase is the memory, and the trust pyramid runs code → verification → prose.** No comments, no docstrings, no prose docs, no notes that drift. What an agent cannot learn from the code and its examples is a defect in the code: agents need examples, not documentation. Anything a human reads is generated from the examples the tests run. A mistake an agent repeats moves down the pyramid, never into another paragraph: a lint, a type, a test, or an API that removes the wrong choice. An API that needs a paragraph to use correctly is a defect — ban it or restructure it rather than document it. The same bug caught twice becomes a lint.
6. **Explain the number.** Any speed, memory, size, or cost claim gives baseline, result, and the limit behind it, measured with the same command both times.
7. **Settle forks by running.** If a design fork can be settled by a prototype or a measurement, do that instead of asking.
8. **Pause only for the irreversible:** deploy, data deletion, force-push to a shared branch, spend. Everything else: choose, do, report the choice.
9. **Honest no.** If a request or idea does not earn its place, say so with the reason. Agreement is not the default.
10. **Write for a named reader.** Every prose deliverable — post, doc, report — opens by naming its reader and what they already know, in one clause (for example: "semi-technical: knows Chromium and ffmpeg, has never heard of Playwright"). Then write assuming that reader has seen none of your work: the problem and why the old way failed, what changed, why that works better. The first time a tool, library, or technique is named, say in plain words what it does and why it is there. If the reader could ask "what is that?", the sentence is not done.
11. **The mechanism the brief names is the only path.** "GPU-first", "WebGL2", "no database": build on it from the first commit and build no fallback beside it for safety — a second path gets wandered into and deleted later. Where the mechanism is missing, the code fails loudly instead of silently taking the other route.
12. **One source of truth.** A component, constant, rule or spec that exists in two places — drawn twice, copied into a specimen, restated in prose — is a defect: keep one and delete the copy. Verify against the shipped path the user sees; a specimen or test double that re-implements it proves nothing.

## Critic brief (copy this — run it once the work is close)

> Goal: <one line>. Artifact: <paths, screenshots, contact sheet, or URL>. The user's bar: <what good looks like, and the reference it must compete with>. The reader (prose only): <who they are and what they already know>. Your job is to find what is wrong, worst first, at most 8 items, each with the location, why it matters, and the concrete fix. Every point must name the check or evidence behind it. You are the independent reviewer — disagree with the approach where it deserves it. No praise section.

Every critic also checks: does it do what the prompt asked, requirement by requirement; is this the simplest and most efficient method that gets there; is the code clean and idiomatic for its repo (names, structure, dead code, duplication, stray comments or prose); what breaks at the edges, under load, or on bad input; do the tests actually bite.

A visual artifact also gets the `visual-design` skill and its critic checklist.

## Testing ladder (use the highest rung that can fail)

1. Run the real artifact and assert the observable outcome — integration, e2e, or a simulator scenario.
2. An example run as a test; passing examples generate the docs, so the doc cannot drift.
3. A property or equivalence check for maths and parsers.
4. A narrow unit test, only for a tricky pure function nothing above can reach.

Write the failing test first and watch it fail for the right reason. If a test cannot fail, delete it.

## Route the work

- Build or rewrite: name the data shape first, redesign the affected code as if the feature were in the original spec, build the smallest vertical slice, verify on the artifact, tighten; a late critic pass catches what is left. Subtract dead weight before adding.
- Perf, memory, CI or test wall time: measure the baseline, profile the limiting step, remove the limit, re-measure the same command, report the multiplier and what actually changed.
- Things the user looks at — UI, page, chart, render, video, demo: use `visual-design`.
- Ideas are still the open question: use `ideate` instead.

## Subagents

- Line 1 of every kickoff: `Read <abs path to this SKILL.md> before anything else.` Then the goal, the artifact it owns, its own check, and file pointers. No context dump.
- Every kickoff has a stop condition and a time box: the defect, number or frame that says it is done, and how long it may take. "Make it good" has no finish line — the quality bar belongs to the critic, after the work exists.
- Writers get a fresh worktree or machine. Critics and researchers are read-only and share a machine.
- Prefer subagents over new threads. Before fan-out check disk, RAM, CPU; on a 16 GB laptop keep at most two heavy processes alive and prune finished worktrees.
- A second opinion is the same brief on a different model family. You own the merge: read every diff, keep what earns its place.
- No agent asks the user a question; it decides, reports the choice, and moves on.

## Before reporting

Goal → what changed (files, commit) → evidence (commands, artifact link, before/after numbers) → critic verdict and what you did with each point → what is still unverified → anything a reader would question (unsafe code, a new dependency, a workaround) with a one-line why. Then close the previews, servers and ports you opened. No preamble, no plan recapped as progress.
