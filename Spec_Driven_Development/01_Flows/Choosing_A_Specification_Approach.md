# Choosing A Specification Approach

## Purpose

Use this when you need to decide which specification approach fits a piece of work.

The goal is not to pick one "best" approach. The goal is to match the specification layer to the actual problem, and to know when multiple layers should be composed together.

If you have a specific piece of work in front of you and want a step-by-step walkthrough, use `Specification_Approach_Flowchart.md` instead. This document is the deeper reference for understanding when each approach has advantages.

This flow draws on the concepts of specification layering, specification levels, and the human-AI responsibility boundary.

---

## When To Use Spec-Driven Development

SDD is the right choice when the primary concern is **intent preservation and regeneration**.

Use SDD (at the appropriate level) when:
- you are generating code with AI and need the output to be reproducible
- you need to preserve the rationale for why the system works the way it does
- requirements will evolve and you want to regenerate rather than patch
- the specification is more valuable long-term than the code
- you want to maintain a clear human-AI responsibility boundary

### Choosing The SDD Level

**Spec-first** (Level 1) when:
- the work is a one-off that will not be regenerated
- you want upfront clarity but do not need long-term specification maintenance
- the specification is a planning tool, not a durable artifact

**Spec-anchored** (Level 2) when:
- the system will be maintained over time
- you want a living specification but cannot commit to full regeneration
- direct code edits will happen but should be reflected back to the spec

**Spec-as-source** (Level 3) when:
- AI code generation is fast and reliable enough for your context
- verification criteria can confirm regenerated output
- you want the specification to be the single source of truth
- the cost of maintaining code exceeds the cost of maintaining specifications

---

## When TDD Is The Better Choice

TDD wins when the primary concern is **implementation correctness at the unit level**.

Use TDD when:
- you are writing algorithmic code where edge cases matter (parsers, calculators, state machines, data transformations)
- you are refactoring existing code and need a safety net against regressions
- the implementation details matter more than the high-level intent (the "what" is obvious; the "how" is hard)
- you need fast feedback on whether individual units work correctly
- the code is performance-critical and needs specific behavior guarantees

TDD is less helpful when:
- the challenge is defining what to build, not how to build it
- the system is primarily configuration or integration (little algorithmic logic)
- you are working at the architecture level where unit tests do not capture the relevant concerns

---

## When BDD Is The Better Choice

BDD wins when the primary concern is **stakeholder visibility and shared understanding of behavior**.

Use BDD when:
- product owners, QA, and developers need a shared language for requirements
- acceptance criteria must be readable by non-technical stakeholders
- user-facing workflows are the primary unit of specification
- you need living documentation that is both human-readable and executable
- the risk is building the wrong thing rather than building it wrong

BDD is less helpful when:
- the work is purely technical infrastructure with no user-visible behavior
- the team is small enough that informal communication covers shared understanding
- the overhead of structured scenarios exceeds the communication benefit

---

## When Contract-First Is The Better Choice

Contract-first wins when the primary concern is **interface stability across teams or services**.

Use contract-first when:
- multiple teams need to develop against the same API in parallel
- microservices or distributed systems need stable integration points
- you need machine-readable interface definitions for code generation, validation, or documentation
- the interface is the product (public APIs, SDKs, data exchange formats)
- breaking changes at the interface level would be costly

Contract-first is less helpful when:
- you are building a monolithic system with internal-only interfaces
- the interface is fluid and still being designed (contract-first too early freezes a premature design)
- the team owns both sides of the interface and can coordinate informally

---

## When Design-Doc-Driven Is The Better Choice

Design-doc-driven wins when the primary concern is **organizational alignment and decision documentation**.

Use design-doc-driven when:
- the problem space is ambiguous and needs exploration before implementation
- multiple stakeholders need to agree on approach before work begins
- you need a record of what alternatives were considered and why one was chosen
- the decision itself is the valuable artifact (Architecture Decision Records)
- the work is large enough that misalignment would be expensive to correct

Design-doc-driven is less helpful when:
- the problem is well-understood and the approach is obvious
- the team is small and aligned enough to not need formal proposals
- speed matters more than documented rationale
- the work is too small to justify the overhead of a design document

---

## How They Layer Together In Practice

### Example: New User-Facing Feature With AI Code Generation

1. **Design doc** (if the approach is non-obvious): Why this feature, what alternatives, what was decided
2. **SDD specification** (Level 2 or 3): Outcomes, constraints, scope, verification criteria
3. **BDD scenarios**: Given/When/Then for each user workflow
4. **API contracts** (if applicable): Interface definitions for any new endpoints
5. **TDD tests**: Unit-level correctness for complex logic

### Example: Internal Microservice API

1. **Contract-first**: Define the OpenAPI spec
2. **SDD specification** (Level 1 or 2): Document the service's purpose and constraints
3. **TDD tests**: Implementation correctness for business logic

### Example: Refactoring Existing Code

1. **TDD tests**: Write tests around existing behavior before changing anything
2. **SDD specification** (Level 1): Document what the refactored code should accomplish
3. Refactor with the safety net of tests confirming behavior preservation

### Example: Configuration-Heavy Infrastructure

1. **SDD specification** (Level 3): The specification is the source; infrastructure code is generated
2. **Contract-first** (if applicable): Interface definitions for service boundaries
3. Verification criteria confirm the generated infrastructure works correctly

---

## Quick Decision Heuristics

**Ask: What is the primary risk?**

- Risk is **building the wrong thing** → BDD (shared behavior understanding)
- Risk is **losing intent over time** → SDD (intent preservation)
- Risk is **implementation bugs** → TDD (correctness verification)
- Risk is **integration failures** → Contract-first (interface stability)
- Risk is **team misalignment** → Design-doc-driven (organizational consensus)

**Ask: What is the primary audience for the specification?**

- Product owners and stakeholders → BDD
- AI code generator → SDD
- Other development teams → Contract-first
- Future maintainers → SDD or Design-doc-driven
- The developer themselves → TDD

**Ask: How many layers does this work need?**

- Small, well-understood change → 1 layer (probably TDD)
- User-facing feature → 2-3 layers (BDD + SDD + TDD)
- Multi-team API → 2-3 layers (Contract-first + SDD + TDD)
- Major initiative → 3-5 layers depending on scope
- AI-generated system → SDD + TDD at minimum

---

## Final Rule

No single specification approach handles every altitude of concern. Match the approach to the risk, compose layers when multiple concerns are present, and invest in specification rigor proportional to the value it provides.

The most common mistake is not choosing wrong—it is choosing only one layer when the work needs two or three.
