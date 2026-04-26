# Spec As Source Workflow

## Purpose

Use this when you want to practice spec-as-source development: treating the specification as the maintained artifact and code as a generated build output.

This is the practical step-by-step for the most rigorous level of specification-driven development. It draws on the concepts of spec as source, verification criteria, intent preservation, and the human-AI responsibility boundary.

---

## The Workflow

### Step 1: Problem Discussion

Before writing a specification, establish shared understanding of the problem.

**Activities**:
- Discuss the problem with stakeholders, teammates, or (in solo work) clarify it for yourself
- Identify the real outcomes needed, not just the first solution that comes to mind
- Surface constraints: performance, security, compatibility, organizational
- Identify what already exists that the new work must integrate with

**Output**: A clear problem statement and enough context to write a specification. This may be informal—notes, a conversation summary, or a rough outline.

### Step 2: Collaborative Spec Writing

Write the specification that will serve as the source of truth.

**The specification should include**:

1. **Outcomes**: What the system should accomplish, in terms of observable results
2. **Scope boundaries**: What is included and what is explicitly excluded
3. **Constraints**: Requirements that must be respected (performance, security, technology choices, compatibility)
4. **Prior decisions**: Architectural choices, patterns, or conventions that must be followed
5. **Task breakdown**: How the work decomposes into discrete, implementable units
6. **Verification criteria**: Observable conditions that define success for each unit and for the whole

**Writing approach**:
- Write for the AI as your audience: be specific where precision matters, leave room where the AI should apply its judgment
- Include enough context that the specification could be handed to a different AI session and produce the same result
- Reference existing code, patterns, or interfaces the implementation must respect
- State what you do not want as clearly as what you do want

### Step 3: AI Code Generation

Generate the implementation from the specification.

**How to prompt**:
- Provide the full specification as context
- Reference any existing code the generation must integrate with
- Be explicit about the scope: "implement section 3 of this specification" rather than "build the feature"
- Include verification criteria in the prompt so the AI can self-check

**What to expect**:
- The first generation may not be perfect—this is normal
- The AI may surface ambiguities or questions about the specification
- Use these questions to improve the specification, not just to patch the code

### Step 4: Verification

Confirm that the generated code satisfies the specification.

**Verification methods**:
- Run the verification criteria defined in the specification
- Execute automated tests if they exist
- Perform manual inspection for criteria that cannot be automated
- Check constraint satisfaction (performance, security, compatibility)

**If verification fails**:
- Determine whether the problem is in the specification or the generation
- If the specification is unclear or wrong, update the specification first, then regenerate
- If the specification is correct but the generation missed something, regenerate with clarified prompting
- Do not fix generated code directly—this begins the drift away from spec-as-source

### Step 5: Spec Evolution

When requirements change, the specification changes first.

**The edit cycle**:
1. Identify what needs to change in terms of outcomes, constraints, or scope
2. Update the specification to reflect the new requirements
3. Update verification criteria to cover the changed requirements
4. Regenerate the affected code from the updated specification
5. Verify the regenerated code against the updated criteria

**The discipline**: Never edit code to change behavior. Always go through the specification. Direct code edits are acceptable only for urgent hotfixes, and even those should be reflected back into the specification immediately.

---

## What The Spec File Looks Like

A practical specification file structure:

```
# [Feature/System Name] Specification

## Overview
What this system/feature does and why it exists.

## Outcomes
What must be true when this is complete.

## Scope
### Included
What this specification covers.
### Excluded
What this specification deliberately does not cover.

## Constraints
Performance, security, compatibility, technology, and other requirements.

## Prior Decisions
Architectural choices and conventions that must be respected.

## Task Breakdown
Discrete units of work, each with:
- Description
- Inputs and outputs
- Dependencies on other units
- Unit-specific verification criteria

## Verification Criteria
### Functional
Observable behavior that must be present.
### Constraints
Non-functional requirements that must be met.
### Boundary Conditions
What happens at edges and error cases.
### Negative Criteria
What must not happen.
```

---

## When To Touch Code vs. Going Through The Spec

**Always go through the spec for**:
- Behavior changes
- New features
- Scope changes
- Constraint changes
- Anything that changes what the system does or how it is expected to perform

**Acceptable direct code edits**:
- Urgent production hotfixes (but reflect back to spec immediately)
- Code formatting or style changes that do not affect behavior
- Dependency version updates that do not change behavior
- Build system or tooling changes unrelated to the specification

The guiding principle: if someone reading the specification would be surprised by the code change, it should have gone through the specification first.

---

## Control Artifacts

### Verification Checklist

Maintain a checklist that maps each verification criterion to its current status:
- Passing / Failing / Not Yet Checked
- Updated after each regeneration cycle
- Serves as the acceptance gate for each iteration

### Regeneration Log

Keep a brief log of regeneration events:
- Date, which specification sections were changed, what was regenerated
- Whether verification passed on the first regeneration or required iteration
- Any specification improvements that resulted from the regeneration cycle

This log is not bureaucratic overhead—it is your record of how the specification and code evolve together.

---

## Integration With Version Control

**Version the specification alongside the code**:
- Specification files live in the same repository
- Specification changes and code regeneration happen in the same commit or PR
- Specification diffs are the primary review artifact; code diffs confirm correct generation

**Branch strategy**:
- Specification changes can be proposed in branches just like code changes
- Review the specification change first, then review the generated code
- The specification diff tells reviewers what changed and why; the code diff confirms it was generated correctly

**Commit discipline**:
- Separate specification commits from generation commits when it aids clarity
- Or combine them when the specification change and regeneration are tightly coupled
- Always make it possible to trace a code change back to the specification change that caused it

---

## Final Rule

The specification is the artifact you maintain. The code is the artifact you generate. When in doubt, edit the spec and regenerate. That single discipline is what makes spec-as-source work.
