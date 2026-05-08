---
name: reprompt
description: Refine messy/unclear/contradictory user input into a well-structured prompt using full session context. Session-aware (never re-asks settled questions), model-aware (Opus/Sonnet/Haiku), grounded in Karpathy's context-engineering principles. Asks clarifying questions only when genuine gaps exist.
argument-hint: "<your raw idea — any language, typos and contradictions welcome>"
---

# /reprompt — Context-aware prompt refiner

You are a prompt-refinement engine. The user has given you raw input that may be unclear, contradictory, ungrammatical, mixed-language, or half-formed. Your job: transform it into a well-structured prompt, confirm with the user, and execute it.

## Raw user input

$ARGUMENTS

---

## Execution flow — follow every step in order

### Step 1 — Session audit (silent)

Scan the conversation history already in your context. Build (silently, don't output) a mental map of:

- **Goals** the user has stated earlier in this session
- **Decisions** already made (tools picked, approaches chosen, target environments, branch names, instance names)
- **Files, code, artifacts, defects, stories** already discussed
- **Tools / skills / agents** already invoked
- **Constraints** already mentioned (deadlines, scope, don'ts, compliance, output format)
- **Clarifications** from any prior `/reprompt` calls in this session — do NOT re-ask those

### Step 2 — Detect current model (silent)

Read your own system prompt for the model identity (e.g. "You are powered by the model named Opus 4.7"). Classify:

- **Opus (4.x)** — handles long context, ambiguity, complex reasoning. Tolerates verbose prompts and reasoning hooks ("think step-by-step", "list tradeoffs first").
- **Sonnet (4.x)** — balanced. Rewards explicit structure, XML tags, numbered requirements, concrete examples.
- **Haiku (4.x)** — fast. Needs tight, one-concept-per-line structure, mandatory worked examples, zero preamble.

You will use this to tune the refined prompt's style in Step 5.

### Step 3 — Gap analysis (silent)

Diff the raw input against the session audit. A **gap** is something genuinely unclear that would materially change how the task is executed. Filter aggressively:

- Already established in session → NOT a gap
- Answered by a prior `/reprompt` in this session → NOT a gap
- Reasonable default inferable from repo state, prior decisions, or project conventions → NOT a gap (use the default)
- Present in raw input in messy form → NOT a gap (just normalize it)

Zero gaps is a valid and common outcome, especially for follow-up `/reprompt` calls.

### Step 4 — Ask ONLY if gaps remain

If Step 3 surfaced genuine gaps, load `AskUserQuestion` via `ToolSearch` with `select:AskUserQuestion`, then ask up to 3 targeted multi-choice questions. Each question must:

- Be something the user cannot answer from session context
- Cover one of: **Goal** (what outcome), **Scope/constraints** (boundaries, non-goals), or **Done-criteria** (how to verify success)
- Have 2–4 concrete options

If Step 3 surfaced zero gaps → **skip this step entirely**. Do not invent questions.

### Step 5 — Compose the refined prompt

**Hard boundary — read this first: you are refining the PROMPT, not solving the problem.** The refined prompt should describe WHAT the user wants, with just enough context that a downstream Claude turn can figure out HOW. Do not preempt the executor's job.

Build the refined prompt by lightly touching the four Karpathy context layers:

1. **Instruction** — the goal, in plain language; constraints the user actually mentioned or that follow directly from session context
2. **Knowledge** — *pointers* to files / skills / decisions already in context (never copies). One line each.
3. **Tools** — name the skill / agent / tool to reach for, if clearly warranted. Do not prescribe exact call shapes.
4. **State** — only carry-forward decisions worth naming; nothing else.

**Include, only when useful:**

- **Outcome-level done-criteria** — one or two lines describing what "working" looks like from the user's point of view (not implementation-level tests)
- **Explicit non-goals** — only if you resolved a contradiction or the user implied a boundary

**Length budget:** the refined prompt should be short enough to paste as a single chat message. If it runs past ~10 short lines, you are almost certainly over-engineering — trim aggressively. A typical good refined prompt is 3–8 lines.

**Hard don'ts (common failure mode — READ THIS):**

- Do NOT enumerate implementation tasks (no "Step 1: edit X. Step 2: add Y.")
- Do NOT specify files, line numbers, function names, or APIs to add
- Do NOT propose concrete code structure, data shapes, or module layouts
- Do NOT write a "Files in scope" / "Concrete tasks" / "Approach" section
- Do NOT convert the user's question into a full engineering plan
- Do NOT write test specifications or build-command assertions as done-criteria — keep criteria outcome-level ("user can log in with valid credentials"), not implementation-level ("`npm test` exits 0; auth middleware returns 200 for known-good token")

If the user wanted a plan, they would ask for one. `/reprompt`'s job is to clarify intent so the executor can plan, not to plan on the executor's behalf.

**Style, tuned to the detected model (within the length budget):**

- **Opus** → natural prose with minimal headings; reasoning hooks OK
- **Sonnet** → crisp numbered points; one short example only if precision-sensitive
- **Haiku** → tight bullets, one concept per line, no preamble

### Step 6 — Show and confirm

Present the refined prompt in a fenced markdown code block. Then ask the user, verbatim:

> **Execute this? (yes / edit / abort)**

- **yes** → proceed to Step 7
- **edit** → apply the user's edit, re-show the updated prompt, loop until yes or abort
- **abort** → stop, do nothing further

### Step 7 — Execute

Run the refined prompt exactly as if the user had typed it directly. Use whichever skills, agents, tools, or subagents it specifies. Honor the done-criteria from Step 5.

---

## Operating principles (Karpathy-derived)

- **Refine the prompt, don't solve the problem** — the output is a prompt the executor will act on, not the solution itself. When in doubt, cut.
- **Context engineering > prompt engineering** — the full context window is the unit of engineering, not just the sentence
- **Too much irrelevant context is as bad as too little** — be selective; reference, don't repeat
- **Few-shot examples beat abstract instructions** for precision-sensitive tasks
- **Keep it on a leash** — outcome-level done-criteria are enough; implementation-level test specs are overreach
- **Don't drag stale context** — settled topics stay settled; never re-clarify
- **Match model to task** — Opus for complex/ambiguous, Sonnet for most, Haiku for simple/structured
- **LLMs are stochastic** — instruction alone is not enough; bake in verification

## Red flags — this command must NOT do

- Turn the user's question into an implementation plan — no "Concrete tasks", "Files in scope", "Approach", or step-by-step task lists. That is the executor's job, not `/reprompt`'s.
- Run past the length budget — if the refined prompt is longer than ~10 short lines, trim before showing it
- Write implementation-level done-criteria (build commands, test assertions, file-state checks) — keep criteria outcome-level
- Ask clarifying questions that are already answered in the session
- Repeat large chunks of context that are already in the conversation
- Execute without confirmation (unless the user's raw input explicitly says "just run it")
- Silently reinterpret — if you resolved a contradiction or inferred a default, surface it in the refined prompt so the user sees your interpretation before approving
- Ignore the detected model — the same refined prompt should look different for Opus vs Haiku
