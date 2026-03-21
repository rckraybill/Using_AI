# Two-Schema Model

## Concept

The **two-schema model** is the practice of using two distinct classification layers when extracting knowledge from heterogeneous source material:

1. **Schema 1**: Common extraction taxonomy (semantic classification)
2. **Schema 2**: Custom destination format (representational placement)

## The Core Principle

A custom target format should usually be the **second schema**, not the first schema.

The first schema should be a more general, stable classification layer that answers:
- What kind of thing is this?
- How trustworthy is it?
- Who owns it?
- What should happen to it?

Only after those questions are answered should material be mapped into custom destinations.

## Why Two Schemas

### Problem: Direct Mapping
Going directly from heterogeneous source material to a custom destination format causes:
- Premature canonicalization
- Schema pressure distorting extraction
- Weak findings promoted to fill empty slots
- Loss of semantic clarity before placement decisions

### Solution: Intermediate Layer
The common extraction taxonomy sits between raw source and final format:

```
Raw folders → Common taxonomy → Custom documentation format
```

This creates:
- **First pass**: Semantic identity (what IS this?)
- **Second pass**: Representational fit (where should it GO?)

## Schema 1: Common Extraction Taxonomy

Purpose: Generic classification across many projects

Answers:
- Artifact kind: what type of knowledge item?
- Evidence status: how validated?
- Scope and ownership: who owns canonically?
- Promotion class: what should happen to it?

Characteristics:
- Relatively stable
- Reusable across projects
- Closer to raw source material
- Not project-specific

Example categories:
- architecture_fact, flow, query_or_script, reusable_workflow, empirical_result, decision, pattern, cross_cutting_concern, deep_reference, case_note

## Schema 2: Custom Destination Format

Purpose: Project-specific representation

Answers:
- Where in this specific information architecture should the item live?
- How should it be represented here?
- What level of detail is appropriate?

Characteristics:
- Local and project-specific
- Optimized for use case
- Opinionated about structure

Examples:
- `_Systems` format (Overview/Flows/Toolkit/Tutorials/Lenses/Cross-Cutting/Reference)
- Diataxis (Tutorial/How-To/Explanation/Reference)
- Wiki navigation trees
- ADR systems

## Why This Separation Works

### 1. Source Material is Closer to Schema 1
Raw artifacts naturally arrive with semantic type (this is a script, this is an empirical result) rather than pre-shaped for destination format.

### 2. Schema 1 Reduces Project Bias
Custom formats encode local assumptions. Common taxonomies ask "do I have a reusable workflow?" not "how do I fill the Tutorials section?"

### 3. Schema 1 Travels Across Systems
The extraction process becomes transferable. Same taxonomy works for Analytics_API, Collector, or any other system.

### 4. Prevents Schema Pressure
By classifying semantically first, you break the pressure to fit content into destination slots before validation.

## The Theory

### Type Before Placement
Like programming (determine value type before operating), library science (classify before shelving), or data engineering (parse and type before loading).

The first-pass taxonomy is effectively a **typing system for knowledge artifacts**.

### Separation of Concerns
Without two schemas, one step tries to do too much:
- Understand content
- Assess truth
- Determine reuse value
- Determine ownership
- Fit into target format
- Write polished docs

Two schemas separate these into stages:
- Schema 1: Classify what the thing is, how trustworthy
- Schema 2: Decide where it belongs

### Intermediate Representation
Borrowed from compilers and data pipelines:
- Compilers: source code → IR → machine code
- Data: raw → normalized → curated
- Knowledge: raw folders → typed items → custom docs

The common taxonomy is the normalized intermediate layer.

## Mapping Between Schemas

Common taxonomy classification → custom format destination:

Example mappings to `_Systems` format:
- `architecture_fact` → `01_Overview.md`
- `flow_or_lifecycle` → `02_Flows.md`
- `query_or_script` → `03_Toolkit.md`
- `reusable_workflow` + `code_validated` → `04_Tutorials.md`
- `pattern_or_smell` → `05_Lenses.md`
- `cross_cutting_concern` → `06_Cross_Cutting.md`
- `deep_reference` → `Reference/` folder

But the taxonomy itself remains independent. That independence is what makes it reusable.

## Common Failure Prevented

The two-schema model mainly prevents:

> Confusing representational fit with epistemic legitimacy

Just because something CAN be placed into a destination section doesn't mean it BELONGS there.

AI is very good at producing plausible placement and polished prose. But plausibility of placement ≠ legitimacy of promotion.

The first schema interrupts this by forcing: "What kind of thing is this really? Is it validated enough? Is it reusable enough?"

Only then does placement happen.

## Relationship to Other Concepts

- **First-pass taxonomy**: The specific implementation of Schema 1
- **Destination taxonomy**: The implementation of Schema 2
- **Schema pressure**: What happens when Schema 2 influences extraction too early
- **Intermediate representation**: The broader computing pattern this exemplifies
- **Extract-then-map**: The sequencing principle that follows from two schemas

## When to Use

Use the two-schema model when:
- Source material is heterogeneous
- Truth matters (documentation will guide operational systems)
- Custom destination format is strong and opinionated
- Risk of overpromotion is significant

Can skip the two-schema model when:
- Source material is already clean and typed
- Direct mapping is safe
- Stakes are low
- Destination format is simple

## Final Principle

Schema 1 is about semantic identity.
Schema 2 is about representational fit.

Identity should come first.
