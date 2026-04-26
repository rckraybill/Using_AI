# Spec As Source

## Concept

**Spec as source** is the paradigm where the specification is the maintained artifact and code is a generated build output. This inverts the traditional relationship where code is the source of truth and documentation is secondary.

In the traditional model, specifications inform initial implementation and then decay. In spec-as-source, the specification is what you version, review, debate, and evolve. Code is what gets produced from it, verified against it, and replaced when the specification changes.

## The Inversion

Traditional development:
- Code is the source of truth
- Documentation describes the code
- When they diverge, the code wins
- Specifications are written once, then forgotten

Spec-as-source development:
- The specification is the source of truth
- Code implements the specification
- When they diverge, the specification is updated and code is regenerated
- Specifications are the continuously maintained artifact

This inversion is analogous to the relationship between source code and compiled binaries. No one hand-edits binaries; they edit source code and recompile. In spec-as-source, no one hand-edits generated code; they edit specifications and regenerate.

## What It Demands From Specifications

Spec-as-source only works when specifications are detailed enough to produce correct implementations. This means specifications must include:

- **Outcomes**: What the system should accomplish
- **Scope boundaries**: What is included and excluded
- **Constraints**: Performance, security, compatibility, and other requirements
- **Prior decisions**: Architectural choices that must be respected
- **Task breakdown**: How the work decomposes into implementable units
- **Verification criteria**: Observable conditions that prove correctness

Vague specifications produce vague implementations. The discipline of spec-as-source forces specification quality upward because the specification must actually work as a generation input.

## What It Enables

- **Regeneration**: Code can be produced fresh from the specification, eliminating accumulated debt
- **Intent preservation**: The specification records why the system works the way it does
- **Safe evolution**: Changing requirements means editing the spec and regenerating, not patching code
- **Review clarity**: Reviewing a specification change is easier than reviewing a code diff
- **Onboarding**: New team members read the specification to understand intent, not just implementation
- **AI leverage**: AI code generation makes regeneration practical at a scale that was previously impractical

## Why This Matters

The economics of code have changed. When AI can generate thousands of lines of working code in seconds, the bottleneck shifts from writing code to specifying intent. The specification becomes the scarce, high-value artifact. Maintaining it carefully and treating code as disposable output aligns effort with value.

## Failure Modes

- **Under-specified sources**: Specifications too vague to produce correct code. Regeneration produces broken or wrong implementations.
- **Specification avoidance**: Editing code directly "just this once" until the specification and code diverge permanently.
- **Missing verification**: No way to confirm that regenerated code satisfies the specification. Leads to silent regressions.
- **Over-specification**: Specifying implementation details that should be left to the AI, making specifications brittle and hard to maintain.

## Related Concepts

- **Specification levels**: Spec-as-source is Level 3 in the progression model
- **Regeneration**: The practice that makes spec-as-source concrete
- **Code as artifact**: The perspective on code that spec-as-source requires
- **Intent preservation**: The primary benefit of maintaining specifications
- **Verification criteria**: The mechanism that makes regeneration safe
