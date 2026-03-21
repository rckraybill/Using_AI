# Type Before Placement

## Concept

**Type before placement** is the principle that you should determine the semantic type of a knowledge artifact before deciding where to place it in a documentation structure.

This principle appears across many domains and is fundamental to reliable classification systems.

## The Principle

Determine **what it IS** before deciding **where it GOES**.

## Cross-Domain Examples

### Programming
```
Determine value type → Choose operation
```

Don't operate on a value until you know if it's a string, integer, object, etc.

### Library Science
```
Classify book genre/subject → Assign shelf location
```

Don't shelve until you know what kind of book it is.

### Data Engineering
```
Parse and type fields → Load into schema
```

Don't load into curated tables until you know field types.

### Medical Triage
```
Assess patient condition → Route to specialist
```

Don't route until you know severity and type of condition.

### Package Sorting
```
Scan and categorize package → Route to destination
```

Don't route until you know size, weight, destination zone.

### Knowledge Extraction
```
Classify artifact kind and evidence → Map to documentation section
```

Don't place in docs until you know what type of knowledge it is and how validated.

## Why Type Before Placement

### 1. Correct Classification
Type determines which placement options are appropriate.

Example: A `hypothesis_only` item should never be placed in canonical docs, regardless of which section seems to fit.

### 2. Avoids Schema Pressure
If placement comes first, destination schema creates demand that distorts typing.

Example: "We need Tutorial content" → label something as `reusable_workflow` even if it's actually `case_note`.

### 3. Enables Validation
Can validate type before committing to placement.

Example: Verify that `code_validated` claim actually has code evidence before placing in Overview.

### 4. Preserves Semantic Clarity
Type is the durable classification. Placement is context-dependent.

Example: A `query_or_script` remains that regardless of whether current docs have a Toolkit section.

### 5. Supports Multiple Destinations
Once typed, same item can be routed to different formats.

Example: `reusable_workflow` + `code_validated` can go to Tutorials in _Systems format, or How-To in Diataxis, or Runbook in ops docs.

## In Knowledge Extraction

### Type Dimensions
Before placement, determine:
1. **Artifact kind**: What type of knowledge? (fact, flow, query, pattern, etc.)
2. **Evidence status**: How trustworthy? (code_validated, inferred, hypothesis, etc.)
3. **Reusability**: Generalizable or one-off?
4. **Ownership**: Who should own canonically?

### Then Placement
After typing:
5. **Destination section**: Where does it belong in the doc structure?

## Example: Debugging Investigation

### Wrong Order (Placement Before Type)
1. "This goes in Tutorials" (placement decision)
2. Shaped to fit Tutorials format
3. One-off procedure becomes "reusable tutorial"

### Right Order (Type Before Placement)
1. What is it? → `debugging_method`
2. How validated? → `empirically_validated` (worked this once)
3. Reusable? → No, too specific to this data corruption case
4. Type determined: `case_note`, not `reusable_workflow`
5. Placement: Archive with reference, not Tutorials

## The Programming Analogy

In strongly-typed languages:

```python
# Type before operation
def process(value: int) -> int:
    return value * 2  # Safe because type is known
```

Without type:
```python
# Operation before type
def process(value):
    return value * 2  # May fail if value is string
```

Type systems exist because determining type before operation prevents errors.

Knowledge extraction benefits from the same principle.

## Type Misclassification

What happens when type is determined incorrectly:

### Mistyped as More Validated
- Hypothesis typed as `code_validated`
- Gets promoted to canonical docs
- Becomes false truth

### Mistyped as More Reusable
- One-off typed as `reusable_workflow`
- Gets promoted to Tutorials
- Doesn't actually generalize

### Mistyped as Less Validated
- Code-validated fact typed as `hypothesis_only`
- Gets rejected
- Useful truth lost

### Mistyped to Fit Schema
- Case note forced into `pattern` to fill Lenses section
- Schema pressure distorted typing
- Canonical docs degraded

## Enforcement Mechanisms

### 1. Explicit Type Fields
First-pass taxonomy requires:
- `artifact_kind`: explicit type
- `evidence_status`: explicit trust level
- `promotion_class`: explicit outcome

These must be assigned before `recommended_destination`.

### 2. Type-Based Routing Rules
```
IF artifact_kind = "hypothesis_only"
THEN promotion_class = "reject"
THEN destination = "none" (doesn't matter, won't be promoted)
```

Type constrains placement options.

### 3. Validation Checkpoints
After typing, before placement:
- Does evidence support the assigned type?
- Is reusability claim justified?
- Does ownership make sense?

### 4. Staged Processing
- Stage 1: Extract and type
- Stage 2: Validate types
- Stage 3: Map to destinations

Stages enforce type-before-placement.

## When Type Changes

Sometimes initial typing is wrong. Better to:
1. Retype correctly
2. Then remap to appropriate destination

Than to:
1. Keep wrong type
2. Force into wrong destination

Typing is hypothesis that should be verified.

## The Deeper Pattern

Type-before-placement is instance of **classify before commit**:
- Understand before acting
- Categorize before placing
- Validate before integrating
- Think before doing

Rushing to placement without typing is acting before understanding.

## Related Concepts

- **Semantic identity vs. representational fit**: Type is identity, placement is fit
- **First-pass taxonomy**: The typing system for knowledge artifacts
- **Schema pressure**: What happens when placement pressures typing
- **Extract-then-map**: The operational pattern that enforces type-before-placement
- **Two-schema model**: Type in Schema 1, placement in Schema 2
