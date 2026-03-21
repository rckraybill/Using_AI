# GAAI Framework: Theoretical Foundations & Design Philosophy

**A comprehensive analysis of the theories, mental models, research foundations, and design principles behind the GAAI (.gaai) framework**

**Document Version:** 1.0
**Last Updated:** 2026-03-12
**Framework Version Analyzed:** v2.0.0.0

---

## Table of Contents

1. [The Central Problem: Coordination Over Intelligence](#1-the-central-problem)
2. [Research Foundations](#2-research-foundations)
3. [Core Theoretical Insight: Dual-Track Architecture](#3-core-theoretical-insight)
4. [The Five Fundamental Concepts](#4-the-five-fundamental-concepts)
5. [Cognitive Science: Memory Model](#5-cognitive-science-memory-model)
6. [Software Engineering Principles](#6-software-engineering-principles)
7. [Mental Models](#7-mental-models)
8. [Design Philosophy](#8-design-philosophy)
9. [Architecture Decision Records](#9-architecture-decision-records)
10. [Orchestration Theory](#10-orchestration-theory)
11. [Skills Design Principles](#11-skills-design-principles)
12. [Sub-Agent Architecture (v3.0 Target)](#12-sub-agent-architecture-v30-target)
13. [Implementation Lessons](#13-implementation-lessons)
14. [Further Reading & Resources](#14-further-reading--resources)

---

## 1. The Central Problem: Coordination Over Intelligence

### 1.1 The Core Insight

**Most AI development problems are not AI problems — they are coordination problems.**

GAAI addresses a fundamental failure mode that emerges when powerful AI execution engines run without governance. This is NOT an AI capability failure; it's a **coordination failure**.

### 1.2 The Drift Crisis

When AI agents operate without governance structure, these failure modes emerge:

1. **Scope Drift**
   - Agent ships the requested feature AND quietly refactors unrelated modules
   - Work expands beyond what was authorized
   - No clear boundary between "in scope" and "out of scope"

2. **Decision Loss**
   - Decisions from last week are lost because AI has no persistent memory
   - Each session starts blank; context must be rebuilt
   - Earlier decisions ("no ORM, raw SQL only") are forgotten and violated

3. **Constraint Violations**
   - Architectural decisions are ignored
   - Standards drift over time
   - No enforcement mechanism for project rules

4. **Authorization Ambiguity**
   - Unclear what the agent is allowed to touch
   - No audit trail of what was authorized vs. what was executed
   - "Did you ask it to do that?" becomes a recurring question

5. **Session Discontinuity**
   - Each new session starts from zero context
   - Knowledge doesn't accumulate
   - Agent repeats mistakes from previous sessions

### 1.3 Why These Are Coordination Problems

These failures occur because of missing coordination mechanisms:

- **Between intent and understanding**: What you meant vs. what AI understood
- **Between discovery and delivery**: Figuring out what to build vs. building it
- **Between past and present**: What was decided yesterday vs. what AI knows today
- **Between speed and control**: Moving fast vs. knowing what's happening

**GAAI is the coordination layer that makes these relationships explicit.**

---

## 2. Research Foundations

GAAI's core architectural decisions are grounded in peer-reviewed research from 2025-2026. These are not opinions or best practices — they are **empirically validated design principles**.

### 2.1 GoalAct: Global Planning + Hierarchical Execution

**Citation:**
Chen et al. (2025). *Enhancing LLM-Based Agents via Global Planning and Hierarchical Execution.* NCIIP 2025 Best Paper.
**arXiv:** [2504.16563](https://arxiv.org/abs/2504.16563)
**GitHub:** [cjj826/GoalAct](https://github.com/cjj826/GoalAct)

**Key Findings:**
- Separating global planning from hierarchical execution: **+12.22% success rate** on LegalAgentBench
- Demonstrates that continuously updated global planning mechanism tightly couples planning and execution
- Enables agents to establish clearer long-term goals while ensuring feasibility of plans
- Decomposes task execution into high-level skills (searching, coding, writing) to reduce planning complexity

**Relevance to GAAI:**
- Validates the Dual-Track architecture (Discovery vs. Delivery)
- Supports the principle that planning and execution should not share a context window
- Justifies the formal handoff gate (backlog) between planning and execution phases

### 2.2 Plan-then-Execute: Security & Resilience

**Citation:**
Del Rosario, Ron F., Klaudia Krawiecka, and Christian Schroeder de Witt (2025). *Architecting Resilient LLM Agents: A Guide to Secure Plan-then-Execute Implementations.*
**arXiv:** [2509.08646](https://arxiv.org/abs/2509.08646)

**Key Findings:**
- Separation of Planner from Executor provides **control-flow integrity**
- Reduces **prompt injection risk** by creating isolated execution contexts
- Improves predictability over reactive approaches like ReAct (Reason + Act)
- Plan-then-Execute pattern is inherently more resilient to indirect attacks

**Relevance to GAAI:**
- Provides security rationale for separation of Discovery and Delivery
- Supports the principle that the executor (Delivery) should only act on pre-authorized plans (backlog)
- Validates the governance model where authorization is explicit and auditable

### 2.3 ACE: Agentic Context Engineering

**Citation:**
Zhang, Qizheng, et al. (2025). *Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models.* ICLR 2026.
**arXiv:** [2510.04618](https://arxiv.org/abs/2510.04618)
**GitHub:** [ace-agent/ace](https://github.com/ace-agent/ace)

**Key Findings:**
- Unmanaged context accumulation **degrades agent performance**
- Context collapse and brevity bias erode details over time when context is not deliberately managed
- Deliberate context engineering yields **+10.6% improvement** on agent benchmarks
- ACE framework treats contexts as evolving playbooks that accumulate, refine, and organize strategies

**Relevance to GAAI:**
- Validates the **explicit memory model** (never auto-load)
- Supports agent-selected, task-relevant context loading
- Justifies the structured memory categories (semantic, episodic, procedural)
- Demonstrates why "more context ≠ better" — relevance is critical

### 2.4 Summary: What the Research Proves

| Research Paper | Key Finding | GAAI Design Validated |
|----------------|-------------|----------------------|
| GoalAct | Separating planning from execution: +12.22% success | Dual-Track architecture |
| Plan-then-Execute | Separation provides control-flow integrity | Backlog as authorization gate |
| ACE | Deliberate context engineering: +10.6% performance | Explicit, selective memory loading |

**Conclusion:** GAAI's architecture is not speculative. It is built on demonstrated performance improvements from recent research.

---

## 3. Core Theoretical Insight: Dual-Track Architecture

### 3.1 The Fundamental Principle

**Planning and execution must never share a context window.**

This is the most important architectural decision in GAAI. It drives everything else.

### 3.2 Why Separation Matters

**Empirical basis:**
- +12.22% success rate improvement (GoalAct)
- Control-flow integrity (Plan-then-Execute)
- Prevents most common AI failure: **building the wrong thing fast**

**Cognitive basis:**
- Planning requires divergent thinking (exploration, clarification, options)
- Execution requires convergent thinking (deterministic, focused, bounded)
- Mixing these in one context creates cognitive interference

### 3.3 The GAAI Implementation

```
Discovery Agent (Reasoning Only)
    ↓
Backlog: authorization gate (status: refined)
    ↓
Delivery Agent (Execution Only)
```

The backlog is the **hard gate** that enforces separation. Nothing executes without explicit authorization.

### 3.4 The Two Tracks

| Dimension | Discovery Track | Delivery Track |
|-----------|----------------|----------------|
| **Interlocutor** | Human | Backlog |
| **Nature** | Conversation + clarification | Deterministic execution |
| **Output** | PRDs, Epics, Stories (~short) | Code, tests, reports |
| **Interruptions** | Frequent (questions) | Rare (escalation only) |
| **Authority source** | Human intent | Backlog with `status: refined` |
| **Context accumulation risk** | Low | High |
| **Session structure** | One conversation thread | Multi-phase loop with checkpoints |

### 3.5 What This Forces

The dual-track architecture **forces the right question first:**

1. **"Is this the right thing to build?"** ← Discovery answers this
2. **"How do we build it?"** ← Delivery answers this

Never in the same conversation. Never in the same context window.

---

## 4. The Five Fundamental Concepts

### 4.1 Concept 1: Dual Track

**Definition:** Discovery and Delivery are two architecturally different systems with a formal handoff gate.

**Core Rules:**
- Discovery never writes code, never defines technical implementation
- Delivery never redefines product intent, never adds unvalidated scope
- The backlog is the only communication channel between tracks

**Why This Works:**
- Prevents building the wrong thing fast (most common AI failure)
- Ensures clarity before complexity
- Makes authorization explicit and auditable

### 4.2 Concept 2: The Backlog as Sole Authorization

```yaml
# .gaai/project/contexts/backlog/active.backlog.yaml
- id: E01S01
  title: "User password reset via email"
  status: refined  # Only this status triggers execution
  acceptance_criteria: |
    - Token expires after 1 hour
    - Invalid tokens return 400
```

**Core Rule (Non-negotiable):** If it's not in the backlog, it must not be executed.

**Why This Works:**
- Makes authorization auditable
- Prevents "do things you didn't explicitly decide"
- Forces Discovery before Delivery (can't deliver what hasn't been discovered)
- Single source of truth for what is authorized

**State Machine:**
```
draft → refined → in_progress → done | failed
```

- Only Discovery may move from `draft` → `refined`
- Delivery may only consume items in `refined`
- This state machine is a **governance mechanism**, not a convenience

### 4.3 Concept 3: Agents Reason, Skills Execute — Never Both

| | Agent | Skill |
|---|---|---|
| **Interprets intent** | ✅ Yes | ❌ No |
| **Selects context** | ✅ Yes | ❌ No |
| **Decides strategy** | ✅ Yes | ❌ No |
| **Executes procedure** | ❌ No | ✅ Yes |
| **Produces artefacts** | ❌ No | ✅ Yes |

**Core Rule:** "If a skill appears to think, it is wrongly designed."

**Why This Works:**
- **Predictability**: Given skill inputs, output is deterministic
- **Isolation**: Skills run in isolated context windows — no state bleeds
- **Testability**: Skills can be validated independently
- **Composability**: Agents assemble different skill sequences for different situations

**Mental Model:**
- **Agent** = conductor of an orchestra (selects the music, coordinates the musicians)
- **Skill** = musician (plays their part exactly as written)

### 4.4 Concept 4: Explicit Memory — Never Auto-Loaded

```
Memory Structure:
.gaai/project/contexts/memory/
├── project/context.md         ← Semantic (always loaded)
├── decisions/_log.md          ← Episodic (append-only, selective load)
├── patterns/conventions.md    ← Procedural (updated as conventions evolve)
├── summaries/                 ← Compacted episodic
└── sessions/                  ← Working memory (temporary)
```

**Core Rule:** Memory is NEVER auto-loaded. Agents invoke `memory-retrieve` explicitly.

**Why This Works:**
- **Token efficiency**: Loading all memory wastes tokens; most irrelevant to any task
- **Signal quality**: More context ≠ better. Irrelevant memory introduces noise → drift
- **Reproducibility**: Know exactly what context was loaded → reproducible reasoning
- **Auditability**: See what the agent knew when it made decisions

**Research Validation:** ACE paper shows deliberate context management yields +10.6% performance.

### 4.5 Concept 5: Artefacts as Evidence (Not Authority)

| Documents intent | Authorizes execution |
|---|---|
| Epic artefact | Backlog item |
| Story artefact | Backlog item with `status: refined` |
| PRD | Backlog items it generates |

**Core Rule:** Artefacts explain — only the backlog authorizes.

**Why This Works:**
- Artefacts are documentation, not control mechanisms
- A Story with no backlog entry cannot trigger execution
- A backlog item with no artefact can still execute (though artefacts recommended)
- **Separates evidence from authority**

**Mental Model:**
- **Artefact** = blueprint (shows what was designed)
- **Backlog** = building permit (authorizes construction)

You can have a blueprint without a permit (discovery work), but you cannot build without a permit.

---

## 5. Cognitive Science: Memory Model

### 5.1 The Memory Science Foundation

GAAI's memory structure maps directly to memory types from cognitive science:

| Memory Type | GAAI Category | Purpose | Persistence |
|-------------|---------------|---------|-------------|
| **Semantic** | `project/` | Stable facts about the project | Permanent |
| **Episodic** | `decisions/` | What happened, when, why | Append-only log |
| **Procedural** | `patterns/` | How to do things | Updated as conventions evolve |
| **Working** | `sessions/` | Short-term, volatile | Temporary (archived after summarization) |
| **Compacted Episodic** | `summaries/` | Distilled long-term memory | Replaces verbose session notes |

### 5.2 Why This Structure

**Semantic Memory (`project/context.md`)**
- Always loaded — project fundamentals every agent needs
- What the project is, who it's for, tech stack, constraints
- Analogy: "France is a country in Europe" (stable fact)

**Episodic Memory (`decisions/_log.md`)**
- Append-only log of durable decisions
- Loaded selectively by `memory-retrieve`
- Analogy: "I went to Paris in June 2020" (specific event with context)

**Procedural Memory (`patterns/conventions.md`)**
- Coding conventions, testing approach, naming rules
- Delivery Agent loads this before every implementation
- Analogy: "How to ride a bicycle" (procedural knowledge)

**Working Memory (`sessions/`)**
- Temporary notes during active work
- Gets summarized and archived
- Analogy: "Holding a phone number in mind while dialing"

### 5.3 Memory Lifecycle

```
Decision made during session
    ↓
decision-extraction → structured entry
    ↓
memory-ingest → appended to decisions/_log.md
    ↓
memory-retrieve → loads relevant subset for next session
    ↓
memory-compact → distills when file grows large
    ↓
memory-snapshot → archived before risky work
```

### 5.4 The Anti-Pattern: Auto-Loading

**What most tools do:** Dump everything into context at session start.

**Why this fails:**
1. **Token waste** — most memory irrelevant to current task
2. **Noise introduction** — irrelevant context causes drift
3. **Context collapse** — details erode over time (ACE paper validates this)
4. **Non-reproducible** — can't reproduce agent reasoning without knowing exact context

**GAAI's approach:** Agent explicitly selects what it needs. This makes behavior:
- Token-efficient
- Signal-focused
- Reproducible
- Auditable

---

## 6. Software Engineering Principles

### 6.1 Single Responsibility Principle (Agents)

Each agent has exactly one responsibility:

| Agent | Responsibility | What It Does NOT Do |
|-------|----------------|---------------------|
| Discovery | Clarify intent, create artefacts | Write code, execute tests |
| Delivery | Implement validated Stories | Redefine product intent, add unvalidated scope |
| Bootstrap | Initialize project context | Implement features, run in delivery loop |

**Consequence:** Agent prompts stay focused. No role ambiguity.

### 6.2 Separation of Concerns (Architecture)

```
Planning ≠ Execution
Reasoning ≠ Doing
Evidence ≠ Authority
Memory ≠ Context Window
```

Each concern has its own mechanism. No mixing.

### 6.3 Explicit Over Implicit

**Explicit:**
- Backlog states (draft → refined → in_progress → done)
- Memory retrieval (`memory-retrieve` skill invoked explicitly)
- Skill invocation (agent references skill by name)
- Authorization (backlog entry with `status: refined`)

**Implicit (forbidden in GAAI):**
- Auto-loading memory
- Inferring what to build from conversation
- Guessing scope boundaries
- Silent execution without backlog entry

**Why:** Explicit systems are:
- Predictable
- Auditable
- Debuggable
- Reproducible

### 6.4 Fail-Safe Defaults

**Default behavior when in doubt: STOP.**

- Conflict between instruction and rule → stop, surface conflict, wait for human
- Ambiguity in acceptance criteria → stop, escalate to Discovery
- Structural failure (not recoverable bug) → escalate immediately, no retry

**Rule:** "If in doubt: stop and ask. Always."

**Why:** Guessing is the enemy of governance. Escalation is preferred to silent drift.

---

## 7. Mental Models

### 7.1 The Orchestra Model (Agents vs. Skills)

**Agent** = Conductor
- Interprets the score (intent)
- Selects which musicians play (skill selection)
- Coordinates timing and flow
- Does NOT play any instrument

**Skill** = Musician
- Plays their part exactly as written
- Does NOT interpret the score
- Does NOT decide when to play
- Predictable, repeatable, excellent at one thing

**Anti-pattern:** A conductor who also plays violin while conducting. Role confusion → chaos.

### 7.2 The Building Permit Model (Artefacts vs. Backlog)

**Artefact** = Blueprint
- Shows what was designed
- Documents intent
- Can exist without authorization

**Backlog** = Building Permit
- Authorizes construction
- Legal authority to proceed
- Required before work starts

**Why this matters:**
- You can design (create artefacts) all day without building
- You cannot build (execute) without a permit (backlog entry)
- Separates thinking from doing

### 7.3 The Library Model (Memory)

**Traditional approach:** Carry all books with you everywhere (auto-load all memory)

**GAAI approach:** Visit library, check out only books relevant to current task (explicit retrieval)

**Benefits:**
- Less weight to carry (fewer tokens)
- Focused reading (higher signal quality)
- Know what you read (reproducible)
- Return books when done (context cleanup)

### 7.4 The State Machine Model (Backlog Lifecycle)

```
draft     → not validated, not ready
refined   → validated, authorized, ready to execute
in_progress → currently being implemented
done      → passed QA, completed
failed    → cannot be completed without human intervention
```

**State transitions are governance events.** Only specific agents may trigger specific transitions:

- `draft → refined`: Discovery only
- `refined → in_progress`: Delivery only
- `in_progress → done`: Delivery (after QA PASS)
- `in_progress → failed`: Delivery (after escalation)

### 7.5 The Hard Gate Model (Authorization)

```
Everything on the left requires human thinking.
Everything on the right is AI execution.
The gate between them is non-negotiable.

[Human Intent] → [Discovery] → |GATE| → [Delivery] → [Code]
                                 ↑
                            THE BACKLOG
```

**The gate prevents:**
- Building before deciding
- Executing before authorizing
- Doing before thinking

---

## 8. Design Philosophy

### 8.1 The Five Core Principles (Non-Negotiable)

1. **Every execution unit must be in the backlog.**
   - If it's not there, it must not be executed
   - Prevents uncontrolled scope drift

2. **Every agent action must reference a skill.**
   - Agents reason, skills execute
   - Separation prevents cascading errors

3. **Memory is explicit, never auto-loaded.**
   - Agents select what they need
   - Prevents context pollution and token waste

4. **Artefacts document — they do not authorize.**
   - Only the backlog authorizes execution
   - Separates evidence from control

5. **When in doubt, stop and ask.**
   - Ambiguity is always resolved before execution
   - Escalation is preferred to guessing

### 8.2 The Design Values

> "Clarity beats intelligence. Governance beats creativity. Artefacts beat memory."

The framework intentionally prioritizes **reliability over cleverness**. It is designed to be:

| Value | Meaning | Anti-Value |
|-------|---------|------------|
| **Boring** | Predictable, not surprising | Magical, clever |
| **Strict** | Governed, not flexible | Permissive, adaptive |
| **Explicit** | Observable, not magical | Implicit, inferred |
| **Auditable** | Traceable, every decision linked to authority | Black box |
| **Transparent** | All rules readable in plain text | Opaque, hidden logic |

**Why boring is good:**
- Boring systems don't surprise you
- Boring systems are debuggable
- Boring systems scale reliably
- Boring systems are maintainable

### 8.3 File-Based Over SDK-Based

**Decision:** Markdown + YAML + bash. No code library, no npm package, no SDK.

**Why:**
- Zero-friction installation: `cp -r .gaai/ <project>`
- No dependency management, no version conflicts
- Works with any AI tool that can read files
- Users own the files completely — fork and modify
- Transparent: every rule readable in plain text

**Trade-off accepted:** No programmatic enforcement. Relies on agents following files.

### 8.4 Fork & Own Distribution Model

**Decision:** Users fork the GitHub template repo. No community skill marketplace.

**Why:**
- Community skill marketplace creates governance risk (untrusted skills)
- Projects have wildly different conventions — shared skills would be too generic
- Fork & Own means framework serves the project, not the community
- ELv2 license: users can do anything except offer it as competing hosted service

**Trade-off accepted:** No ecosystem effect, no skill sharing between projects (acceptable for v1.0)

---

## 9. Architecture Decision Records

GAAI documents 10 explicit ADRs. Each one represents a deliberate choice with known trade-offs.

### ADR-001: File-Based, Not SDK-Based

**Decision:** No code library, no npm package
**Rationale:** Zero friction, transparency, tool-agnostic
**Trade-off:** No programmatic enforcement

### ADR-002: Backlog as Sole Authorization

**Decision:** Delivery may only act on backlog items
**Rationale:** Prevents "do things you didn't decide"
**Trade-off:** Overhead for trivial tasks

### ADR-003: Explicit Memory, Never Auto-Loaded

**Decision:** Agents select memory; nothing auto-loads
**Rationale:** Token efficiency, signal quality, reproducibility
**Trade-off:** Agents must invoke `memory-retrieve` explicitly

### ADR-004: Agents Reason, Skills Execute — Never Both

**Decision:** Strict separation — agents decide, skills do
**Rationale:** Predictability, isolation, testability, composability
**Trade-off:** More files, more explicit invocation

### ADR-005: Fork & Own Distribution

**Decision:** No community skill marketplace
**Rationale:** Governance risk, project-specific conventions
**Trade-off:** No ecosystem effect

### ADR-006: Dual Track (Discovery vs. Delivery)

**Decision:** Planning and execution never share context window
**Rationale:** Prevents building the wrong thing fast
**Research basis:** GoalAct (+12.22%), Plan-then-Execute (control-flow integrity), ACE (+10.6%)
**Trade-off:** Discovery adds time before code is written (this is the point)

### ADR-007: YAML Backlog, Not Markdown Per Item

**Decision:** Single YAML file for backlog
**Rationale:** Machine-readable, easier diff/review/merge
**Trade-off:** Large backlogs in one file (mitigated by monthly archiving)

### ADR-008: Directory Index Files Named `README.{type}.md`

**Decision:** Not `README.md` (makes type explicit)
**Rationale:** Explicit file type, consistent naming
**Trade-off:** GitHub won't auto-render (acceptable for developer tool)

### ADR-009: SKILL.md Directory Structure (agentskills.io Spec)

**Decision:** Skills live in `{skill-name}/SKILL.md` directories
**Rationale:** Tool auto-discovery (spec-compliant)
**Trade-off:** More directories (but consistent)

### ADR-010: English Only

**Decision:** All framework files in English
**Rationale:** Global developer community works in English
**Trade-off:** Non-English speakers must read in English (acceptable for v1.0)

---

## 10. Orchestration Theory

### 10.1 The Core Principle

**Agents decide. Skills execute. Cron enforces hygiene.**

This defines the entire orchestration model.

### 10.2 Agent Responsibilities

#### Discovery Agent
**Role:** Human-facing clarifier

**Responsibilities:**
- Interpret human intent
- Determine task complexity
- Create and validate backlog entries
- Decide what becomes long-term memory

**May trigger:**
- Backlog creation/update
- `memory-ingest`
- `memory-retrieve`

**Must NOT:**
- Implement code
- Execute tests
- Auto-load memory without selection

#### Delivery Agent
**Role:** Pure executor

**Responsibilities:**
- Consume ready backlog items
- Analyze technical feasibility
- Implement code
- Generate and run tests
- Iterate until acceptance criteria PASS

**May trigger:**
- Code changes
- Test execution
- Artefact generation
- Backlog status updates

**Must NOT:**
- Interact directly with humans
- Create or modify long-term memory
- Bypass backlog rules

### 10.3 The Branch Model

All AI work targets **`staging`** branch. The `production` branch is human-only.

```
staging    ← AI works here
   │  PR (human review)
production ← Deploy via GitHub Actions
```

**Rules:**
- AI agents MUST NOT push to, merge to, or interact with `production`
- Delivery creates story branches from staging
- All implementation happens in worktrees (`git worktree add`)
- Squash merges back to staging serialized via `flock`
- Promotion staging → production is human action via GitHub PR

**Enforcement:** Pre-push hook blocks all pushes to `production` from development.

### 10.4 Escalation Protocol

**When agent encounters conflict between instruction and rule:**
- Stop immediately
- Surface the conflict explicitly (name instruction, name rule, state contradiction)
- Wait for human resolution

**When agent encounters ambiguity:**
- Stop (do not interpret intent)
- Escalate to Discovery for clarification
- Delivery must not begin on ambiguous criteria

**Rule:** "If in doubt: stop and ask. Always."

### 10.5 Forbidden Patterns

Explicitly forbidden:
- Agents auto-loading full memory
- Skills accessing memory implicitly
- Delivery ingesting memory
- Cron creating knowledge
- Bypassing backlog states
- Direct human → Delivery interaction

**Final Rule:** "If a behavior is not explicitly allowed, it is forbidden."

---

## 11. Skills Design Principles

### 11.1 The Core Constraint

**Hardcode the framework. Discover the project.**

Skills are framework-level artefacts. They outlive any single project state.

### 11.2 R8: Never Hardcode Resource Paths

**Forbidden:**
```yaml
# ❌ hardcoded memory file paths
inputs:
  - contexts/memory/project/context.md
  - contexts/memory/decisions/_log.md
```

**Correct:**
```yaml
# ✅ registry-driven
inputs:
  - contexts/memory/index.md  # registry — read first
  - contexts/memory/**        # resolved at runtime
```

**Why:** Memory categories can change. Skills must discover via registry, not assume.

### 11.3 R9: Never Hardcode Project-Specific Values

**Forbidden:**
```
# ❌ project stack hardcoded
Stack compatibility — does it work with CF Workers, Supabase, TypeScript?
```

**Correct:**
```
# ✅ derived from project context
Stack compatibility — does it work with the project's tech stack?
(read from `project` category file, resolved via index.md)
```

**Why:** Framework skills instantiated in different projects would carry wrong assumptions.

### 11.4 R10: Reference Memory by Category, Not Path

**Process:**
1. Read `contexts/memory/index.md` first
2. Identify relevant category by name/tag
3. Load file path registered for that category

**Never:** Construct or assume a memory file path without consulting index.

### 11.5 R11: Structural Constants Are Exceptions

**Correct to hardcode:**
- State machines (backlog states, QA verdicts)
- Output schemas (report formats, execution plan format)
- Severity scales (`low / medium / high / critical`)
- Framework paths (`.gaai/core/`, `contexts/rules/`)

**Why:** These define the framework grammar. Changing them is a governance decision, not project evolution.

### 11.6 The Failure Mode

**Why this matters:**

When a skill hardcodes project-specific values, **the failure is silent:**
- Agent executes skill with stale hardcoded paths
- Skill loads nothing or loads wrong thing
- No error thrown
- Output is subtly wrong
- System continues, corrupted

**This is worse than a loud failure.**

---

## 12. Sub-Agent Architecture (v3.0 Target)

### 12.1 Design Status

**Status:** v3.0 design target. Not adopted in v2.0.0.0.

This is the planned future architecture, fully designed and documented, waiting for trigger conditions.

### 12.2 Core Principles

1. **Delivery Agent is orchestrator-only** — never implements, never tests, never plans
2. **Sub-agents are ephemeral** — lifecycle: spawn → execute → handoff → die
3. **Right tool for the task** — complexity determines team composition
4. **Discovery is out of scope** — conversational continuity is its core value; sub-agents would break it

### 12.3 Why Orchestrator-Only?

**Current v2.0 problem:** Delivery can both orchestrate AND execute. This creates:
- Ambiguity: when to orchestrate vs. execute?
- Context bloat: skills are superset of both roles
- Drift: decision made at runtime, case by case

**v3.0 solution:** Delivery is pure orchestrator.
- Skills: evaluate-story, compose-team, spawn-sub-agents, collect-artefacts, escalate
- Never touches code, never writes tests, never builds plans
- Question "who does what" answered by topology, not runtime decision

**Result:** Single-responsibility principle applied to agents.

### 12.4 Team Composition Model

#### Tier 1: MicroDelivery (complexity ≤ 2)

Single sub-agent handles plan + implement + verify in one context.

**Use cases:** Bug fixes, typos, single-line changes, dependency updates

#### Tier 2: Core Team (complexity 3-7)

Three specialized sub-agents, sequentially coordinated:
1. **Planning Sub-Agent** → produces execution plan
2. **Implementation Sub-Agent** → produces code + tests
3. **QA Sub-Agent** → validates against acceptance criteria

**Use cases:** Standard features, refactors touching 3-7 files

#### Tier 3: Core Team + Specialists (complexity ≥ 8)

Core team + specialist sub-agents invoked per-phase when Implementation identifies domain-specific work.

**Specialists:**
- db-migration (for schema changes)
- api-integration (for external services)
- ui-component (for frontend work)
- security-audit (for auth/crypto)

**Use cases:** Multi-module features, migrations, complex integrations

### 12.5 Sub-Agent Lifecycle (Invariant)

Every sub-agent follows this four-step lifecycle:

```
1. SPAWN
   Orchestrator creates sub-agent with explicit context bundle
   Context bundle = set of files, not live context
   No access to orchestrator's context window

2. EXECUTE
   Sub-agent runs task autonomously
   No communication with orchestrator during execution
   No communication with sibling sub-agents
   All inputs from context bundle provided at spawn

3. HANDOFF
   Sub-agent writes structured artefact to known file path
   Sub-agent signals completion (exit 0)
   Sub-agent terminates — context window released

4. COLLECT
   Orchestrator reads artefact
   Validates structure and completeness
   Decides: proceed, re-spawn with enriched context, or escalate
```

**No exceptions.** Sub-agents do not call back. They do not share state. Only communication channel: artefact file.

### 12.6 Why Discovery Does NOT Use Sub-Agents

| Dimension | Discovery | Delivery |
|-----------|-----------|----------|
| Primary interlocutor | Human | Backlog |
| Nature of work | Conversation + clarification | Deterministic execution |
| Output volume | Short artefacts (~3K tokens) | Code, tests, reports (large) |
| Interruptions | Frequent (human questions) | Rare (escalation only) |
| Context accumulation risk | Low | High |

**Discovery requires conversational continuity.** Sub-agents isolated from conversation thread cannot access nuance from earlier in conversation. Fragmenting Discovery would produce incoherent artefacts.

**For Discovery, single coherent context is a feature, not a constraint.**

### 12.7 Trigger Conditions for v3.0 Adoption

1. Claude Code Task agents reach stable API
2. Real-world evidence Stories benefit from phase isolation
3. Specialist registry pattern validated against real projects

**What does NOT change:**
- Backlog as sole authorization
- File-based artefact model
- Ephemeral agent lifecycle
- GAAI philosophy: boring, strict, explicit

**Only orchestration topology changes. Governance model stays the same.**

---

## 13. Implementation Lessons

### 13.1 Key Lessons from the Design

**Lesson 1: Boring Systems Win**
- Predictable beats clever
- Explicit beats implicit
- Simple beats optimized (initially)

**Lesson 2: Governance Enables Speed**
- Authorization gates prevent rework
- Explicit memory prevents repeated mistakes
- Clear roles prevent role confusion

**Lesson 3: Separation of Concerns Is Measurable**
- Research shows +12% success improvement
- Not opinion — empirical validation

**Lesson 4: File-Based Is a Feature**
- Transparency matters more than programmatic enforcement
- Tool-agnostic outlasts any single tool
- Users can read, audit, fork, own

**Lesson 5: Context Is NOT Memory**
- More context ≠ better (ACE validates this)
- Relevance > volume
- Explicit selection > auto-loading

### 13.2 When to Use GAAI

**Use GAAI when:**
- Project will span multiple sessions
- Multiple people (or AI agents) will work on it
- Decisions need to be durable and auditable
- Scope drift is a risk
- Governance matters as much as velocity

**Don't use GAAI when:**
- One-off scripts
- Throwaway prototypes
- Single-session work
- Governance overhead exceeds project value

### 13.3 Anti-Patterns to Avoid

**Anti-pattern 1: Bypassing the backlog**
- "Just this once" leads to drift
- Every execution unit must be authorized

**Anti-pattern 2: Auto-loading memory**
- Defeats the purpose of explicit selection
- Introduces noise and token waste

**Anti-pattern 3: Agents that both reason and execute**
- Role confusion
- Predictability lost

**Anti-pattern 4: Hardcoding project state in skills**
- Silent failure when project evolves
- Discover the project; hardcode the framework

**Anti-pattern 5: Guessing instead of escalating**
- Ambiguity resolved by humans, not AI
- Stop and ask when in doubt

---

## 14. Further Reading & Resources

### 14.1 Research Papers (Full Citations)

1. **GoalAct: Enhancing LLM-Based Agents via Global Planning and Hierarchical Execution**
   - Authors: Chen et al.
   - Published: NCIIP 2025 (Best Paper Award)
   - arXiv: [2504.16563](https://arxiv.org/abs/2504.16563)
   - GitHub: [cjj826/GoalAct](https://github.com/cjj826/GoalAct)
   - Key Finding: +12.22% success rate improvement from separating planning and execution

2. **Architecting Resilient LLM Agents: A Guide to Secure Plan-then-Execute Implementations**
   - Authors: Ron F. Del Rosario, Klaudia Krawiecka, Christian Schroeder de Witt
   - Published: September 10, 2025
   - arXiv: [2509.08646](https://arxiv.org/abs/2509.08646)
   - Key Finding: Control-flow integrity and reduced prompt injection risk

3. **Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models**
   - Authors: Qizheng Zhang et al.
   - Published: ICLR 2026
   - arXiv: [2510.04618](https://arxiv.org/abs/2510.04618)
   - GitHub: [ace-agent/ace](https://github.com/ace-agent/ace)
   - Key Finding: +10.6% performance improvement from deliberate context engineering

### 14.2 GAAI Framework Files (Critical Reading)

| File | Purpose |
|------|---------|
| `.gaai/core/GAAI.md` | Full framework reference |
| `.gaai/core/QUICK-REFERENCE.md` | Daily cheat sheet |
| `GAAI-framework/README.md` | Marketing + installation |
| `GAAI-framework/docs/01-what-is-gaai.md` | Problem statement |
| `GAAI-framework/docs/02-core-concepts.md` | Five core concepts deep dive |
| `GAAI-framework/docs/architecture/design-decisions.md` | 10 ADRs with research basis |
| `GAAI-framework/docs/architecture/memory-model.md` | Memory structure & lifecycle |
| `GAAI-framework/docs/architecture/agent-skills-spec.md` | agentskills.io implementation |
| `GAAI-framework/docs/architecture/sub-agent-orchestration.md` | v3.0 design target |
| `.gaai/core/contexts/rules/orchestration.rules.md` | Orchestration governance |
| `.gaai/core/contexts/rules/skills-design.rules.md` | Skill authoring constraints |
| `.gaai/core/skills/README.skills.md` | Skill catalog |

### 14.3 External Resources

- **agentskills.io** — Community specification for AI agent skills
- **Claude Code** — Primary AI tool with Task agent support
- **GAAI GitHub Repository** — Official framework source

### 14.4 Related Concepts & Theories

**Software Engineering:**
- Single Responsibility Principle (SRP)
- Separation of Concerns (SoC)
- Fail-Safe Defaults
- Explicit over Implicit (Zen of Python)
- Command Query Separation (CQS)

**Cognitive Science:**
- Working Memory vs. Long-Term Memory
- Semantic vs. Episodic vs. Procedural Memory
- Context Collapse (information loss over iterations)
- Cognitive Load Theory

**Systems Theory:**
- Control-Flow Integrity
- Authorization vs. Authentication
- State Machines and Finite Automata
- Orchestration vs. Choreography

**AI Research:**
- ReAct (Reason + Act) — reactive pattern
- Plan-then-Execute — deliberative pattern
- Hierarchical Task Networks (HTN)
- Multi-Agent Systems (MAS)

---

## Appendix: The Philosophy in One Page

### The Problem
AI without governance leads to drift, decision loss, constraint violations, and authorization ambiguity.

### The Insight
Most AI problems are coordination problems, not intelligence problems.

### The Solution
Make coordination explicit:
1. **What is authorized** — backlog is the only authority
2. **Who decides vs. who executes** — agents reason, skills execute
3. **What the AI knows** — memory is explicit, agent-selected
4. **What "done" looks like** — acceptance criteria are the contract

### The Architecture
**Dual-Track:** Planning and execution never share a context window.

```
Discovery (Human-Facing) → Backlog (Gate) → Delivery (Autonomous)
```

### The Research
- GoalAct: +12.22% from separation
- Plan-then-Execute: Control-flow integrity
- ACE: +10.6% from deliberate context engineering

### The Values
Boring. Strict. Explicit. Auditable. Transparent.

### The Result
Clarity beats intelligence. Governance beats creativity. Artefacts beat memory.

---

**End of Document**

---

## Document Metadata

**Author:** Analysis by Claude Sonnet 4.5
**Framework Analyzed:** GAAI v2.0.0.0
**Source Repository:** /Users/rkraybill/Repo/GAAI
**Date Created:** 2026-03-12
**Version:** 1.0

**Research Papers Cited:**
- GoalAct (Chen et al., 2025) — arXiv:2504.16563
- Plan-then-Execute (Del Rosario et al., 2025) — arXiv:2509.08646
- ACE (Zhang et al., 2025) — arXiv:2510.04618

**License:** This analysis document is provided for educational purposes.
**Framework License:** GAAI framework uses ELv2 license.