# Evidence Classification

## Concept

**Evidence classification** is the practice of explicitly labeling knowledge claims by the type and strength of evidence that supports them.

Without evidence classification, all assertions tend to be treated as equally trustworthy. With evidence classification, different levels of support are preserved and visible.

## The Standard Evidence Hierarchy

### Code-Validated
**Definition**: Directly supported by code, configuration, or other authoritative implementation artifacts

**Examples**:
- "The API uses JWT tokens" (verified in authentication middleware code)
- "Timeout is set to 30 seconds" (verified in configuration file)
- "Data flows through three processing stages" (verified by reading the pipeline code)

**Promotion**: Can be promoted to canonical docs with high confidence

**Caveat**: Code shows current implementation, which may differ from intended behavior or may change

### Empirically Validated
**Definition**: Supported by observed tests, production behavior, experiments, or measurements

**Examples**:
- "Queries over 10M rows typically timeout" (observed across multiple tests)
- "95th percentile latency is under 200ms" (measured in production)
- "System handles 5000 req/sec sustained" (verified through load testing)

**Promotion**: Can be promoted to canonical docs, especially for operational characteristics

**Caveat**: Empirical results are context-dependent (environment, load, data characteristics)

### Document-Supported
**Definition**: Supported by existing documentation but not directly validated against code or empirical evidence

**Examples**:
- "According to the original design doc, the system uses event sourcing"
- "README states this service is deprecated"
- "Prior investigation notes suggest this is a known limitation"

**Promotion**: May need verification before promotion; useful as starting hypothesis

**Caveat**: Docs can become stale; this evidence is weaker than code or empirical

### Inferred
**Definition**: Reasoned synthesis from evidence, but not directly proven in full

**Examples**:
- "Based on the retry logic and timeout settings, this system appears designed for eventual consistency"
- "The naming patterns suggest this was built by the Platform team"
- "Given the schema structure, queries on field X will likely be slow"

**Promotion**: Can be promoted if clearly labeled as inference; useful for explanations and reasoning

**Caveat**: Inference can be wrong; should be verified when possible

### Hypothesis-Only
**Definition**: Exploratory claim that has not been validated and must not be promoted to canonical truth

**Examples**:
- "Maybe the performance issue is caused by GC pressure"
- "This might work better with a different data structure"
- "Could there be a race condition here?"

**Promotion**: NEVER promote to canonical docs; useful in active investigations

**Caveat**: Hypotheses are valuable for investigation but dangerous if treated as facts

### Obsolete or Superseded
**Definition**: Historical claim that has been disproven, replaced, or is no longer representative of current reality

**Examples**:
- "System used MySQL" (migrated to Postgres two years ago)
- "This endpoint is rate-limited to 100 req/min" (limit changed to 1000)
- "Authentication requires API keys" (now uses OAuth)

**Promotion**: Should NOT be promoted; may be kept as historical context

**Caveat**: Can mislead if not clearly marked as obsolete

## Why Evidence Classification Matters

### Without Classification
- All strong-sounding prose treated equally
- Hypotheses and facts blur together
- Canonical docs fill with unvalidated claims
- Uncertainty is lost
- Over-time, trust in documentation degrades

### With Classification
- Clear distinction between what we know vs. think vs. wonder
- Promotion decisions become systematic
- Readers can calibrate trust appropriately
- Downstream decisions avoid weak foundations
- Uncertainty is preserved where it exists

## Implementation

### In First-Pass Taxonomy
Evidence status is Dimension B of the four-dimension model:
1. What is it? (artifact kind)
2. **How trustworthy is it? (evidence status)**
3. Who owns it? (scope and ownership)
4. What should happen to it? (promotion class)

### In Truth Adjudication
Evidence classification drives promotion policy:
- `code_validated` or `empirically_validated` → promotable to core
- `document_supported` → may need verification first
- `inferred` → promotable if labeled as inference
- `hypothesis_only` → never promote
- `obsolete` → never promote, may archive

### In Canonical Docs
When writing final documentation, evidence level can be signaled:
- Definitive: "The system uses X" (code-validated)
- Observed: "Under load, the system exhibits Y" (empirically-validated)
- Inferred: "This suggests Z" (inferred, labeled as such)
- Unknown: "The reason for W is unclear" (honest uncertainty)

## Common Failures

### Failure 1: Evidence Flattening
AI summarizes investigation notes, and hypothesis becomes fact because it was stated confidently in the source.

**Remedy**: Explicit evidence labels prevent this. "Hypothesis: maybe X" cannot be promoted as "Fact: X is true."

### Failure 2: Stale Document Authority
Old documentation is treated as authoritative even though code has changed.

**Remedy**: Mark document-supported claims, verify against code before promoting.

### Failure 3: Inference Presented as Fact
Reasoned conclusions are written definitively without acknowledging they're derived, not directly observed.

**Remedy**: Label inferences explicitly. "Based on X and Y, we infer Z" maintains intellectual honesty.

### Failure 4: Hypothesis Leakage
Exploratory "maybe" statements from investigations end up in canonical docs as though validated.

**Remedy**: `hypothesis_only` label triggers rejection during truth adjudication.

## The Epistemological Point

Evidence classification is fundamentally about **epistemic humility**: maintaining the distinction between:
- What we **know** (validated)
- What we **think** (inferred)
- What we **wonder** (hypothesis)
- What we **thought** (obsolete)

Collapsing these distinctions creates overconfident documentation. Preserving them creates trustworthy documentation.

## Related Concepts

- **Truth adjudication**: The mode where evidence classification is critical
- **First-pass taxonomy**: The framework where evidence status is Dimension B
- **Promotion policy**: Uses evidence classification to drive decisions
- **Epistemic humility**: The broader principle evidence classification supports
- **Ground truth**: The authority source for validation
