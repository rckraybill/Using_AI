# Promotion Policy

## Concept

A **promotion policy** is an explicit set of rules that defines when extracted knowledge should be elevated to canonical documentation status, and when it should be rejected, archived, or kept as reference-only.

Without a promotion policy, AI workflows tend toward overpromotion: everything that sounds substantial gets pushed into canonical docs. With a promotion policy, promotion becomes systematic and filtered.

## Core Questions

A promotion policy answers:
1. What gets promoted to core canonical docs?
2. What gets promoted to reference-only docs?
3. What stays archive-only?
4. What gets rejected entirely?

## Standard Promotion Classes

### Promote to Core Docs
**Criteria**:
- Evidence status: `code_validated` OR `empirically_validated`
- Reusability: applies beyond the single source case
- Ownership: has one clear canonical owner
- Quality: improves canonical understanding of the system

**Examples**:
- Validated architecture facts → Overview
- Proven reusable workflows → Tutorials
- Validated patterns → Lenses

**Anti-examples**:
- One-off debugging notes (not reusable)
- Unverified hypotheses (wrong evidence level)
- Duplicate of existing stronger content (violates one-home rule)

### Promote to Reference
**Criteria**:
- Valid and useful
- But too detailed, bulky, or specialized for core narrative

**Examples**:
- Complete schema definitions (too long for Overview)
- Exhaustive configuration catalogs (too detailed for core)
- Deep technical derivations (valuable but specialized)
- Comprehensive API references

**Why separate**: Core docs should be navigable and focused. Reference provides depth without cluttering the narrative.

### Archive with Reference
**Criteria**:
- Contains valuable context or evidence
- Should not directly shape canonical docs
- Can be pointed to from canonical docs if needed

**Examples**:
- Raw logs from investigations
- Historical migration context
- Evidence for decisions (the decision goes in core, evidence stays in archive)
- Detailed troubleshooting traces

**Why**: Preserves investigative history and evidence without bloating canonical docs

### Retain as Active Work
**Criteria**:
- Belongs to ongoing work
- Not yet ready for canonization
- Still being validated or developed

**Examples**:
- In-progress investigations
- Experiments not yet concluded
- Drafts pending review
- Material awaiting validation

**Why**: Prevents premature canonization of unstable material

### Reject from Canonical Docs
**Criteria**:
- Hypothesis only (not validated)
- Obsolete or superseded
- Too one-off to support reuse
- Redundant with stronger existing content
- Failed approaches or dead ends

**Examples**:
- "Maybe the issue is X" (hypothesis)
- Workaround for bug that's been fixed (obsolete)
- Script used once for emergency migration (one-off)
- Same pattern already documented better elsewhere (redundant)

**Why**: Keeps canonical docs clean, high-quality, trustworthy

## Decision Matrix

| Evidence Status | Reusable? | Clear Owner? | **Promotion Class** |
|----------------|-----------|--------------|---------------------|
| code_validated | Yes | Yes | **Promote to core** |
| code_validated | Yes | No | Hold until owner assigned |
| code_validated | No | - | Reject (one-off) or archive |
| empirically_validated | Yes | Yes | **Promote to core** |
| document_supported | Yes | Yes | Verify first, then promote |
| inferred | Yes | Yes | **Promote to core**, label as inference |
| hypothesis_only | - | - | **Reject** |
| obsolete | - | - | **Reject** or archive as historical context |

## Exclusion Rules

Promotion policies should include explicit **negative rules**: what should NEVER be promoted.

Examples:
- "Do not promote hypotheses"
- "Do not promote one-off migration scratch notes"
- "Do not promote failed attempts to tutorials"
- "Do not promote unsupported conclusions"
- "Do not promote bulky evidence that belongs in reference"

Negative rules are powerful. They prevent common failure modes by making boundaries explicit.

## The MECE Principle

Promotion policy should enforce **one primary home per truth**:
- Every promoted item has exactly one canonical location
- Cross-references are encouraged
- Duplicate canonical writeups are forbidden

This is promotion policy intersecting with canonical ownership.

## Implementation Patterns

### In First-Pass Extraction
Assign `promotion_class` during extraction:
```
Item: "Query to find slow endpoints"
- artifact_kind: query_or_script
- evidence_status: code_validated
- primary_owner: Analytics_API
- promotion_class: promote_to_core → 03_Toolkit.md
```

### In Truth Adjudication
Review promotion_class assignments:
- Verify evidence supports the promotion class
- Check for duplicates with existing content
- Confirm ownership is clear
- Reject if criteria not met

### In Canonical Integration
Only integrate items with `promote_to_core` or `promote_to_reference`:
- Respect recommended_destination
- Check for semantic fit
- Consolidate duplicates before writing
- Preserve provenance

## Why Promotion Policy Prevents Failures

### Without Promotion Policy
- Everything sounds important, so everything gets promoted
- Canonical docs fill with one-offs, hypotheses, and weak findings
- No clear filter between "interesting" and "canonical"
- Documentation becomes cluttered and unreliable
- Readers lose trust

### With Promotion Policy
- Clear filter: evidence + reusability + ownership
- Canonical docs stay high-quality
- Weak material goes to appropriate homes (archive, reference, or rejected)
- Documentation remains trustworthy
- Readers can rely on canonical status

## Failure Modes to Avoid

### Overpromotion
Weak findings elevated because there's no filter.

**Remedy**: Explicit promotion criteria

### Underpromotion
Valid findings left in archive because no one evaluated them.

**Remedy**: Systematic adjudication, not ad hoc

### Duplicate Promotion
Same truth written into multiple systems.

**Remedy**: One-home rule enforced by promotion policy

### Unclear Disposition
Items sit in "pending" forever.

**Remedy**: Terminal states + promotion policy = clear outcomes

## Related Concepts

- **Truth adjudication**: The mode where promotion policy is applied
- **Evidence classification**: Drives promotion decisions
- **One-home rule**: Canonical ownership principle enforced by promotion policy
- **Promotion class**: The label assigned based on promotion policy
- **Promotion rule**: The lexicon term for individual policy criteria
