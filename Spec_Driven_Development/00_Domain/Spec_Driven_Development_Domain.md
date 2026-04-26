# Spec Driven Development Domain

## What This Domain Is About

Spec Driven Development is a body of knowledge about using specifications as the primary artifact in software development, particularly in AI-assisted workflows.

It addresses three core problems:

1. **Intent Loss**: Code evolves through accumulated changes until no one can reconstruct why it was built the way it was
2. **Regeneration Fragility**: AI-generated code cannot be reliably reproduced or updated without the context that produced it
3. **Verification Gaps**: There is no clear way to confirm that what was built matches what was intended

This domain exists because AI code generation has fundamentally changed the economics of writing code versus writing specifications. When code can be generated in seconds, the specification becomes the more valuable and durable artifact.

---

## Why This Domain Exists

AI tools can generate working code from well-written specifications, but the effectiveness of this workflow depends on how specifications are written, maintained, and verified.

Without disciplined specification practices:
- generated code drifts from original intent with each iteration
- specifications rot into stale documents that no one trusts
- verification becomes ad hoc and inconsistent
- the boundary between human decisions and AI implementation blurs
- teams default to editing code directly, losing the advantages of generation

This domain provides reusable models, workflows, and vocabulary for making specification-driven development reliable.

---

## Major Themes

### Theme 1: Specification As Source Of Truth

The central paradigm shift: treat the specification as the maintained source artifact and code as a generated build output.

This inverts the traditional relationship where code is the source of truth and documentation is secondary. In a spec-as-source workflow:
- specifications are versioned and maintained
- code is regenerated from specifications
- edits go through the specification, not directly to code
- the specification is what you review, debate, and evolve

The core habit: **edit the spec, not the code**.

### Theme 2: Human-AI Responsibility Shift

Specification-driven development redraws the line between human and machine work.

Humans are responsible for:
- defining intent and outcomes
- setting constraints and boundaries
- establishing verification criteria
- making architectural and design decisions

AI is responsible for:
- translating specifications into working implementations
- maintaining consistency across generated outputs
- applying patterns and conventions systematically
- surfacing ambiguities in specifications

The core habit: **specify what and why; delegate how**.

### Theme 3: Verification-Driven Workflow

Specifications are only useful if you can verify that implementations satisfy them.

Every specification should include observable conditions that define success. These verification criteria close the loop between intent and output:
- they make "done" concrete rather than narrative
- they enable automated checking where possible
- they provide the acceptance gate for generated code
- they make regeneration safe by defining what must still hold

The core habit: **define how you will know it works before generating code**.

### Theme 4: The Layering Of Approaches

Spec-driven development does not replace TDD, BDD, contract-first design, or design-doc-driven development. These approaches operate at different altitudes and compose together.

- **SDD** operates at the intent and architecture level
- **BDD** operates at the stakeholder behavior level
- **TDD** operates at the implementation correctness level
- **Contract-first** operates at the interface boundary level
- **Design-doc-driven** operates at the organizational alignment level

The core habit: **choose the right specification approach for the altitude of the problem**.

---

## How The Four Layers Relate

This domain's knowledge is organized into four layers:

### 00_Domain (Orientation)
Broad conceptual maps.
Read this first to understand what the domain is and how to navigate it.

### 01_Flows (Applied Synthesis)
Practical guides that stitch multiple concepts together for real work.
These show **how to proceed** through different kinds of specification-driven tasks.

Read flows when you need to:
- decide which specification approach fits your situation
- walk through the spec-as-source workflow step by step
- learn how to write specifications that AI can execute from

Flows are contextual synthesis documents that bring concepts into applied settings.

### 02_Concepts (Reusable Ideas)
Atomic conceptual building blocks.
Each concept is one main idea, distinction, model, or framework.

Read concepts when you need to:
- understand what a specific idea means in general
- see how specification levels differ
- learn how intent preservation or verification criteria work

Concepts are atomic so they can be recombined in different flows.

### 03_Lexicon (Vocabulary)
Short, precise definitions.
Each entry is 1-2 paragraphs.

Read the lexicon when you need to:
- clarify what a specific term means
- distinguish between nearby ideas like spec-first and spec-anchored

If a term needs multiple sections and extensive examples, it belongs in a concept document instead.

---

## Habits This Domain Is Intended To Teach

### Habit 1: Write The Spec Before Generating Code
Even a rough specification beats generating code from a conversation. The act of writing a specification forces clarity about intent, scope, and success criteria before implementation begins.

### Habit 2: Edit The Spec, Not The Code
When requirements change, update the specification and regenerate. Direct code edits bypass the specification and begin the drift toward intent loss.

### Habit 3: Define Verification Criteria Before Generation
Write observable conditions that define success as part of the specification. This prevents "it compiles and looks right" from becoming the acceptance standard.

### Habit 4: Choose The Right Specification Altitude
Not every problem needs spec-as-source rigor. Match the specification approach to the problem: use TDD for algorithmic correctness, BDD for stakeholder workflows, contract-first for API boundaries, and SDD for intent preservation at the architectural level.

### Habit 5: Keep Specifications Alive
A specification that is not maintained after initial implementation is just a design document. Spec-anchored and spec-as-source workflows require ongoing specification maintenance as the system evolves.

### Habit 6: Make The Human-AI Boundary Explicit
Be clear about which decisions are human responsibilities and which are delegated to AI. When the boundary is ambiguous, both sides make assumptions that lead to misaligned output.

---

## Navigation Guide

### If You Have A Piece Of Work And Need To Pick Your Approach
Read: `01_Flows/Specification_Approach_Flowchart.md`

### If You Need Detailed Guidance On When Each Approach Wins
Read: `01_Flows/Choosing_A_Specification_Approach.md`

### If You Want To Practice Spec-As-Source Development
Read: `01_Flows/Spec_As_Source_Workflow.md`

### If You Need To Write Better Specifications
Read: `01_Flows/Writing_Effective_Specifications.md`

### If You Want To Understand The Three Levels Of SDD
Read: `02_Concepts/specification_levels.md`

### If You Want To Understand Why Spec-As-Source Matters
Read: `02_Concepts/spec_as_source.md`

### If You Need To Understand A Specific Reusable Concept
Check: `02_Concepts/` for atomic models and frameworks

### If You Need A Quick Definition
Check: `03_Lexicon/` for short, precise term definitions

---

## When To Use This Domain

Use Spec Driven Development knowledge when:
- you are generating code with AI and want the output to be reproducible
- you need to preserve intent across multiple generation cycles
- you are working on a system where requirements evolve and code must follow
- you want to make verification explicit rather than ad hoc
- you are deciding between SDD, TDD, BDD, or contract-first for a project
- you keep finding that generated code drifts from what you actually wanted

---

## What This Domain Is Not

This is not:
- a replacement for TDD, BDD, or other established development practices
- a formal methodology with prescribed ceremonies
- only applicable to AI-assisted development (though that is where it shines)
- a claim that code does not matter

This is:
- a practical framework for making specifications the durable center of development
- a set of reusable patterns for AI-assisted code generation workflows
- a collection of habits that prevent intent loss and verification gaps
- a starting point that composes with other development approaches

---

## Final Principle

If this entire domain compresses to one principle, it is this:

> When code can be generated faster than it can be understood, the specification becomes the most valuable artifact. Maintain the spec; regenerate the code.

That principle reorders priorities for a world where AI writes most of the implementation.
