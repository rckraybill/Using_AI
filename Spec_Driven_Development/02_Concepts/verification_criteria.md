# Verification Criteria

## Concept

**Verification criteria** are observable conditions defined in a specification that prove an implementation is correct. They close the loop between specification intent and generated output by providing concrete, checkable definitions of success.

Verification criteria are not the same as tests, though they often inform tests. They exist at the specification level and define what must be true, independent of how the implementation achieves it.

## Verification vs. Testing

**Verification** answers: "Does the implementation satisfy the specification?"
**Testing** answers: "Does the code work correctly under various conditions?"

These overlap but are not identical:

- Verification criteria are written before implementation, as part of the specification
- Tests are written during or after implementation, informed by the code's structure
- Verification criteria are implementation-agnostic; they define outcomes
- Tests may depend on implementation details (internal state, mock boundaries, execution paths)

In practice, verification criteria often become the basis for acceptance tests, but they serve a broader purpose: they make the specification falsifiable. A specification without verification criteria is a wish list.

## How Verification Criteria Close The Loop

The spec-driven workflow has a gap between specification and implementation. Verification criteria bridge it:

1. **Specification** defines intent (what should be true)
2. **Generation** produces implementation (code that attempts to make it true)
3. **Verification** confirms correctness (checking that it is actually true)

Without step 3, regeneration is unsafe. You cannot replace code with regenerated code if you have no way to confirm the new code still works.

## What Good Verification Criteria Look Like

**Observable**: The condition can be checked by inspecting output, running a command, or performing a defined manual check. Not just "the system should be fast" but "response time under 200ms for the defined test scenario."

**Specific**: The condition identifies exactly what must be true. Not "errors are handled" but "invalid input returns a 400 status with a JSON error body containing a message field."

**Independent**: The condition does not depend on implementation internals. It describes observable behavior, not code structure.

**Complete**: The set of criteria covers all the specification's important requirements. Missing criteria are missing verification.

## Structure In A Specification

Verification criteria appear as part of the specification, typically as a dedicated section:

- **Functional criteria**: What behavior must be observable
- **Constraint criteria**: What performance, security, or compatibility requirements must be met
- **Boundary criteria**: What happens at edges (empty input, maximum load, invalid data)
- **Negative criteria**: What must not happen (no data leakage, no silent failures)

## Why This Matters

Verification criteria are what make specification-driven development rigorous rather than aspirational. Without them:
- "Done" is a narrative claim rather than an observable fact
- Regeneration is a gamble because there is no way to confirm the new code works
- Specifications remain wish lists that may or may not be reflected in code
- The human-AI boundary has no enforcement mechanism

With them:
- Specification changes can be verified after regeneration
- AI can self-check against criteria during generation
- Acceptance becomes a concrete gate rather than a subjective assessment
- Regressions are detectable

## Failure Modes

- **Aspirational criteria**: Conditions too vague to actually check ("the system should be reliable"). These provide no verification value.
- **Implementation-coupled criteria**: Conditions that specify how the code should be structured rather than what it should do. These break when implementation changes.
- **Incomplete coverage**: Criteria that cover the happy path but miss error cases, boundaries, and constraints. Gives false confidence.
- **Write-once criteria**: Criteria defined during initial specification but not updated when the specification evolves. Creates a stale verification baseline.

## Related Concepts

- **Acceptance criteria**: The lexicon term for the observable conditions
- **Spec as source**: The paradigm that makes verification criteria essential
- **Regeneration**: The practice that verification criteria make safe
- **Human-AI responsibility boundary**: Humans define criteria; AI satisfies them
