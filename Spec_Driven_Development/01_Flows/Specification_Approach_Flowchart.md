# Specification Approach Flowchart

## Purpose

Use this when you have a piece of work in front of you and need to decide which specification approaches to engage.

This is not a "pick one" decision. It is a layering exercise. Most non-trivial work benefits from two or three approaches working together at different altitudes. Walk through the steps below to build your combination.

For deeper reference on when each approach has advantages, see `Choosing_A_Specification_Approach.md`.

---

## Visual Flowchart

### Entry Point

```mermaid
flowchart TD
    START([What are you about to do?])
    START --> NEW[New system or feature]
    START --> BUG[Bug fix or refactor]
    START --> API[API or integration boundary]
    START --> EXPLORE[Ambiguous problem space]

    NEW -->|see below| F1([New Feature Path])
    BUG -->|see below| F2([Bug Fix Path])
    API -->|see below| F3([API Path])
    EXPLORE -->|see below| F4([Exploration Path])

    style START fill:#4a90d9,color:#fff
    style F1 fill:#2ecc71,color:#fff
    style F2 fill:#e67e22,color:#fff
    style F3 fill:#9b59b6,color:#fff
    style F4 fill:#3498db,color:#fff
```

### Bug Fix / Refactor Path

```mermaid
flowchart TD
    BUG([Bug fix or refactor])
    BUG --> TDD[Start with TDD]
    TDD --> SIZE{Small isolated fix?}
    SIZE -->|Yes| DONE1([TDD alone])
    SIZE -->|No| SCOPE{What kind of change?}
    SCOPE -->|Structural refactor| DONE2([TDD + Spec-first L1])
    SCOPE -->|Reveals design gap| DONE3([TDD + update existing spec])

    style BUG fill:#e67e22,color:#fff
    style DONE1 fill:#2ecc71,color:#fff
    style DONE2 fill:#2ecc71,color:#fff
    style DONE3 fill:#2ecc71,color:#fff
```

### API / Integration Path

```mermaid
flowchart TD
    API([API or integration boundary])
    API --> CF[Start with Contract-First]
    CF --> TEAMS{Multiple teams?}
    TEAMS -->|Yes| DONE1([Contract-first + TDD])
    TEAMS -->|No| OWN{Own both sides?}
    OWN -->|Yes, internal| DONE2([Contract-first + SDD L1-2])
    OWN -->|Interface is the product| DONE3([Contract-first + BDD + SDD L2+])

    style API fill:#9b59b6,color:#fff
    style DONE1 fill:#2ecc71,color:#fff
    style DONE2 fill:#2ecc71,color:#fff
    style DONE3 fill:#2ecc71,color:#fff
```

### Exploration Path

```mermaid
flowchart TD
    EXP([Ambiguous problem space])
    EXP --> DD[Start with Design Doc / RFC / ADR]
    DD --> BUYIN{Need org buy-in?}
    BUYIN -->|Yes| ALIGN[Write proposal, get alignment]
    BUYIN -->|No| LIGHT[Lightweight doc or notes]
    ALIGN --> NEXT([Proceed to New Feature Path])
    LIGHT --> NEXT

    style EXP fill:#3498db,color:#fff
    style NEXT fill:#2ecc71,color:#fff
```

### New Feature Path

```mermaid
flowchart TD
    NEW([New system or feature])
    NEW --> AUD{Who is the audience?}
    AUD -->|You + AI| SDD[SDD core layer]
    AUD -->|Dev team| SDDT[SDD + TDD]
    AUD -->|Stakeholders| SDDB[SDD + BDD]
    AUD -->|Other teams| SDDC[SDD + Contract-first]

    SDD --> REGEN
    SDDT --> REGEN
    SDDB --> REGEN
    SDDC --> REGEN

    REGEN{Will code be regenerated?}
    REGEN -->|Yes, regenerated from spec| L3([Spec-as-source L3])
    REGEN -->|AI-generated, then hand-maintained| L2([Spec-anchored L2])
    REGEN -->|Spec is just a planning tool| L1([Spec-first L1])
    REGEN -->|No spec value| SKIP([Skip SDD — use TDD/BDD])

    style NEW fill:#2ecc71,color:#fff
    style L3 fill:#27ae60,color:#fff
    style L2 fill:#f39c12,color:#fff
    style L1 fill:#e74c3c,color:#fff
    style SKIP fill:#95a5a6,color:#fff
```

### Risk Check — Add Layers As Needed

```mermaid
flowchart LR
    RISK([Check your risks])
    RISK --> R1[Intent loss]
    RISK --> R2[Impl bugs]
    RISK --> R3[Wrong thing]
    RISK --> R4[Integration]
    RISK --> R5[Misalignment]

    R1 --> A1([+ SDD L2+])
    R2 --> A2([+ TDD])
    R3 --> A3([+ BDD])
    R4 --> A4([+ Contract-first])
    R5 --> A5([+ Design Doc])

    style RISK fill:#4a90d9,color:#fff
    style A1 fill:#27ae60,color:#fff
    style A2 fill:#e67e22,color:#fff
    style A3 fill:#e74c3c,color:#fff
    style A4 fill:#9b59b6,color:#fff
    style A5 fill:#3498db,color:#fff
```

> The full combined flowchart is also available in `Specification_Approach_Flowchart_Full.md`.

---

# Step 1: What Is The Nature Of The Work?

> Start here. What are you about to do?

If the work is:
- **Building a new system or feature** → go to Step 2
- **Fixing a bug or refactoring existing code** → go to the Bug Fix / Refactor Fast Path below
- **Defining or changing an API or integration boundary** → go to the API / Integration Fast Path below
- **Exploring an ambiguous problem space** → go to the Exploration Fast Path below

If it is a mix of these, identify the **dominant first activity** and start there. You can layer in other approaches as the work progresses.

---

## Bug Fix / Refactor Fast Path

The primary concern is **not breaking what already works**.

**Start with TDD.** Write tests around existing behavior before changing anything. The tests are your safety net—they define what "still works" means.

Then ask:

Is this a small, isolated fix?
- Yes → TDD is probably sufficient on its own. Fix, verify, done.

Is this a larger refactoring that changes structure but should preserve behavior?
- Yes → TDD for the safety net, plus a **spec-first** (Level 1) document that describes what the refactored code should accomplish. The spec prevents the refactoring from drifting into a redesign.

Is this a bug that reveals a gap in the original design intent?
- Yes → Fix the bug with TDD, then consider whether the specification (if one exists) needs updating. If the system uses spec-anchored or spec-as-source, update the spec to close the intent gap.

**Typical combination**: TDD alone, or TDD + Spec-first

**→ After completing the fast path, go to Step 5 to check if additional layers are needed.**

---

## API / Integration Fast Path

The primary concern is **interface stability across boundaries**.

**Start with Contract-First.** Define the interface (OpenAPI, GraphQL schema, Protobuf, JSON Schema) before implementing either side.

Then ask:

Are multiple teams developing against this interface in parallel?
- Yes → Contract-first is essential. It is the coordination mechanism. Add **TDD** on each side to verify implementations against the contract.

Is this an internal API where you own both sides?
- Yes → Contract-first is still useful but lighter. A clear interface definition prevents drift. Add **SDD** (Level 1 or 2) if the service's purpose and constraints need to be documented beyond the interface shape.

Is the interface the product (public API, SDK, data exchange format)?
- Yes → Contract-first is the primary specification. Add **BDD** if you need to verify end-to-end workflows across the interface. Add **SDD** (Level 2+) to preserve the rationale behind interface design decisions.

**Typical combination**: Contract-first + TDD, or Contract-first + SDD

**→ After completing the fast path, go to Step 5 to check if additional layers are needed.**

---

## Exploration Fast Path

The primary concern is **figuring out what to build before committing to an approach**.

**Start with Design-Doc-Driven.** Write a design document, RFC, or ADR that explores the problem, considers alternatives, and proposes an approach.

Then ask:

Do you need organizational buy-in before proceeding?
- Yes → The design doc is your alignment tool. Get agreement, then move to Step 2 to choose specification approaches for implementation.

Are you exploring alone or in a small team that is already aligned?
- Yes → A lightweight design doc (or even structured notes) is sufficient. Move to Step 2 once the approach is clear.

Is the ambiguity about **what** to build or **how** to build it?
- What → Design doc first, then BDD to lock down behavior, then implementation approaches
- How → Design doc first, then SDD to lock down architectural intent, then TDD for implementation

**Typical combination**: Design-doc + SDD, or Design-doc + BDD + TDD

**→ After the exploration clarifies the approach, go to Step 2 to build the full layer stack.**

---

# Step 2: Who Needs To Understand The Specification?

> Now that you know what kind of work this is, ask: who is the audience?

If the primary audience is:
- **You and your AI coding tool** → SDD is the core layer. The spec exists to drive generation and preserve intent. Go to Step 3.
- **Your development team** → SDD for intent, plus TDD for implementation contracts the team can rely on. Go to Step 3.
- **Non-technical stakeholders** (product, QA, compliance) → Add BDD. Stakeholders need human-readable scenarios, not specifications written for AI. Go to Step 3.
- **Other teams consuming your interface** → Add Contract-first. They need machine-readable interface definitions, not your internal specifications. Go to Step 3.
- **Future maintainers who need to understand decisions** → Add Design-doc-driven or ensure the SDD spec captures rationale, not just requirements. Go to Step 3.

Multiple audiences are common. Each audience may need a different layer.

---

# Step 3: Will This Code Be Regenerated Or Maintained By Hand?

> This determines your SDD level.

If the code will be:

**Generated by AI and potentially regenerated when requirements change** → Use **Spec-as-source** (Level 3). The specification is the maintained artifact. Code is a build output. Go to Step 4.

**Initially generated by AI but then maintained by hand afterward** → Use **Spec-anchored** (Level 2). The specification stays alive alongside the code. Major changes go through the spec, but direct code edits are acceptable. Go to Step 4.

**Written once (by human or AI) and then the specification is just a planning artifact** → Use **Spec-first** (Level 1). The spec served its purpose during initial development. It may not be maintained. Go to Step 4.

**Primarily hand-written code where specifications don't add much** → Skip SDD. Use TDD and/or BDD as your specification layers. Go to Step 4.

---

# Step 4: What Are The Primary Risks?

> Check each risk that applies. Each risk points to a layer that mitigates it.

**Risk: Losing intent over time** (no one will know why it works this way in six months)
- Mitigation → SDD (Level 2 or 3). The specification preserves rationale.

**Risk: Implementation bugs** (edge cases, algorithmic correctness, regression)
- Mitigation → TDD. Tests catch what specifications cannot.

**Risk: Building the wrong thing** (stakeholder misalignment, incorrect behavior assumptions)
- Mitigation → BDD. Executable scenarios force agreement on behavior.

**Risk: Integration failures** (services that do not connect, breaking API changes)
- Mitigation → Contract-first. Interface definitions prevent integration surprises.

**Risk: Team misalignment** (disagreement on approach, undocumented architectural decisions)
- Mitigation → Design-doc-driven. Written proposals force alignment before implementation.

**Risk: Intent drift during maintenance** (accumulated patches diverge from original design)
- Mitigation → SDD (Level 2+). Maintained specifications detect drift.

Most work has 2-3 applicable risks. That tells you how many layers you need.

---

# Step 5: Compose Your Layers

> Build your combination. Use only the layers your work actually needs.

Review what you have selected from the steps above and assemble your approach:

### Layer Check

| Layer | Include? | Reason |
|-------|----------|--------|
| **Design-doc** | If the problem was ambiguous or needs org alignment | Captures rationale and alternatives |
| **SDD** (with level) | If intent preservation or AI regeneration matters | Preserves what and why |
| **BDD** | If non-technical stakeholders need to verify behavior | Shared language for requirements |
| **Contract-first** | If interface boundaries are a coordination point | Stabilizes integration surfaces |
| **TDD** | If implementation correctness or refactoring safety matters | Catches bugs, enables safe changes |

### Common Combinations

**Solo AI-assisted feature development**: SDD (Level 2 or 3) + TDD

**User-facing feature with stakeholders**: BDD + SDD (Level 2) + TDD

**Multi-team API service**: Contract-first + SDD (Level 1 or 2) + TDD

**Bug fix or refactoring**: TDD alone, or TDD + Spec-first

**Major initiative with ambiguity**: Design-doc → SDD (Level 2 or 3) → BDD → TDD

**Infrastructure as code**: SDD (Level 3) + Contract-first (if service boundaries exist)

---

# Approach Profiles

## SDD (Spec-Driven Development)

**What it is**: Specifications define system intent; code implements specifications.

**Start here when**:
- You are generating code with AI
- Intent preservation matters beyond initial development
- You want to regenerate rather than patch

**Combine with**: TDD (implementation correctness), BDD (stakeholder behavior), Contract-first (interface boundaries)

**Skip when**: The work is a small bug fix, a one-off script, or purely exploratory code that will be thrown away.

---

## TDD (Test-Driven Development)

**What it is**: Tests define expected behavior at the code level; implementation satisfies the tests.

**Start here when**:
- You are fixing bugs or refactoring existing code
- The code is algorithmic or logic-heavy
- You need a regression safety net

**Combine with**: SDD (architectural intent), BDD (stakeholder-facing behavior), Contract-first (interface compliance)

**Skip when**: The work is primarily configuration, documentation, or infrastructure with no algorithmic logic.

---

## BDD (Behavior-Driven Development)

**What it is**: Human-readable scenarios define system behavior from the user's perspective.

**Start here when**:
- Non-technical stakeholders need to verify behavior
- User-facing workflows are the primary unit of work
- The risk is building the wrong thing

**Combine with**: SDD (architectural intent), TDD (implementation correctness)

**Skip when**: The work is purely technical infrastructure with no user-visible behavior, or the team is small enough that informal communication suffices.

---

## Contract-First

**What it is**: Machine-readable interface definitions stabilize boundaries between systems or teams.

**Start here when**:
- Multiple teams develop against the same API
- Interface stability is more important than any single implementation
- The interface is the product

**Combine with**: SDD (service intent), TDD (implementation verification), BDD (end-to-end workflows)

**Skip when**: You own both sides of the interface, the interface is still being designed, or the system is monolithic.

---

## Design-Doc-Driven

**What it is**: Written proposals explore problems, consider alternatives, and create organizational alignment.

**Start here when**:
- The problem space is ambiguous
- Multiple stakeholders need to agree before work begins
- Architectural decisions need to be recorded for posterity

**Combine with**: SDD (locks intent after exploration), BDD (validates behavior assumptions), TDD (implementation correctness)

**Skip when**: The problem is well-understood, the team is small and aligned, or the work is too small to justify a proposal.

---

# Worked Examples

## Example 1: "Build a notification system for our app"

**Step 1**: New feature → go to Step 2
**Step 2**: Audience is the team + product stakeholders → SDD + BDD
**Step 3**: Code will be AI-generated and regenerated → SDD Level 3
**Step 4**: Risks are building the wrong thing + losing intent → BDD + SDD confirmed
**Step 5**: **BDD + SDD (Level 3) + TDD**

Start by writing BDD scenarios with product to agree on notification behavior. Write the SDD specification with outcomes, constraints, and verification criteria. Generate code from the spec. Use TDD for complex logic (delivery scheduling, deduplication).

## Example 2: "Fix the race condition in the payment processor"

**Step 1**: Bug fix → Bug Fix Fast Path
**Fast Path**: Small isolated fix? No, it is a concurrency issue that may require structural changes.
→ **TDD + Spec-first**

Write tests that reproduce the race condition. Write a brief spec documenting the intended concurrency model. Fix the code with the tests as safety net. The spec prevents the fix from accidentally changing the payment flow design.

## Example 3: "Build a new microservice that three teams will consume"

**Step 1**: New system + API → Step 2 (with API fast path context)
**Step 2**: Audience is other teams + your team → Contract-first + SDD
**Step 3**: Code will be AI-generated and evolved → SDD Level 2
**Step 4**: Risks are integration failures + intent loss → Contract-first + SDD confirmed
**Step 5**: **Contract-first + SDD (Level 2) + TDD**

Define the OpenAPI contract first so consuming teams can begin. Write the SDD specification for the service's purpose, constraints, and business logic. Use TDD for implementation correctness.

## Example 4: "We need to rethink our authentication architecture"

**Step 1**: Exploratory → Exploration Fast Path
**Fast Path**: Need org buy-in? Yes. → Design-doc first.
**Step 2** (after exploration): Audience is the team + future maintainers → SDD
**Step 3**: Code will be regenerated as the approach evolves → SDD Level 3
**Step 4**: Risks are team misalignment + intent loss → Design-doc + SDD confirmed
**Step 5**: **Design-doc → SDD (Level 3) + Contract-first + TDD**

Write a design doc exploring auth approaches (OAuth, JWT, session-based). Get alignment. Write the SDD specification. Define API contracts for auth endpoints. Generate code from specs. Use TDD for token validation and session logic.

## Example 5: "Add input validation to the existing form handler"

**Step 1**: Small feature on existing code → closer to bug fix / refactor
**Fast Path**: Small, well-understood change → TDD is probably sufficient
**Step 5**: **TDD alone**

Write tests for valid and invalid inputs. Implement the validation. The work is small enough that SDD overhead is not justified.

---

# Final Rule

These approaches are layers at different altitudes, not competing philosophies. Start with the layer that addresses your dominant risk, then check whether additional layers are needed. The right answer is almost never "all of them" and almost never "just one."

Walk this flowchart with your actual work. If you arrive at a single layer, that is fine. If you arrive at three, that is also fine. The goal is to match the specification investment to the work, not to follow a methodology for its own sake.
