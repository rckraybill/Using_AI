# First-Pass Taxonomy Standard For AI Knowledge Extraction

## Purpose

This document defines a reusable first-pass taxonomy standard for AI-assisted knowledge extraction.

It is meant to answer a practical need:
- when source material is messy, heterogeneous, and partially validated
- and the destination format is custom and highly structured
- what is the best stable intermediate classification layer?

This taxonomy is not presented as a universal formal standard from one authority.
It is a practical synthesis designed to be:
- rigorous enough for truth-sensitive work
- general enough to apply across many projects
- stable enough to build repeatable extraction habits around

The core principle is:

> classify what the knowledge artifact is before deciding where it belongs in the final documentation structure.

---

# Part 1: The Four-Dimension Model

A strong first-pass taxonomy should not be a single flat list.
It should be multi-dimensional.

Use four dimensions:

1. `artifact_kind`
2. `evidence_status`
3. `scope_and_ownership`
4. `promotion_class`

This is better than one giant category list because these dimensions answer different questions.

## 1. Artifact Kind

Question answered:
- what kind of thing is this?

## 2. Evidence Status

Question answered:
- how trustworthy is this item?

## 3. Scope And Ownership

Question answered:
- who owns this truth canonically?

## 4. Promotion Class

Question answered:
- what should happen to this item?

These four dimensions together provide a robust intermediate representation for knowledge extraction.

---

# Part 2: Standard Taxonomy

## Dimension A: Artifact Kind

Use one of the following artifact kinds.

### Core Technical Truths
- `architecture_fact`
- `system_boundary`
- `system_responsibility`
- `flow_or_lifecycle`
- `state_machine_or_rules`
- `data_model_or_schema_fact`
- `dependency_or_integration`
- `configuration_fact`
- `environment_or_deployment_fact`

### Navigation And Tooling
- `code_navigation_aid`
- `entry_point_reference`
- `query_or_script`
- `tooling_instruction`
- `operational_runbook`

### Problem-Solving And Reuse
- `debugging_method`
- `reusable_workflow`
- `empirical_result`
- `benchmark_or_performance_result`
- `decision_or_tradeoff`
- `pattern_or_smell`
- `risk_or_failure_mode`
- `cross_cutting_concern`

### Supporting Material
- `deep_reference`
- `historical_context`
- `migration_specific_note`
- `case_note`
- `raw_evidence`
- `open_question`
- `contradiction_or_conflict`

## Dimension B: Evidence Status

Use one of the following evidence states.

- `code_validated`
- `empirically_validated`
- `document_supported`
- `inferred`
- `hypothesis_only`
- `obsolete_or_superseded`

### Definitions

#### `code_validated`
The claim is directly supported by code, configuration, or other authoritative implementation artifacts.

#### `empirically_validated`
The claim is supported by observed tests, production behavior, experiments, or measurements.

#### `document_supported`
The claim is supported by existing documentation or work artifacts, but has not yet been directly validated against code or empirical evidence.

#### `inferred`
The claim is a reasoned synthesis from evidence, but not directly proven in full.

#### `hypothesis_only`
The claim is exploratory and must not be promoted to canonical truth.

#### `obsolete_or_superseded`
The claim is historical, disproven, or no longer representative of current reality.

## Dimension C: Scope And Ownership

Use one scope label and assign a canonical owner.

### Scope Labels
- `single_system`
- `multi_system`
- `shared_service`
- `architecture_level`
- `cross_cutting`
- `unknown_scope`

### Ownership Fields
- `primary_owner`
- `secondary_owner` (optional)

### Canonical Rule

Every promotable item must have exactly one `primary_owner`.

Cross-references are allowed.
Duplicate canonical ownership is not.

## Dimension D: Promotion Class

Use one of the following promotion classes.

- `promote_to_core_docs`
- `promote_to_reference`
- `archive_with_reference`
- `retain_as_active_work`
- `reject_from_canonical_docs`

### Definitions

#### `promote_to_core_docs`
The item is validated, sufficiently general, and important enough to enter canonical numbered documentation.

#### `promote_to_reference`
The item is valuable and valid, but too detailed, too large, or too specialized for the core narrative docs.

#### `archive_with_reference`
The item should remain primarily in archive, but can be pointed to from canonical docs.

#### `retain_as_active_work`
The item belongs to ongoing work and should not yet be canonized.

#### `reject_from_canonical_docs`
The item should not influence canonical docs.

---

# Part 3: Minimal Working Version

If the full taxonomy feels too heavy, use this reduced version.

## Artifact Kind (Minimal)
- `fact`
- `flow`
- `tool`
- `workflow`
- `decision`
- `pattern`
- `cross_cutting`
- `reference`
- `case_note`
- `question`

## Evidence Status (Minimal)
- `validated`
- `supported`
- `inferred`
- `hypothesis`
- `obsolete`

## Promotion Class (Minimal)
- `core_docs`
- `reference_only`
- `archive_only`
- `active_work`
- `reject`

This is less precise, but easier to apply consistently.

---

# Part 4: How To Use The Taxonomy

For each extracted item, ask these questions in order.

## Step 1: What Is It?
Assign `artifact_kind`.

## Step 2: How Strong Is The Support?
Assign `evidence_status`.

## Step 3: Who Owns It?
Assign `scope` and `primary_owner`.

## Step 4: What Should Happen To It?
Assign `promotion_class`.

Only after those four steps should the item be mapped into the final destination schema.

---

# Part 5: Mapping To Custom Documentation Formats

This taxonomy is intentionally general.
It should be used before any local documentation format.

For a format like your `_Systems` model, common mappings would be:

- `architecture_fact` -> `01_Overview.md`
- `flow_or_lifecycle` -> `02_Flows.md`
- `query_or_script` / `tooling_instruction` / `operational_runbook` -> `03_Toolkit.md`
- `reusable_workflow` / `debugging_method` -> `04_Tutorials.md`
- `decision_or_tradeoff` / `pattern_or_smell` / `risk_or_failure_mode` -> `05_Lenses.md`
- `cross_cutting_concern` -> `06_Cross_Cutting.md`
- `deep_reference` / `raw_evidence` / large validated supporting content -> `Reference/`

But the taxonomy itself should remain independent of the destination layout.

That independence is what makes it reusable.

---

# Part 6: Promotion Rules

## Promote To Core Docs When
- the item is `code_validated` or `empirically_validated`
- the item is reusable beyond the source case
- the item belongs to one clear canonical owner
- the item improves the canonical understanding of the system

## Promote To Reference When
- the item is valid and useful
- but too detailed, too bulky, or too technical for the core files

## Keep As Archive With Reference When
- the item contains valuable evidence
- but the evidence itself should remain in the source archive
- and only a distilled conclusion belongs canonically

## Reject From Canonical Docs When
- the item is only a hypothesis
- the item is obsolete or contradicted
- the item is too one-off to support reuse
- the item is redundant with stronger existing content

---

# Part 7: Why This Standard Matters

This standard helps prevent several major failure modes:

- forcing source material into the destination format too early
- promoting unsupported material
- duplicating findings across systems
- treating archive moves as proof of integration
- confusing local case notes with reusable knowledge
- losing provenance

It also gives you a stable operating language for future AI projects.

That is one of the biggest benefits.

You do not want to invent the semantic model from scratch every time.

---

# Part 8: Recommended Use In Practice

The best way to adopt this standard is:

1. use the full version for the first 10-20 folders or source sets
2. note where categories feel ambiguous or unnecessary
3. collapse or rename categories based on repeated usage
4. preserve the four-dimension model even if labels change

The labels can evolve.
The four questions should stay stable.

Those four questions are the real standard.

---

# Final Compression

If this standard gets compressed to one sentence, it is this:

> first-pass classification should identify what a knowledge artifact is, how trustworthy it is, who owns it, and what should happen to it before any attempt is made to fit it into a custom documentation structure.

That is the operating principle to align around.
