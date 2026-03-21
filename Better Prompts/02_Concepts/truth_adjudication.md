# Truth Adjudication

## Concept

**Truth adjudication** is the process of determining which extracted knowledge items from heterogeneous sources should be elevated to canonical status, and which should be rejected, archived, or marked as provisional.

It answers the question: "What from this mixed source set should we actually believe and promote?"

## The Core Challenge

When working with investigations, experiments, work folders, or mixed documentation, not everything is equally trustworthy:
- Some items are code-validated facts
- Some are empirical observations
- Some are documented but unverified claims
- Some are working hypotheses
- Some are dead ends
- Some are obsolete or disproven

Without explicit truth adjudication, AI workflows tend to **flatten** all strong-sounding prose into promotable content, losing the critical distinction between validated truth and speculation.

## Why This Is A Distinct Mode

Truth adjudication is **not** the same as:
- **Structural reorganization**: Moving known objects into folders
- **Knowledge extraction**: Pulling discrete items from source material
- **Canonical integration**: Mapping validated items into documentation structure

It is a **filtering and validation** step that must occur between extraction and integration.

## The Epistemic Filtering Question

Truth adjudication asks a fundamentally different question than structural work:

**Structural work asks**: Where should this thing live?

**Truth adjudication asks**:
- What **is** this thing?
- How **trustworthy** is it?
- Should it **become canonical**?
- If so, **where**?

The second question strictly dominates the first when working with mixed evidence.

## Evidence Classes

Truth adjudication requires explicit evidence classification. Common classes:

### Code-Validated
The claim is directly supported by code, configuration, or authoritative implementation artifacts.
**Status**: High confidence, promotable to canonical docs

### Empirically Validated
The claim is supported by observed tests, production behavior, experiments, or measurements.
**Status**: High confidence, promotable to canonical docs

### Document-Supported
The claim is supported by existing documentation but has not been directly validated against code or empirical evidence.
**Status**: Medium confidence, may need validation before promotion

### Inferred
The claim is a reasoned synthesis from evidence but not directly proven.
**Status**: Lower confidence, should be labeled as inference if promoted

### Hypothesis Only
The claim is exploratory and must not be promoted to canonical truth.
**Status**: Retain in work artifacts, reject from canonical docs

### Obsolete or Superseded
The claim is historical, disproven, or no longer representative.
**Status**: Reject from canonical docs, may archive with context

## Promotion Policy

Truth adjudication works through explicit promotion policies:

### Promote When
- Item is code-validated **or** empirically validated
- Item is reusable beyond the single source case
- Item belongs to one clear canonical owner
- Item improves canonical understanding of the system

### Demote To Reference When
- Item is valid and useful
- But too detailed, bulky, or specialized for core narrative

### Keep Archive-Only When
- Item contains valuable context or evidence
- But should not directly shape canonical docs
- Or is too case-specific to generalize

### Reject When
- Item is hypothesis only
- Item is obsolete or contradicted
- Item is too one-off to support reuse
- Item is redundant with stronger existing content

## Required Mechanisms

Truth adjudication cannot happen reliably without:

### 1. Evidence Labels
Every extracted item must be tagged with its evidence status. Without this, AI has no basis for distinguishing fact from speculation.

### 2. Acceptance/Rejection Lists
Explicit logs of what was promoted and what was rejected, with reasons. This prevents silent over-promotion.

### 3. Contradiction Handling
When sources conflict, the conflict must be surfaced and resolved, not smoothed over. Adjudication requires deciding which source wins, not harmonizing incompatible claims.

### 4. One Primary Owner Rule
Every promoted truth must have exactly one canonical home. Cross-references are fine. Duplicate canonical copies are not.

### 5. Provenance Preservation
Every promoted item should be traceable back to its source. This supports:
- Future verification
- Confidence calibration
- Updates when source material changes

## Common Failures

### Failure: Skipping Adjudication Entirely
Treating extraction and promotion as the same step. Everything that's extracted gets promoted, losing the filtering layer.

### Failure: Narrative Smoothing
AI resolves contradictions by creating plausible-sounding synthesis rather than recording that sources disagree.

### Failure: Polished Prose Before Validation
Creating final documentation before truth status is determined. Polish creates the illusion of certainty.

### Failure: Schema Pressure
When destination format is strong, weak findings get promoted just to fill empty sections.

### Failure: Completion Claims Without Accountability
Reporting that folders were "processed" without item-level evidence tracking and promotion decisions.

## Truth Adjudication vs. Other Modes

| Mode | Core Activity | Control Artifact |
|------|--------------|-----------------|
| **Structural Reorganization** | Move known objects | Inventory, move manifest |
| **Validation** | Compare to authority | Discrepancy log |
| **Knowledge Extraction** | Pull discrete items | Extraction manifest, first-pass taxonomy |
| **Truth Adjudication** | Filter for canonical promotion | Evidence matrix, acceptance/rejection list |
| **Canonical Integration** | Map validated items to docs | Destination mapping table |

Truth adjudication sits between extraction and integration. Items are extracted first, adjudicated second, integrated third.

## When Truth Adjudication Is Critical

Use explicit truth adjudication when:
- Source material is mixed (notes, scripts, hypotheses, facts)
- Evidence quality varies
- Stakes are high (documentation will guide production systems)
- Multiple competing sources exist
- Risk of over-promotion is significant

## Control Artifacts For Truth Adjudication

### Evidence Matrix
| Item | Source | Artifact Kind | Evidence Status | Primary Owner | Promotion Class | Rationale |
|------|--------|---------------|----------------|---------------|----------------|-----------|

### Acceptance/Rejection Log
| Item | Decision | Reason | Destination (if promoted) |
|------|----------|---------|--------------------------|

### Contradiction Log
| Claim A | Source A | Claim B | Source B | Resolution | Authority |
|---------|----------|---------|----------|------------|-----------|

## The Shape vs. Truth Distinction

**Shape problem**: How should known things be arranged?
→ Structural reorganization solves this

**Truth problem**: What should be believed and promoted?
→ Truth adjudication solves this

Many AI workflow failures occur when truth problems are treated as shape problems. Moving folders and writing polished docs does not constitute truth validation.

## Relationship To First-Pass Taxonomy

First-pass taxonomy provides the **input** to truth adjudication:
- Artifact kind (what is it?)
- Evidence status (how trustworthy?)
- Scope and ownership (who owns it?)
- Promotion class (what should happen?)

Truth adjudication **uses** these classifications to make promotion decisions:
- Evidence status drives acceptance criteria
- Promotion class becomes the decision output
- Ownership prevents duplicate canonical homes

## Final Principle

Truth adjudication is not about being conservative or pedantic. It's about maintaining the distinction between:
- What we **know** (validated)
- What we **think** (inferred)
- What we **wonder** (hypothesis)

When that distinction collapses, canonical documentation loses trustworthiness, and future work is built on unreliable foundations.

**The habit to build**: Never promote to canonical status without explicit evidence labels and acceptance criteria.

## Related Concepts

- **Task mode**: The broader framework that identifies when adjudication mode is needed
- **First-pass taxonomy**: Provides the evidence_status and promotion_class inputs
- **Promotion rule**: The explicit policy that governs adjudication decisions
- **Provenance**: The tracking that enables verification after promotion
- **Schema pressure**: The force that adjudication must resist
