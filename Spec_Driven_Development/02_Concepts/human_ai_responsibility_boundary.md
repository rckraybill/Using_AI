# Human AI Responsibility Boundary

## Concept

**The human-AI responsibility boundary** is the line that divides what humans are responsible for from what AI is responsible for in specification-driven development. Humans own intent, constraints, and verification. AI owns implementation, consistency, and pattern application.

When this boundary is clear, both sides operate effectively. When it is ambiguous, the result is either AI making design decisions it should not make or humans micromanaging implementation details they should not need to specify.

## The Boundary Model

### Human Responsibilities

**Intent**: What the system should accomplish, expressed in terms of outcomes rather than implementation steps.

**Constraints**: What requirements, limitations, and boundaries must be respected. Performance targets, security requirements, compatibility needs, technology choices.

**Verification**: How to confirm that the implementation satisfies the specification. Observable conditions, test scenarios, acceptance criteria.

**Architectural decisions**: High-level structural choices that reflect business priorities, team capabilities, or organizational constraints that AI cannot infer.

**Scope boundaries**: What is deliberately included and excluded. What should not be changed, touched, or assumed.

### AI Responsibilities

**Implementation**: Translating specifications into working code, configuration, or other artifacts.

**Consistency**: Applying naming conventions, patterns, and style rules uniformly across generated output.

**Pattern application**: Using established patterns, libraries, and frameworks appropriately.

**Ambiguity surfacing**: Identifying and flagging parts of the specification that are unclear, contradictory, or incomplete.

## Where The Boundary Sits

The boundary is not fixed. It shifts based on:

- **Specification detail**: More detailed specifications push the boundary toward AI doing more mechanical work. Less detailed specifications require AI to make more judgment calls.
- **Trust level**: As AI capabilities improve and trust increases, more decisions can be delegated. Early in adoption, keep more decisions on the human side.
- **Consequence severity**: High-consequence decisions (security, data handling, architectural commitments) should stay with humans. Low-consequence decisions (variable names, internal code structure) can be delegated.
- **Reversibility**: Easily reversed decisions can be delegated more freely. Hard-to-reverse decisions warrant human ownership.

## What Happens When The Boundary Is Unclear

### AI Over-Reaches
The AI makes architectural decisions, changes scope, or introduces patterns not requested in the specification. This feels productive in the moment but creates implementations that diverge from intent.

Signs: generated code includes features not in the spec, uses unexpected libraries, or restructures existing code beyond what was asked.

### Human Under-Specifies
The human provides vague specifications that force the AI to guess at intent. The AI fills gaps with reasonable defaults that may not match what the human actually wanted.

Signs: specifications say "handle errors appropriately" or "make it performant" without defining what that means.

### Boundary Oscillation
The human alternates between over-specifying (dictating implementation details) and under-specifying (leaving intent ambiguous). The AI cannot find a consistent level of autonomy.

Signs: specifications mix high-level outcomes with low-level implementation instructions in unpredictable patterns.

## Why This Matters

The responsibility boundary determines the quality of the collaboration. A well-drawn boundary lets humans focus on the decisions that require human judgment and lets AI focus on the mechanical work it does well. A poorly drawn boundary creates friction, rework, and misaligned output.

## Failure Modes

- **Delegation without verification**: Giving AI implementation responsibility without defining verification criteria. The AI has no way to confirm its output is correct.
- **Micromanagement**: Specifying implementation details so precisely that the AI has no room to apply patterns or optimize. Turns spec-as-source into typing through an intermediary.
- **Assumed context**: Assuming the AI knows organizational norms, historical decisions, or unstated requirements. Everything the AI needs must be in the specification or provided as context.

## Related Concepts

- **Spec as source**: The paradigm that most clearly defines this boundary
- **Intent preservation**: Humans own intent; the boundary ensures this
- **Verification criteria**: The mechanism humans use to check AI's implementation work
- **Specification levels**: Higher levels demand clearer boundary definition
