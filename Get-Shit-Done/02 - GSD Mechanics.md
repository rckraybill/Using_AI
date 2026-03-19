# GSD — How It Actually Works (First Principles)

GSD is a collection of **slash commands and agent prompt files** that install into Claude Code's config directory (`~/.claude/`). When you run `/gsd:plan-phase 1`, you're triggering a markdown file that contains a structured prompt. That's the whole mechanism — prompt engineering with a filesystem-backed state machine on top.

---

## The Four Real Ideas

### 1. Context Window Degrades Performance

LLMs don't have perfect recall across a long context. As a session fills, the model attends across a huge input and outputs get sloppier. GSD's response: **never let a single task own a large fraction of the context window**. Spawn fresh subagent sessions for each task with only what they need. The orchestrator stays lean.

This is a real phenomenon. The exact percentages GSD claims are their framing, but the degradation is well-documented.

### 2. State Lives in Files, Not the Conversation

Because context degrades and sessions end, you can't rely on conversational memory. GSD externalizes all state into files: `PROJECT.md`, `ROADMAP.md`, `STATE.md`, `PLAN.md`, etc. Any new session can be fully reconstructed just by reading `.planning/`.

This applies a software engineering principle (persistent state vs in-memory state) to LLM sessions.

### 3. Tasks Should Be Atomic and Verifiable

Each plan is structured XML:

```xml
<task type="auto">
  <n>Create login endpoint</n>
  <files>src/app/api/auth/login/route.ts</files>
  <action>Use jose for JWT. Validate credentials. Return httpOnly cookie.</action>
  <verify>curl -X POST localhost:3000/api/auth/login returns 200 + Set-Cookie</verify>
  <done>Valid credentials return cookie, invalid return 401</done>
</task>
```

The `<verify>` and `<done>` fields force every task to have an explicit acceptance criterion baked into the prompt. The executor knows it's not done until the verify condition is met. This combats LLMs "completing" tasks by producing code that looks right but doesn't work.

### 4. Orchestration Over Monolithic Instruction

Rather than one giant system prompt, GSD uses a thin orchestrator that spawns specialized subagents with narrow, well-defined jobs: one researcher, one planner, one executor per task, one verifier. Each subagent gets a small focused context.

The orchestrator never does heavy lifting. It coordinates, then hands off.

---

## What It Actually Installs

When you run `npx get-shit-done-cc`, it copies:

- **`~/.claude/commands/gsd/`** — Slash command files (markdown prompts, one per command)
- **`~/.claude/agents/`** — Specialized agent definitions (planner, researcher, executor, verifier, debugger, etc.)
- **`~/.claude/hooks/`** — A compiled JS hook that monitors context usage and injects warnings

The "agents" are markdown files with system prompts. The "commands" are markdown files that tell the orchestrator what to do when invoked.

---

## Parallel Execution (Waves)

Independent tasks run in parallel, dependent tasks wait. Wave 1 might run three plans simultaneously; Wave 2 waits for Wave 1, then runs. Each task gets its own atomic git commit:

```
abc123f feat(08-02): add email confirmation flow
def456g feat(08-02): implement password hashing
hij789k feat(08-02): create registration endpoint
```

Every commit is surgical, traceable, and individually revertable.

---

## What GSD Doesn't Do

- It doesn't actually measure context degradation — it uses heuristics and a token-count hook
- "Parallel execution" depends on Claude Code's subagent support, which has its own limits
- Quality claims are marketing — it reduces certain failure modes, it doesn't eliminate them
- It won't save you if your task decomposition is wrong or your PLAN.md is vague

---

## The Mental Model in One Sentence

GSD is a **filesystem-backed state machine** that routes work to **fresh-context subagents** through **structured XML prompts** with **built-in acceptance criteria**, so no single LLM session carries too much state and every task has an explicit definition of done.