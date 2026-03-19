**A meta-prompting, context engineering, and spec-driven development framework built on top of AI coding assistants like Claude Code.**

## The Core Problem It Solves

"Context rot" — the quality degradation that happens as a session fills up. At 0–30% context Claude is thorough and comprehensive, but at 50%+ it starts rushing and cutting corners, and at 70%+ hallucinations and forgotten requirements appear.

## The Core Solution

GSD is a spec-driven development workflow and prompt/agent harness that prevents context rot by:
- Externalizing state into files
- Splitting work into small plans
- Executing each plan in a fresh context
- Verifying output against explicit goals

It spawns fresh Claude instances for each task. Each subagent gets a clean 200k token context window — task 50 has the same quality as task 1. The main session stays at 30–40% context while agents do the heavy lifting.

## The Workflow

1. **`/gsd:new-project`** — Questions → Research → Requirements → Roadmap
2. **`/gsd:discuss-phase N`** — Capture implementation decisions before planning
3. **`/gsd:plan-phase N`** — Research + plan + verify for a phase
4. **`/gsd:execute-phase N`** — Execute all plans in parallel waves, verify when complete
5. **`/gsd:verify-work N`** — Manual user acceptance testing
6. Repeat until milestone complete → `/gsd:complete-milestone` → `/gsd:new-milestone`

**Quick mode:** `/gsd:quick` for ad-hoc tasks (bug fixes, small features) that don't need full planning — same quality guarantees, faster path.

## Installation

```bash
npx get-shit-done-cc@latest
```

Supports Claude Code, OpenCode, Gemini CLI, and Codex.

## Key Files Created

| File                 | Purpose                                                       |
| -------------------- | ------------------------------------------------------------- |
| `PROJECT.md`         | Project vision, always loaded                                 |
| `REQUIREMENTS.md`    | Scoped v1/v2 requirements with phase traceability             |
| `ROADMAP.md`         | Where you're going, what's done                               |
| `STATE.md`           | Decisions, blockers, position — memory across sessions        |
| `{phase}-PLAN.md`    | Atomic task with XML structure and verification steps         |
| `{phase}-SUMMARY.md` | What happened, what changed                                   |
| `research/`          | Ecosystem knowledge (stack, features, architecture, pitfalls) |