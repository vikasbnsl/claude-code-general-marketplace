---
name: think-critically
description: Stress-test a claim, plan, diagnosis, prompt, ticket, or linked artifact before acting. Checks the best available evidence source (local repo/data, ticket tracker, GitHub via gh, or docs/internet), separates evidence from assumptions, surfaces alternatives and failure modes, and recommends the next verification step. Use for "think critically", "poke holes in this", "challenge my assumption", or when you want a second-pass analysis before execution.
argument-hint: "<idea / claim / plan / diagnosis / prompt to pressure-test>"
---

# /think-critically — Pressure-test before execution

Invoke the `critical-thinking-dispatcher` skill with the user's input.

**User input:** $ARGUMENTS

Pass the full user input and any relevant context already present in the
session — code snippets, logs, ticket ids, PR/issue links, doc links,
and prior decisions — into the skill.

If `$ARGUMENTS` is empty, ask what the user wants to pressure-test — a claim,
diagnosis, plan, solution, or prompt — then enter the skill. If the reply is
still broad (for example, "my whole approach"), ask the user to pick one focus:
- a specific claim or hypothesis
- a diagnosis / root cause
- a decision with real tradeoffs
- a proposed solution / design
- a prompt / request

Then proceed with that focus.

Do not jump straight into execution after the analysis. The point of `/think-critically` is to critique first, then recommend whether to execute, research, experiment, narrow the request, or reject the premise.
