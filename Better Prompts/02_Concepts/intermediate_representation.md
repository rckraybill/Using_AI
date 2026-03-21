# Intermediate Representation

## Concept

An **intermediate representation** is a stable, normalized layer that sits between raw input and final output, allowing complex transformations to be broken into manageable stages.

In knowledge extraction, the intermediate representation is the first-pass taxonomized extraction: classified, typed, validated items that haven't yet been mapped into final documentation structure.

## The Pattern

The intermediate representation pattern appears across many domains:

### Compilers
- Source code → **Intermediate Representation (IR)** → Machine code
- IR allows optimizations and transformations without coupling source language to target architecture

### Data Pipelines
- Raw data → **Normalized/staged tables** → Curated data warehouse
- Staging allows validation, typing, and cleaning before final schema

### Natural Language Processing
- Raw text → **Parse trees/semantic representations** → Generated output
- Intermediate structure allows reasoning before final rendering

### Knowledge Extraction
- Raw work folders → **Typed extracted items** → Custom documentation format
- First-pass taxonomy allows validation and truth filtering before placement

## Why Intermediate Representations Work

### 1. Separation of Concerns
Breaking transformation into stages allows each stage to focus on one question:
- Stage 1 (to IR): What is this? How trustworthy? Who owns it?
- Stage 2 (from IR): Where does it belong? How should it be represented?

Collapsing these into one step creates cognitive overload and drift.

### 2. Reusability
IR can be general and stable even when inputs and outputs vary.

One first-pass taxonomy can feed many destination formats:
- Same extraction → `_Systems` format
- Same extraction → Diataxis
- Same extraction → Wiki

### 3. Inspection and QA
IR creates a natural checkpoint. You can:
- Inspect what was extracted before integration
- Validate items at IR stage
- Reject weak items before they pollute destination
- Review and correct before final placement

Without IR, there's no good place to insert quality gates.

### 4. Prevents Early Binding
Going directly to final format is **early binding**: decisions about placement happen before classification is complete.

IR is **late binding**: classification happens first, placement decisions defer until after typing and validation.

Late binding is safer when inputs are heterogeneous.

## The Knowledge Extraction IR

In AI-assisted knowledge work, the intermediate representation consists of:

**Extracted items with metadata:**
- `item_id`: Unique identifier
- `artifact_kind`: Semantic type (fact, flow, query, pattern, etc.)
- `statement`: What the item actually claims
- `evidence_status`: Trust level (code_validated, inferred, hypothesis, etc.)
- `primary_owner`: Canonical system/domain
- `promotion_class`: What should happen (promote_to_core, reference, archive, reject)
- `source_files`: Provenance
- `recommended_destination`: Preliminary placement (can change)

This structure is more raw than final docs but more structured than source folders.

## IR Prevents Schema Pressure

Without IR, destination format influences extraction directly:

```
Raw folders → Custom docs
      ↓
  Schema pressure: Format demands filling empty slots
```

With IR, destination format is decoupled from extraction:

```
Raw folders → Typed items (IR) → Custom docs
                 ↓
           Validates first, places second
```

The IR absorbs and contains heterogeneity. Only validated, well-classified items flow downstream.

## IR as Anti-Hallucination

AI tends toward:
- Polished output
- Completed schemas
- Confident prose

IR constrains this tendency by forcing narrow questions first:
- What is the artifact type? (Limited menu of options)
- What evidence supports it? (Explicit labels)
- Is it promotable? (Yes/no with criteria)

These narrow questions are harder to hallucinate through than "produce final documentation."

## IR Enables Batch Processing

With IR, you can:
1. Extract from many folders → accumulate in IR
2. Batch-validate all architecture_facts together
3. Batch-adjudicate cross-system items
4. Route validated items to owners
5. Integrate per-system with consolidated IR items

Without IR, each folder must be fully processed end-to-end, making consolidation harder.

## IR Preserves Provenance

The IR captures:
- Where each item came from
- What stage it's in
- Why decisions were made

This traceability is lost if source material goes straight to polished docs.

## When IR Overhead is Worth It

Use IR when:
- Source material is heterogeneous
- Multiple modes are active (extraction + validation + routing + integration)
- Truth matters
- Risk of overpromotion is significant
- Multiple destination formats might be needed
- Batch processing across folders is desired

Skip IR when:
- Source material is clean and homogeneous
- Destination is simple
- One-to-one mapping is obvious
- Stakes are low

## The Deeper Principle

Intermediate representations work because they:
- **Normalize** diversity into stable structure
- **Defer** final decisions until classification is complete
- **Enable** quality gates and inspection
- **Preserve** information that direct transformation would lose

In short: normalize before specialize.

## Related Concepts

- **Two-schema model**: IR is Schema 1 in the two-schema pattern
- **First-pass taxonomy**: The specific structure of the IR for knowledge work
- **Extract-then-map**: The sequencing that IR enables
- **Separation of concerns**: The design principle IR exemplifies
- **Late binding**: The evaluation strategy IR follows
