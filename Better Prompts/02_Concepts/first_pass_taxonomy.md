# First-Pass Taxonomy

## Concept

A **first-pass taxonomy** is a stable intermediate classification layer used to categorize knowledge artifacts **before** mapping them into a final documentation structure.

It answers the question: "What should we classify when source material is heterogeneous and the destination format is custom?"

## The Core Principle

> Classify what the knowledge artifact **is** before deciding where it **belongs** in the final documentation structure.

This separation is critical when:
- Source material is messy (mixed notes, scripts, results, hypotheses, docs)
- The destination format is strong and opinionated
- Truth matters and must be distinguished from speculation

## The Four-Dimension Model

A robust first-pass taxonomy should be multi-dimensional, not a single flat list. Use four dimensions:

### 1. Artifact Kind
**Question**: What kind of thing is this?

Examples:
- Architecture fact
- Flow or lifecycle
- Query or script
- Debugging method
- Reusable workflow
- Decision or tradeoff
- Pattern or smell
- Case note
- Open question

### 2. Evidence Status
**Question**: How trustworthy is this item?

Categories:
- `code_validated`: Supported by code, configuration, or implementation
- `empirically_validated`: Supported by tests, measurements, or observed behavior
- `document_supported`: Supported by existing docs but not directly validated
- `inferred`: Reasoned synthesis, not directly proven
- `hypothesis_only`: Exploratory, must not be promoted
- `obsolete_or_superseded`: Historical or disproven

### 3. Scope and Ownership
**Question**: Who owns this truth canonically?

Scope labels:
- Single system
- Multi-system
- Shared service
- Architecture level
- Cross-cutting

Ownership fields:
- Primary owner (required)
- Secondary owner (optional)

**Canonical rule**: Every promotable item must have exactly one primary owner.

### 4. Promotion Class
**Question**: What should happen to this item?

Categories:
- `promote_to_core_docs`: Validated, general, important enough for canonical numbered docs
- `promote_to_reference`: Valid and valuable, but too detailed for core narrative
- `archive_with_reference`: Stays in archive, can be pointed to from canonical docs
- `retain_as_active_work`: Belongs to ongoing work, not yet ready for canonization
- `reject_from_canonical_docs`: Should not influence canonical docs

## Why Four Dimensions?

These dimensions answer different questions:
- **Artifact kind** addresses semantics (what is it?)
- **Evidence status** addresses epistemology (how do we know?)
- **Scope and ownership** addresses governance (who owns it?)
- **Promotion class** addresses workflow (what happens next?)

Collapsing these into a single dimension loses critical distinctions.

## How To Use

For each extracted item, answer in order:

1. **What is it?** → Assign artifact_kind
2. **How strong is the support?** → Assign evidence_status
3. **Who owns it?** → Assign scope and primary_owner
4. **What should happen to it?** → Assign promotion_class

Only after these four steps should the item be mapped into the final destination schema.

## Why This Matters

### Problem: Schema Pressure
When AI sees a strong destination format, it tends to fit content into it. If extraction happens directly into the final format, several failures occur:
- Weak findings get promoted because empty sections need filling
- One-off cases get rewritten as general truths
- Unresolved notes get turned into polished explanations
- Different artifact types get forced into nearest-looking sections

### Solution: Intermediate Classification
By using a schema-neutral first pass:
- Content is classified by what it **is**, not by where it might **fit**
- Promotion decisions become explicit, not implicit
- Schema pressure is broken—extraction happens before formatting
- Truth filtering occurs before structural placement

## Mapping To Custom Formats

The taxonomy is intentionally general. It should work **before** any local documentation format.

Example mappings to a system documentation structure:
- `architecture_fact` → Overview
- `flow_or_lifecycle` → Flows
- `query_or_script` / `tooling_instruction` → Toolkit
- `reusable_workflow` / `debugging_method` → Tutorials
- `decision_or_tradeoff` / `pattern_or_smell` → Lenses
- `cross_cutting_concern` → Cross-Cutting
- `deep_reference` / large validated content → Reference folder

But the taxonomy itself remains independent of the destination layout. That independence is what makes it reusable.

## Promotion Rules

The promotion class should follow explicit rules:

**Promote to core docs when**:
- Item is code_validated or empirically_validated
- Item is reusable beyond the source case
- Item belongs to one clear canonical owner
- Item improves canonical understanding

**Promote to reference when**:
- Item is valid and useful
- But too detailed, bulky, or technical for core files

**Keep as archive with reference when**:
- Item contains valuable evidence
- But evidence should remain in source archive
- Only distilled conclusion belongs canonically

**Reject from canonical docs when**:
- Item is only a hypothesis
- Item is obsolete or contradicted
- Item is too one-off to support reuse
- Item is redundant with stronger existing content

## Failure Modes Prevented

Using a first-pass taxonomy prevents:
- Forcing source material into destination format too early
- Promoting unsupported material
- Duplicating findings across systems
- Treating archive moves as proof of integration
- Confusing local case notes with reusable knowledge
- Losing provenance

## Minimal Working Version

If the full taxonomy feels too heavy, use a reduced version:

**Artifact kind**: fact, flow, tool, workflow, decision, pattern, cross_cutting, reference, case_note, question

**Evidence status**: validated, supported, inferred, hypothesis, obsolete

**Promotion class**: core_docs, reference_only, archive_only, active_work, reject

This is less precise but easier to apply consistently.

## The Real Standard

The labels can evolve based on your domain and usage patterns. But the **four questions** should stay stable:

1. What is it?
2. How trustworthy is it?
3. Who owns it?
4. What should happen to it?

Those four questions are the real standard.

## Related Concepts

- **Task mode**: The broader classification of what kind of work is being done
- **Schema pressure**: The force this taxonomy is designed to counteract
- **Truth adjudication**: The mode where evidence_status labels matter most
- **Promotion rule**: The explicit policy that uses promotion_class to decide outcomes
