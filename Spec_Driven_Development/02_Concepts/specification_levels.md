# Specification Levels

## Concept

**Specification levels** describe three progressively rigorous ways to use specifications in development: spec-first, spec-anchored, and spec-as-source. Each level represents a different commitment to specification maintenance and a different relationship between the specification and the code.

Understanding these levels prevents the false binary of "we either do full spec-as-source or we don't use specs at all." Most teams and projects sit at different levels for different parts of their system, and that is appropriate.

## The Three Levels

### Level 1: Spec-First

The specification is written before implementation begins. After code is written, the specification may not be maintained.

**What it gives you**:
- Forces upfront thinking about requirements
- Creates a record of original intent
- Prevents "just start coding" anti-patterns

**What it does not give you**:
- Long-term intent preservation
- Protection against intent drift
- A reliable basis for regeneration

**When it is appropriate**:
- One-off features that will not be regenerated
- Exploratory work where the specification is disposable
- Small, well-understood changes

### Level 2: Spec-Anchored

The specification remains alive and evolves alongside the code. Significant changes are reflected back into the specification, but code may still be edited directly for minor changes.

**What it gives you**:
- Durable intent record
- A living document that reflects current understanding
- A reference for onboarding and knowledge transfer
- A basis for future AI-assisted changes

**What it does not give you**:
- Full regeneration capability (spec and code may diverge on details)
- Guarantee that code matches spec at all times

**When it is appropriate**:
- Long-lived systems where intent preservation matters
- Teams transitioning toward specification discipline
- Systems where full regeneration is not yet practical

### Level 3: Spec-As-Source

The specification is the maintained source artifact. Code is a generated build output that is regenerated from the specification when requirements change.

**What it gives you**:
- Complete intent preservation
- Full regeneration capability
- Elimination of accumulated technical debt from incremental patches
- The specification is always the single source of truth

**What it demands**:
- Specifications detailed enough to produce correct implementations
- Verification criteria that confirm generated output
- Discipline to never edit code directly
- Tooling or AI capable of reliable code generation from specs

**When it is appropriate**:
- AI-assisted development where generation is fast and reliable
- Systems where regeneration is cheaper than maintenance
- Configuration-heavy systems (infrastructure as code, CI/CD, schemas)
- Any context where the cost of maintaining code exceeds the cost of maintaining specifications

## The Progression Model

These levels form a progression, not a hierarchy of virtue. Moving up a level increases specification rigor and the guarantees you get, but also increases the demands on specification quality and maintenance discipline.

Most practitioners start at Level 1 and move toward Level 2 or Level 3 as their specifications and tooling mature. Forcing Level 3 on a team that does not yet write good specifications will fail.

The practical question is: **what level of specification rigor does this particular piece of work justify?**

## Why This Matters

Without the levels model, teams tend to treat specification-driven development as all-or-nothing. They either commit to full spec-as-source (and burn out on specification maintenance) or abandon specifications entirely (and lose intent preservation).

The levels model lets teams make calibrated choices: spec-first for throwaway work, spec-anchored for long-lived systems, spec-as-source where regeneration is practical and valuable.

## Failure Modes

- **Aspirational Level 3**: Declaring spec-as-source without the specification quality to support it. Leads to specifications that cannot actually regenerate correct code.
- **Stalled Level 1**: Writing initial specifications but never maintaining them. Creates stale documents that erode trust in specifications.
- **Level Confusion**: Treating a Level 1 specification as though it were Level 3 (regenerating from a stale spec). Produces code that does not reflect current reality.

## Related Concepts

- **Spec as source**: The full paradigm at Level 3
- **Intent drift**: The problem that Level 2 and Level 3 address
- **Regeneration**: The practice that Level 3 enables
- **Verification criteria**: Required at all levels but critical at Level 3
