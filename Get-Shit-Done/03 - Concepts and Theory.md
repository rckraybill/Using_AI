# GSD — Deeper Concepts and Theoretical Foundations

---

## 1. The Nyquist Layer

The **[[Nyquist Sampling Theorem]]** (signal processing): to accurately reconstruct a signal, you must sample it at least twice the frequency of the highest-frequency component. Sample too slowly and you alias — you think you captured something but missed key detail and the reconstruction is wrong.

GSD borrows this as a metaphor for **test coverage**. The Nyquist Rule: every `<verify>` block in a plan must include an `<automated>` command — a runnable test, not a human check.

```xml
<verify>
  <automated>npm test -- auth.test.ts</automated>
  <manual>Login with valid credentials returns cookie</manual>
</verify>
```

If no test exists yet, the planner sets:
```
<automated>MISSING — Wave 0 must create {test_file} first</automated>
```
...and creates a Wave 0 task to generate the test scaffold before any feature code runs.

The `gsd-nyquist-auditor` agent enforces this: it scans the implementation, maps requirements to tests, finds gaps, generates tests for those gaps, and runs them (max 3 retries). Output: `{phase}-VALIDATION.md` — the "feedback contract for the phase." It never touches implementation code; it only writes tests.

**The analogy:** an LLM writing code without a test harness is undersampling. The Nyquist layer creates the signal-sampling infrastructure before execution happens, so you have enough samples to know whether the system actually works.

---

## 2. Wave 0 — Bootstrapping the Test Infrastructure

Execution happens in waves: Wave 1 runs independent tasks in parallel, Wave 2 waits for Wave 1, etc. **Wave 0** is special — its only job is to create the test infrastructure that subsequent waves will use to verify their own work.

This solves a classic failure mode: the AI writes the feature, then writes a test for it, and the test is shaped by the implementation rather than the requirement. Wave 0 forces test infrastructure to exist before the feature — **TDD by construction**.

---

## 3. Goal-Backward Planning

The planner uses "goal-backward verification" — the opposite of forward decomposition. Instead of starting from task 1 and sequencing forward, you start from the desired end state ("what does phase complete look like?") and work backward to derive necessary tasks.

Each PLAN.md is anchored to a measurable phase goal. The `<done>` criterion in every task must contribute provably to that goal.

The **plan-checker agent** then reads the plans and asks: given these tasks, does the end state actually get reached? It loops with the planner until the plans pass this check. That's the plan verification loop.

---

## 4. Warm-State vs Cold-Start Blind Spots

When the AI has been running in an active session, certain things are already initialized: server running, database seeded, environment variables loaded. The AI verifies its work — everything passes. But a fresh deployment fails because those warm conditions don't exist in production.

GSD's verifier detects when a phase touched infrastructure files (server, database, seed, startup) and automatically injects a **cold-start smoke test** — it kills the warm state and re-runs verification from scratch. This is catching the class of bugs that only show up in CI or production.

---

## 5. "Plans Are Prompts" Principle

Traditional project management produces a document that gets translated into instructions. Translation is where information is lost and intent degrades.

GSD's position: a PLAN.md is not a document that *becomes* a prompt — it *is* the prompt. The executor subagent reads it directly. The XML structure (`<task>`, `<action>`, `<verify>`, `<done>`) is the instruction format optimized for Claude's XML attention patterns. This collapses the specification-to-execution gap to zero.

---

## 6. Automation-First Rule

> "If Claude CAN do it via CLI/API, Claude MUST do it. Checkpoints verify AFTER automation, not replace it."

This prevents the failure mode where the AI does something manual (edits a config, runs a one-off command) that isn't captured or repeatable. Every action that can be automated must be automated — meaning it's repeatable, reversible, and observable. Human checkpoints exist only for things that genuinely can't be automated.

---

## 7. The Full Agent Roster

GSD has more agents than the README implies:

| Agent | Role |
|-------|------|
| `gsd-planner` | Creates plans |
| `gsd-plan-checker` | Validates plans against phase goals (loop partner with planner) |
| `gsd-phase-researcher` | Domain research per phase |
| `gsd-project-researcher` | Broader project-level domain research |
| `gsd-research-synthesizer` | Merges parallel research outputs |
| `gsd-roadmapper` | Constructs roadmap from requirements |
| `gsd-verifier` | Post-execution codebase verification |
| `gsd-nyquist-auditor` | Test coverage enforcement |
| `gsd-ui-researcher` | UI-specific research |
| `gsd-ui-checker` | UI-specific plan checking |
| `gsd-ui-auditor` | UI-specific verification |
| `gsd-orchestrator` | Thin coordinator across all above |
| `gsd-debugger` | Diagnoses failures found in verify-work |

The UI sub-pipeline (researcher/checker/auditor) is a distinct triad, acknowledging that visual/interactive verification has different requirements than backend logic verification.

---

## The Underlying Theory, Synthesized

Strip away the branding and the framework applies ideas from several domains to LLM behavior:

**From control theory:** Feedback loops at every level — plan-checker loops with planner, verifier loops back to executor, Nyquist auditor loops on tests. The system doesn't trust any single-pass output.

**From signal processing:** Adequate sampling rate for verification (Nyquist), cold-start testing to catch initialization-dependent failures.

**From TDD:** Test infrastructure precedes implementation (Wave 0), acceptance criteria are measurable not subjective.

**From systems design:** Thin orchestrators, fat workers, no shared state between workers — the same pattern as MapReduce or any worker queue.

**From information theory:** Externalize state to survive context window resets; the filesystem is the channel, not the session.

---

## Important Caveat

The "Nyquist layer" borrows the metaphor, not the math. There's no actual frequency analysis happening. But the metaphor is coherent: just as undersampling aliases a signal, undersampling your verification misses regressions and corrupts your reconstruction of "does this work." The naming is evocative, not rigorous.