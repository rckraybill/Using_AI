# Specification Layering

## Concept

**Specification layering** is the recognition that SDD, BDD, TDD, contract-first design, and design-doc-driven development operate at different altitudes and compose together rather than competing. Each approach specifies different aspects of a system, and a well-run project often uses several simultaneously.

The common mistake is treating these as mutually exclusive philosophies. They are not. They are layers of specification that address different concerns at different levels of abstraction.

## The Altitude Model

### Altitude 5: Organizational Alignment (Design-Doc-Driven)

**What it specifies**: Why this work exists, what problem it solves, what alternatives were considered, and what the team has agreed to build.

**Artifacts**: Design documents, RFCs, Architecture Decision Records (ADRs), technical proposals.

**Audience**: Stakeholders, team leads, future maintainers trying to understand the rationale.

**Strengths**: Captures context and reasoning that no other layer preserves. Creates organizational alignment before implementation begins.

### Altitude 4: Intent And Architecture (Spec-Driven Development)

**What it specifies**: What the system should accomplish, its constraints, scope boundaries, and verification criteria. The durable intent record.

**Artifacts**: Specifications, requirement documents, system descriptions with verification criteria.

**Audience**: Developers (human and AI) who need to implement or regenerate the system.

**Strengths**: Preserves intent across implementation cycles. Enables regeneration. Makes the human-AI responsibility boundary explicit.

### Altitude 3: Stakeholder Behavior (Behavior-Driven Development)

**What it specifies**: How the system behaves from the user's perspective, expressed in structured scenarios.

**Artifacts**: Feature files, Given/When/Then scenarios, executable specifications.

**Audience**: Product owners, QA, developers. The shared language between business and engineering.

**Strengths**: Forces agreement on behavior before implementation. Creates living documentation that is both human-readable and executable.

### Altitude 2: Interface Boundaries (Contract-First Design)

**What it specifies**: The exact shape of interfaces between systems or services. Request and response schemas, error formats, authentication flows.

**Artifacts**: OpenAPI specs, Protocol Buffers, GraphQL schemas, JSON Schema definitions.

**Audience**: Teams that consume or provide the interface. Often multiple teams working in parallel.

**Strengths**: Enables parallel development. Provides machine-readable interface definitions. Catches integration problems before runtime.

### Altitude 1: Implementation Correctness (Test-Driven Development)

**What it specifies**: The correct behavior of individual units of code, expressed as executable assertions.

**Artifacts**: Unit tests, property tests, integration tests written before implementation.

**Audience**: Developers working on the code. The tests serve as both specification and verification.

**Strengths**: Catches implementation bugs immediately. Drives clean interfaces through test-first design. Provides a safety net for refactoring.

## How They Compose

A well-specified system might use all five layers:

1. A **design document** explains why the feature exists and what approach was chosen
2. A **specification** defines the system's outcomes, constraints, and verification criteria
3. **BDD scenarios** describe the user-visible behavior in stakeholder-readable format
4. **API contracts** define the interface boundaries between services
5. **TDD tests** verify the correctness of individual implementation units

Each layer addresses what the others do not. Design docs capture rationale. Specs capture intent. BDD captures behavior. Contracts capture interfaces. TDD captures correctness.

## Why Layers, Not Choices

The question "should we use TDD or BDD or SDD?" is usually the wrong question. The right question is "which layers of specification does this work need?"

- A small internal utility might need only TDD (Altitude 1)
- A user-facing feature might need BDD + TDD (Altitudes 3 + 1)
- A multi-team API might need contract-first + TDD (Altitudes 2 + 1)
- An AI-generated system might need SDD + TDD (Altitudes 4 + 1)
- A major initiative might need all five layers

The expense of each layer should be proportional to the risk it mitigates.

## Why This Matters

Without the layering model, teams waste time debating which specification approach is "best" in the abstract. With it, they can make calibrated decisions about which layers a specific piece of work needs, and they can adopt spec-driven development without abandoning the testing and contract practices they already have.

## Failure Modes

- **Layer conflation**: Trying to make one specification layer do everything. BDD scenarios that include implementation details. TDD tests that try to capture business requirements.
- **Layer gaps**: Having contracts and tests but no intent specification. The system works correctly at each interface but no one can explain the overall design rationale.
- **Layer overhead**: Using all five layers for every piece of work regardless of scale. The cost of specification must be proportional to the value it provides.

## Related Concepts

- **Specification levels**: How SDD rigor varies within the SDD layer itself
- **Verification criteria**: The mechanism that connects the SDD layer to implementation
- **Human-AI responsibility boundary**: SDD specifically addresses this; other layers do not
