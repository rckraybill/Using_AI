# Extract-Then-Map

## Concept

**Extract-then-map** is the sequencing principle that extraction and semantic classification should happen before destination mapping.

The pattern: **extract items → classify semantically → validate → then map to destination**.

Do not map directly from source to destination without an intermediate classification layer.

## The Sequence

### Stage 1: Extract
Pull discrete items from source material:
- Read folders, notes, investigations
- Identify knowledge-bearing units
- Extract as distinct items, not whole documents

Output: List of extracted items

### Stage 2: Classify
Apply semantic classification (first-pass taxonomy):
- What kind of thing is this? (artifact kind)
- How trustworthy? (evidence status)
- Who owns it? (primary owner)
- What should happen to it? (promotion class)

Output: Typed, labeled items

### Stage 3: Validate
Truth adjudication:
- Verify evidence status
- Check for conflicts with existing docs
- Apply promotion policy
- Accept or reject each item

Output: Validated items with promotion decisions

### Stage 4: Map
Destination placement:
- Map validated items to appropriate doc sections
- Respect semantic fit
- Apply one-home rule
- Preserve provenance

Output: Items placed in final documentation structure

## Why This Sequence

### Anti-Pattern: Direct Mapping
```
Source material → Final docs
```

Problems:
- Schema pressure distorts extraction
- No intermediate validation checkpoint
- Weak and strong material intermixed
- Hard to apply promotion policy
- Provenance easily lost

### Correct Pattern: Extract-Then-Map
```
Source → Extract items → Classify → Validate → Map to docs
```

Benefits:
- Classification happens before placement pressure
- Validation checkpoint exists
- Promotion policy can be applied systematically
- Provenance preserved through pipeline
- Quality gates enforceable

## The Deferral Principle

Extract-then-map is fundamentally about **deferring placement decisions** until semantic identity is clear.

Early binding (decide placement immediately):
- Fast
- Simple
- Prone to misclassification when inputs are heterogeneous

Late binding (defer placement until after classification):
- Requires extra stage
- More complex
- More accurate when inputs are heterogeneous

## When Each Approach Works

### Direct Mapping Works When
- Inputs are homogeneous and stable
- Semantic type is obvious
- Destination mapping is straightforward
- Truth status is already established
- Stakes are low

Example: Moving validated system docs from old structure to new structure

### Extract-Then-Map Required When
- Inputs are heterogeneous (notes, scripts, hypotheses, facts)
- Evidence quality varies
- Destination is custom and opinionated
- Truth matters
- Risk of overpromotion is significant

Example: Extracting knowledge from investigation folders

## Extract-Then-Map in Practice

### In First-Pass Extraction Context
Template follows extract-then-map sequence:
1. Read folder (extraction)
2. Create discrete items (extraction)
3. Assign artifact_kind, evidence_status, owner (classification)
4. Assign promotion_class (validation beginning)
5. Recommend_destination (mapping preview, not final)

Then, separately:
6. Truth adjudication validates promotion decisions
7. Canonical integration does final mapping

### In Prompt Design
Good prompt structure:
```
1. Extract discrete items from folder
2. For each item, classify:
   - artifact_kind
   - evidence_status
   - primary_owner
   - promotion_class
3. Only accepted items:
   Map to destination sections
4. Preserve provenance
```

Bad prompt structure:
```
Read folder and update system docs
```
(Skips intermediate stages)

## The Checkpoint Benefit

Extract-then-map creates natural inspection points:
- After extraction: Review item list
- After classification: Review semantic assignments
- After validation: Review promotion decisions
- After mapping: Review final placement

Without these checkpoints, there's no good place to insert quality gates.

## Relationship to Two-Schema Model

Extract-then-map is the **operational implementation** of the two-schema model:
- Schema 1 (common taxonomy) = Extract + Classify + Validate
- Schema 2 (custom format) = Map

The two-schema model is the conceptual framework.
Extract-then-map is the execution pattern.

## Common Failures

### Failure 1: Mapping Before Classification
Deciding "this goes in Tutorials" before determining if it's reusable or validated.

Result: One-off procedures end up in Tutorials.

### Failure 2: Skipping Validation
Extracting and immediately mapping without truth adjudication.

Result: Hypotheses end up in canonical docs.

### Failure 3: Implicit Classification
Classification happens mentally but isn't written down.

Result: No audit trail, no systematic filtering.

### Failure 4: Collapsed Stages
All stages happen in one undifferentiated step.

Result: No checkpoints, easy drift to polish without validation.

## Benefits

1. **Schema pressure broken**: Destination format doesn't influence extraction
2. **Validation possible**: Can filter before final placement
3. **Provenance preserved**: Items tracked through pipeline
4. **Quality gates enforceable**: Checkpoints between stages
5. **Promotion policy applicable**: Systematic filtering
6. **Reusable extraction**: Same items can map to multiple destination formats

## The Compile Analogy

Extract-then-map mirrors compilation:
```
Compiler:
Source code → Parse → Type check → Optimize → Generate machine code

Knowledge extraction:
Source folders → Extract items → Classify & validate → Map to docs
```

In both cases, intermediate stages enable verification and transformation that direct translation would miss.

## Related Concepts

- **Two-schema model**: The conceptual framework extract-then-map implements
- **Intermediate representation**: The items after extraction, before mapping
- **First-pass taxonomy**: The classification schema used in middle stages
- **Truth adjudication**: The validation stage between classification and mapping
- **Late binding**: The evaluation strategy extract-then-map uses
