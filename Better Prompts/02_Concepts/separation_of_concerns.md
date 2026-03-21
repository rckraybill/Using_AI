# Separation of Concerns

## Concept

**Separation of concerns** is the design principle of dividing a complex problem into distinct parts, each addressing a separate concern, so that each part can be understood and solved independently.

In knowledge extraction, separation of concerns means breaking extraction into stages that each address one question, rather than trying to do everything in one undifferentiated step.

## The Principle

Complex problems should be decomposed into:
- Distinct stages
- Each stage addresses one concern
- Stages have clean interfaces
- Each stage can be understood independently
- Changes to one stage don't ripple unnecessarily to others

## In Knowledge Extraction

### Without Separation of Concerns
One prompt tries to do everything:
```
Read investigation folders and update system documentation
```

This collapses multiple concerns:
- Understanding content (what's in the folder?)
- Assessing truth (how validated?)
- Determining reuse value (generalizable or one-off?)
- Determining ownership (which system?)
- Fitting into target format (where in docs?)
- Writing polished canonical documentation (final prose)

That's too many coupled decisions.

### With Separation of Concerns
Break into stages, each addressing one concern:

**Stage 1: Extraction**
- Concern: What knowledge items exist in source material?
- Output: List of discrete items

**Stage 2: Classification**
- Concern: What type of thing is each item?
- Output: Items with artifact_kind, evidence_status assigned

**Stage 3: Validation**
- Concern: Is the evidence sufficient? Are claims trustworthy?
- Output: Validated items with promotion decisions

**Stage 4: Ownership Assignment**
- Concern: Which system/domain owns each item canonically?
- Output: Items with primary_owner assigned

**Stage 5: Destination Mapping**
- Concern: Where in the doc structure does each validated item belong?
- Output: Items mapped to specific sections

**Stage 6: Integration**
- Concern: How should items be written into final docs?
- Output: Updated documentation

Each stage has one job. Each can be verified independently.

## Why Separation of Concerns Works

### 1. Reduced Cognitive Load
Simpler to answer one question at a time than six simultaneously.

### 2. Better Verification
Can check correctness of each stage independently.

Example:
- Verify extraction completeness (did we get all items?)
- Verify classification accuracy (are types correct?)
- Verify validation rigor (do evidence labels match reality?)

Without separation, hard to verify which part failed.

### 3. Clearer Failures
When something goes wrong, separation makes it easier to identify which stage failed.

Example: If wrong items end up in Tutorials, is the problem:
- Extraction? (didn't identify item type correctly)
- Classification? (mistyped one-off as reusable)
- Validation? (didn't check reusability claim)
- Mapping? (mapped correctly-typed item to wrong section)

With separated stages, can pinpoint the failure.

### 4. Modular Improvements
Can improve one stage without touching others.

Example: Improve classification taxonomy without changing extraction or integration stages.

### 5. Inspection Points
Natural checkpoints between stages for QA.

### 6. Prevents Skipping
Explicit stages make it harder to skip validation, jump to polished output, or collapse stages silently.

## The Anti-Pattern: Collapsed Concerns

When concerns are collapsed:
```
Input → [Black Box] → Polished Output
```

Problems:
- Can't inspect intermediate state
- Can't verify individual steps
- Hard to diagnose failures
- Easy to skip validation
- Quality depends on black box getting everything right simultaneously

This is **ungoverned mode mixing**: multiple concerns active without explicit boundaries.

## Classic Example from Software

In web applications, separation of concerns often means:
- **Model**: Data and business logic
- **View**: Presentation
- **Controller**: Request handling

Rather than mixing all three in one file.

Why? Because:
- Can change UI without touching business logic
- Can test business logic without UI
- Can swap data storage without changing presentation
- Each part has one responsibility

Same principle applies to knowledge extraction.

## In First-Pass Taxonomy

The four-dimension model is separation of concerns:

**Dimension 1: Artifact Kind**
- Concern: What type of knowledge is this?

**Dimension 2: Evidence Status**
- Concern: How trustworthy is it?

**Dimension 3: Scope and Ownership**
- Concern: Who owns it canonically?

**Dimension 4: Promotion Class**
- Concern: What should happen to it?

Four separate questions. Each addresses one concern.

Contrast with collapsed: "Should this be in the docs?" (conflates type, trust, ownership, and outcome).

## In Prompt Design

### Bad: Collapsed Concerns
```
Review these investigation folders and integrate findings into system documentation.
```

All concerns collapsed into one step.

### Better: Separated Concerns
```
Stage 1: Extract discrete items from folders
Stage 2: Classify each item (artifact_kind, evidence_status)
Stage 3: Validate promotion decisions
Stage 4: Map validated items to appropriate doc sections
Stage 5: Integrate, preserving provenance
```

Each stage addresses one concern.

## When to Separate vs. Collapse

### Separate When
- Problem is complex
- Truth matters
- Inputs are heterogeneous
- Multiple modes are active
- Quality needs verification
- Debugging will be needed

### Can Collapse When
- Problem is simple
- One clear concern dominates
- Inputs are homogeneous
- Stakes are low
- Speed is critical

But when in doubt, separate. Cost of separation is small. Cost of collapsed concerns gone wrong is large.

## The Compiler Analogy

Compilers separate concerns:
1. **Lexical analysis**: Convert characters to tokens
2. **Parsing**: Convert tokens to syntax tree
3. **Semantic analysis**: Check types and scopes
4. **Optimization**: Improve code
5. **Code generation**: Produce machine code

Each stage has one job. Clean interfaces between stages.

Why not one giant "compile" function? Because:
- Each stage is complex enough alone
- Separation enables verification at each stage
- Changes to optimization don't affect parsing
- Can swap backends without touching frontend

Same reasoning applies to knowledge extraction.

## Related Concepts

- **Two-schema model**: Separates semantic classification from representational placement
- **Extract-then-map**: Operational pattern implementing separation
- **Control plane vs. content plane**: Separates governance from output
- **Epistemic filtering**: Separates truth questions from structural questions
- **Intermediate representation**: The interface between separated stages
