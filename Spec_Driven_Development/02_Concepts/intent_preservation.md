# Intent Preservation

## Concept

**Intent preservation** is the practice of maintaining a durable record of why a system was built the way it was, across code changes, team turnover, and generation cycles.

Code captures what a system does. It does not reliably capture why it does it that way, what alternatives were considered, or what constraints drove the design. Specifications serve as durable intent records that survive implementation changes.

## The Problem: Why Code Alone Loses Intent

Code is optimized for machine execution, not human understanding. Even well-written code with comments loses intent over time because:

- **Comments rot**: They are not checked by compilers and drift from the code they describe
- **Commit messages are local**: They explain individual changes but not the cumulative design rationale
- **Refactoring obscures history**: Clean code after refactoring may bear no resemblance to the original structure, making git blame useless
- **Accumulated patches**: A series of reasonable local changes can transform a system until its original purpose is unrecognizable
- **Team turnover**: When the people who made decisions leave, only the code remains, and the code does not explain itself

## How Specifications Preserve Intent

A maintained specification preserves intent by recording:

- **Outcomes**: What the system is supposed to accomplish, in human terms
- **Constraints**: Why certain approaches were required or forbidden
- **Decisions**: What was chosen and what was rejected, with reasoning
- **Scope boundaries**: What is deliberately excluded and why
- **Verification criteria**: How success is defined, independent of implementation

When requirements change, the specification change is a record of intent evolution. The diff between specification versions tells a story that code diffs cannot: not just what changed, but why.

## Intent Across Generation Cycles

In AI-assisted development, intent preservation becomes critical because:

- Code may be regenerated from scratch, losing all accumulated code-level context
- AI does not remember previous generation sessions unless given explicit context
- Each regeneration cycle is a fresh start that depends entirely on the specification

The specification is the thread of continuity. Without it, each generation cycle starts from zero understanding.

## The Cost Of Lost Intent

When intent is lost:
- Teams cannot distinguish deliberate design decisions from accidental artifacts
- Refactoring becomes dangerous because no one knows what behavior is load-bearing
- New requirements are implemented without understanding existing constraints
- The same design debates are repeated because previous decisions were not recorded
- AI-assisted changes introduce regressions because the AI does not know what matters

## Why This Matters

Intent preservation is the primary long-term benefit of specification-driven development. The immediate benefit is structured generation. The lasting benefit is that six months later, you can still answer "why does it work this way?" by reading the specification.

## Failure Modes

- **Specification as formality**: Writing specifications that describe what the code does rather than why it exists. These are just redundant documentation.
- **Decision amnesia**: Recording outcomes but not the reasoning or alternatives considered. Loses the most valuable part of intent.
- **Specification neglect**: Maintaining the specification through initial development but abandoning it during maintenance. Creates a false record of stale intent.

## Related Concepts

- **Intent drift**: The problem that intent preservation solves
- **Spec as source**: The paradigm that maximizes intent preservation
- **Verification criteria**: The mechanism for confirming that intent is correctly implemented
- **Human-AI responsibility boundary**: Humans own intent; AI owns implementation
