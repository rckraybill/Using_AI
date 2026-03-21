# Normalize Before Specialize

## Concept

**Normalize before specialize** is the pattern of transforming heterogeneous inputs into a stable, common schema before mapping to specialized, project-specific formats.

This pattern appears across many domains and is fundamental to the two-schema model for knowledge extraction.

## The Pattern

```
Raw/heterogeneous → Normalized/common → Specialized/custom
```

### Stage 1: Normalize
Convert diverse inputs into a stable, common format
- Remove local variations
- Apply standard classifications
- Establish consistent structure

### Stage 2: Specialize
Map from normalized format to specialized destination
- Apply local requirements
- Optimize for specific use case
- Add domain-specific elements

## Cross-Domain Examples

### Data Pipelines
```
Raw CSV, JSON, logs → Normalized staging tables → Curated data warehouse
```

Why: Raw sources have different schemas, formats, quality. Staging normalizes before curated layer adds business logic.

### Compilers
```
Source code → Intermediate Representation (IR) → Machine code
```

Why: IR is language-agnostic and architecture-agnostic. Normalization (to IR) separates from specialization (to target architecture).

### API Integration
```
Multiple external APIs → Common data model → Application-specific format
```

Why: External APIs have different structures. Common model normalizes before app logic specializes.

### Library Cataloging
```
Various donated books → Standard classification (Dewey/LC) → Local shelf arrangement
```

Why: Books arrive in various conditions and organizations. Standard classification normalizes before local arrangement.

### Natural Language Processing
```
Raw text → Parse tree / semantic structure → Generated output
```

Why: Raw text is ambiguous. Parsing normalizes into structure before generation specializes for purpose.

### Knowledge Extraction (Our Domain)
```
Work folders (heterogeneous) → First-pass taxonomy → Custom documentation format
```

Why: Work folders contain mixed quality and types. First-pass taxonomy normalizes before custom format specializes.

## Why This Pattern Works

### 1. Separates Concerns
- Normalization handles diversity
- Specialization handles local requirements
- Each stage has one job

### 2. Enables Reuse
Normalized layer can feed many specialized destinations:
- Same staging tables → multiple data marts
- Same IR → multiple target architectures
- Same first-pass extraction → multiple doc formats

### 3. Simplifies Validation
Easier to validate normalized common schema than every possible specialized variant.

### 4. Reduces Coupling
Changes to source diversity don't affect specialization.
Changes to destination formats don't affect normalization.

### 5. Creates Inspection Points
Normalized layer is natural checkpoint for QA.

## In Knowledge Extraction

### Without Normalization (Direct Specialization)
```
Mixed investigation folders → Custom _Systems format
```

Problems:
- Schema pressure from custom format influences extraction
- No common vocabulary across extractions
- Hard to validate before final format
- Different extractors produce inconsistent results
- Coupling between source messiness and destination format

### With Normalization
```
Mixed folders → Common taxonomy (normalized) → Custom format (specialized)
```

Benefits:
- Extraction uses stable vocabulary
- Validation happens at normalized layer
- Multiple destination formats possible
- Consistent extraction across projects
- Decoupled: source diversity from destination requirements

## The Normalize Layer

What makes a good normalized layer:

### Stable
Changes infrequently. Provides durable foundation.

### General
Applicable across many projects, not tied to one specialized format.

### Closer to Source
Represents raw reality more than polished destination.

### Well-Defined
Clear categories, explicit semantics, documented structure.

### Inspectable
Easy to verify correctness before specialization.

## When to Skip Normalization

Normalization adds a stage. Sometimes direct mapping is better:

**Skip normalization when**:
- Inputs are already homogeneous
- Destination is simple
- Source and destination are well-aligned
- Stakes are low
- Only one destination format exists
- Speed matters more than quality

**Use normalization when**:
- Inputs are heterogeneous
- Destination is complex or opinionated
- Multiple destination formats possible
- Quality matters
- Validation is important
- Reuse across projects is valuable

## The ETL Analogy

ETL (Extract, Transform, Load) in data engineering is normalize-before-specialize:

**Extract** (raw): Get data from sources
**Transform** (normalize): Clean, type, standardize
**Load** (specialize): Write to curated warehouse with business rules

The transformation stage is the normalization. It creates stable intermediate that can feed multiple specialized loads.

## Common Mistakes

### Mistake 1: No Normalization
Going directly from messy sources to specialized formats.

Result: Schema pressure, inconsistency, coupling.

### Mistake 2: Premature Specialization
Adding destination-specific logic too early.

Result: Normalized layer becomes coupled to one format, losing reusability.

### Mistake 3: Over-Normalization
Making normalized layer too complex or abstract.

Result: Hard to work with, overhead outweighs benefits.

### Mistake 4: Skipping When Needed
Avoiding normalization stage when inputs truly are heterogeneous.

Result: Direct mapping fails, quality suffers.

## The Efficiency Question

"Isn't normalization slower? Why not go direct?"

Short answer: It **looks** slower locally but is often faster globally.

Local cost:
- Extra stage
- Intermediate artifacts
- More complexity

Global savings:
- Less rework from misclassification
- Easier validation catches errors earlier
- Reusable across destinations
- Cleaner specialized outputs
- Lower maintenance burden

For one-off simple tasks, direct is faster.
For complex, recurring, quality-sensitive work, normalize-before-specialize wins.

## Related Concepts

- **Two-schema model**: Implements normalize-before-specialize
- **Intermediate representation**: The normalized layer
- **First-pass taxonomy**: Our normalization schema for knowledge
- **Schema pressure**: What happens when specialization comes too early
- **Extract-then-map**: The operational pattern of normalize-before-specialize
