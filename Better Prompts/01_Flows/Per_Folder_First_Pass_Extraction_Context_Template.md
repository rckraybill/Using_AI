# Per-Folder First-Pass Extraction Context Template

## What To Call This Context

The cleanest name is:

**Per-Folder First-Pass Extraction Context**

That name is useful because it says exactly what the context is for:
- `Per-Folder`: the scope is one `_Work` folder at a time
- `First-Pass`: this is not final destination formatting yet
- `Extraction`: the job is to pull out reusable items from mixed source material
- `Context`: this is one bounded working unit in a larger pipeline

Yes, there should usually be multiple contexts.

A large `_Work` effort is better treated as a chain of contexts, not one giant context.

Typical context types are:
- `Per-Folder First-Pass Extraction Context`
- `Per-System Adjudication Context`
- `Per-System Destination Mapping Context`
- `Cross-System Conflict Resolution Context`
- `Archive Finalization Context`

That means one folder may be handled in one context first, and its extracted items may later participate in a different per-system context.

---

# When To Use This Template

Use this template when:
- you are evaluating one `_Work` folder
- the source material is mixed or messy
- you do not want the agent to jump straight into final `_Systems` formatting
- you want a durable extraction artifact that can later feed system-level integration

Do not use this as the final integration template.
It is an intermediate representation.

---

# Core Rule

The agent should not treat the folder itself as the unit of truth.
The folder is the source container.
The unit of extraction is the **item**.

An extracted item might be:
- a fact
- a flow
- a script or query
- a runbook step
- an empirical result
- a decision or tradeoff
- a pattern or smell
- a cross-cutting concern
- a reference deep dive
- a case-specific note
- an open question

---

# Template

## Context Header

- `context_name`:
- `source_folder`:
- `review_date`:
- `reviewer`:
- `stated_folder_purpose`:
- `actual_observed_scope`:
- `dominant_system`:
- `secondary_systems`:
- `recommended_folder_status`:

Allowed `recommended_folder_status` values:
- `fully_extracted`
- `partially_extracted`
- `reference_only`
- `active_not_ready`
- `obsolete_or_superseded`

---

## 1. Folder Overview

### Summary
Write a short factual summary of what this folder actually contains.

### Source Inventory
List the important source artifacts in the folder.
Examples:
- notes
- markdown docs
- SQL queries
- scripts
- screenshots
- logs
- test outputs
- diagrams
- code snippets

### Evidence Profile
Summarize the overall evidence quality in the folder:
- `mostly_code_validated`
- `mostly_empirical`
- `mixed_quality`
- `mostly_doc_only`
- `mostly_hypothesis`
- `mostly_historical`

### Main Risks
List risks such as:
- mixed systems
- stale conclusions
- duplicated findings
- unsupported generalizations
- unresolved contradictions

---

## 2. Extracted Items

Create one entry per extracted item.

### Item Template

- `item_id`:
- `short_title`:
- `source_files`:
- `artifact_kind`:
- `statement`:
- `evidence_status`:
- `primary_owner`:
- `secondary_owners`:
- `promotion_class`:
- `recommended_destination`:
- `confidence_notes`:
- `provenance_note`:

### Allowed `artifact_kind` values
- `architecture_fact`
- `system_responsibility`
- `flow_or_lifecycle`
- `dependency_or_integration`
- `configuration_fact`
- `code_navigation_aid`
- `query_or_script`
- `operational_runbook`
- `debugging_method`
- `reusable_workflow`
- `empirical_result`
- `decision_or_tradeoff`
- `pattern_or_smell`
- `risk_or_failure_mode`
- `cross_cutting_concern`
- `deep_reference`
- `historical_context`
- `case_note`
- `open_question`
- `contradiction_or_conflict`

### Allowed `evidence_status` values
- `code_validated`
- `empirically_validated`
- `document_supported`
- `inferred`
- `hypothesis_only`
- `obsolete_or_superseded`

### Allowed `promotion_class` values
- `promote_to_core_docs`
- `promote_to_reference`
- `archive_with_reference`
- `retain_as_active_work`
- `reject_from_canonical_docs`

### Recommended `recommended_destination` format
Use a concrete target where possible, such as:
- `Analytics_API/01_Overview`
- `Collector/02_Flows`
- `Chainsaw/03_Toolkit`
- `Architecture/06_Cross_Cutting`
- `VideoCloud/Reference`
- `archive_only`
- `undecided_pending_validation`

---

## 3. Candidate Promotions

List only the items that appear promotable.

For each item include:
- `item_id`
- why it is promotable
- what must still be verified before promotion
- target destination

This section is intentionally narrower than the full extraction list.

---

## 4. Non-Promotable Or Limited-Use Material

List items that should not become canonical docs yet.

Typical reasons:
- one-off case detail
- unsupported claim
- obsolete path
- duplicate of stronger existing content
- useful only as raw evidence
- unresolved contradiction

For each include:
- `item_id`
- disposition
- reason

---

## 5. Conflicts And Open Questions

Capture anything that blocks clean promotion.

Examples:
- two files imply different system ownership
- observed behavior conflicts with current system docs
- query result supports a narrower claim than the notes state
- code path exists but may no longer be active

For each include:
- `question_or_conflict_id`
- description
- impacted systems
- what evidence would resolve it

---

## 6. Folder-Level Outcome

### Final Recommended Status
Choose one:
- `fully_extracted`
- `partially_extracted`
- `reference_only`
- `active_not_ready`
- `obsolete_or_superseded`

### Rationale
Explain briefly why that status is correct.

### Archive Recommendation
Choose one:
- `safe_to_archive`
- `archive_after_validation`
- `do_not_archive_yet`
- `already_archive_only`

### Follow-Up Actions
List the next actions required, such as:
- validate 3 candidate items against code
- route cross-system item to Architecture context
- merge script into Toolkit after verification
- leave raw logs in archive only

---

# Lightweight Version

Use this when a folder is simple.

- `source_folder`:
- `dominant_system`:
- `folder_summary`:
- `top_items`:
- `promotable_items`:
- `non_promotable_items`:
- `open_questions`:
- `recommended_folder_status`:
- `archive_recommendation`:

If the simple version starts to feel lossy, switch back to the full template.

---

# Prompt Skeleton

Use this as a starter prompt:

```text
Review this single `_Work` folder as a Per-Folder First-Pass Extraction Context.
Do not write directly into the final `_Systems` format yet.
Treat the folder as a source container, not as a single unit of truth.
Extract discrete items.
For each item, assign artifact_kind, evidence_status, primary_owner, promotion_class, and recommended_destination.
Separate promotable items from archive-only or unresolved material.
Preserve provenance.
At the end, assign a folder-level status and archive recommendation.
Use the template exactly.
```

---

# Why This Context Works

This context is effective because it keeps several things separate:
- source container vs extracted item
- evidence vs conclusion
- promotion vs archive
- ownership vs final formatting

That separation is what makes later per-system integration cleaner and more truthful.
