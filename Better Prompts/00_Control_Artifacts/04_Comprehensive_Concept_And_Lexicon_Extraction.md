# Comprehensive Concept And Lexicon Extraction

## Phase 2 (Comprehensive Execution)

This document identifies ALL concept-worthy ideas and lexicon-worthy terms from the 9 flow documents.

---

## Concepts To Extract (18 Total)

### Already Created (4)
1. ✅ `task_mode.md` - The six task modes and mode recognition
2. ✅ `first_pass_taxonomy.md` - The four-dimension classification model
3. ✅ `destination_taxonomy.md` - Classification by use, not origin
4. ✅ `truth_adjudication.md` - Filtering for canonical promotion

### To Create (14)

5. **`two_schema_model.md`** - Common extraction taxonomy vs. custom destination format
   - Source: Why_A_Common_First_Pass_Taxonomy_Makes_Custom_Formats_Work.md
   - Core idea: First schema classifies semantically, second schema places representationally

6. **`intermediate_representation.md`** - The normalized layer between raw and curated
   - Source: Why_A_Common_First_Pass_Taxonomy_Makes_Custom_Formats_Work.md, First_Pass_Taxonomy
   - Core idea: Raw → normalized → curated; prevents direct mapping failures

7. **`evidence_classification.md`** - The evidence status model
   - Source: Multiple documents (RNA_Reorg, First_Pass_Taxonomy, Task_Mode)
   - Core idea: code_validated, empirically_validated, document_supported, inferred, hypothesis_only, obsolete

8. **`promotion_policy.md`** - Rules for canonical elevation
   - Source: First_Pass_Taxonomy, Truth_Adjudication, RNA_Reorg
   - Core idea: Explicit criteria for what gets promoted to core, reference, archive, or rejected

9. **`one_home_rule.md`** - Canonical ownership principle
   - Source: RNA_Reorg, First_Pass_Taxonomy, multiple references
   - Core idea: Every promoted truth has exactly one primary owner, many cross-references allowed

10. **`control_plane_vs_content_plane.md`** - Governance vs. output distinction
    - Source: RNA_Reorg (Part 6.B)
    - Core idea: Control plane = how work is governed; content plane = what is produced

11. **`epistemic_filtering.md`** - Truth filtering vs. structural organization
    - Source: RNA_Reorg (Part 6.A)
    - Core idea: Epistemic filtering asks what is trustworthy; structural asks where things go

12. **`extract_then_map.md`** - Sequencing principle
    - Source: RNA_Reorg (Concept 4), Why_A_Common_First_Pass_Taxonomy
    - Core idea: Classify and validate before placing into destination schema

13. **`semantic_identity_vs_representational_fit.md`** - The two questions
    - Source: Why_A_Common_First_Pass_Taxonomy (Part 1)
    - Core idea: What it IS comes before where it BELONGS

14. **`normalize_before_specialize.md`** - The broader pattern
    - Source: Why_A_Common_First_Pass_Taxonomy (Part 10)
    - Core idea: Applies across domains - raw → normalized → specialized

15. **`type_before_placement.md`** - Classification principle
    - Source: Why_A_Common_First_Pass_Taxonomy (Part 4.1)
    - Core idea: Determine semantic type before assigning location

16. **`separation_of_concerns.md`** - Multi-stage reasoning
    - Source: Why_A_Common_First_Pass_Taxonomy (Part 4.2)
    - Core idea: Don't collapse understanding, truth assessment, ownership, and formatting into one step

17. **`anti_hallucination_through_constraint.md`** - Narrowing AI scope
    - Source: Why_A_Common_First_Pass_Taxonomy (Part 4.4)
    - Core idea: Narrow questions reduce rhetorical overreach

18. **`completion_semantics.md`** - Terminal state design
    - Source: RNA_Reorg (Part 6.D)
    - Core idea: Words like "processed," "done," "handled" are dangerously vague; use explicit states

---

## Lexicon Entries To Create (32 Total)

### Already Created (5)
1. ✅ `provenance.md`
2. ✅ `control_artifact.md`
3. ✅ `promotion_rule.md`
4. ✅ `schema_pressure.md`
5. ✅ `bounded_context.md`

### To Create (27)

6. **`artifact_kind.md`** - The category of what a knowledge item is
   - Source: First_Pass_Taxonomy (Dimension A)
   - Definition: Classification like architecture_fact, flow, query, pattern, etc.

7. **`evidence_status.md`** - Trust level classification
   - Source: First_Pass_Taxonomy (Dimension B)
   - Definition: Labels like code_validated, empirically_validated, inferred, hypothesis_only

8. **`promotion_class.md`** - Outcome classification
   - Source: First_Pass_Taxonomy (Dimension D)
   - Definition: What should happen: promote_to_core, promote_to_reference, archive, reject

9. **`canonical_owner.md`** - Primary responsibility assignment
   - Source: First_Pass_Taxonomy, RNA_Reorg
   - Definition: The single system or domain that owns a truth canonically

10. **`unit_of_work.md`** - Atomic extraction element
    - Source: RNA_Reorg (Problem 1), Task_Mode
    - Definition: The granularity at which work is tracked (item, not folder)

11. **`terminal_state.md`** - Explicit completion status
    - Source: RNA_Reorg (Problem 8), Completion_Semantics
    - Definition: Unambiguous end states like fully_extracted, obsolete, rejected

12. **`acceptance_gate.md`** - QA checkpoint
    - Source: RNA_Reorg (Problem 8), Task_Mode
    - Definition: Required criteria before moving to next stage

13. **`stop_condition.md`** - Workflow boundary
    - Source: 2_Minute_Checklist (question 9), Task_Mode
    - Definition: Explicit rules for when NOT to proceed

14. **`discrepancy_log.md`** - Conflict tracking artifact
    - Source: Task_Mode (Mode 2), RNA_Reorg
    - Definition: Record of contradictions between sources

15. **`manifest.md`** - Comprehensive item list
    - Source: Task_Mode, RNA_Reorg (Problem 7)
    - Definition: Explicit log of what was extracted, moved, or processed

16. **`ground_truth.md`** - Authoritative source
    - Source: Task_Mode (Mode 2), RNA_Reorg
    - Definition: The definitive source for validation (usually code or empirical evidence)

17. **`authority_source.md`** - Validation reference
    - Source: Task_Mode, 2_Minute_Checklist
    - Definition: The source used to adjudicate truth claims

18. **`heterogeneous_inputs.md`** - Mixed source material
    - Source: 2_Minute_Checklist, First_Pass_Taxonomy
    - Definition: Source material with uneven quality, type, and trust level

19. **`overpromotion.md`** - Premature canonicalization
    - Source: RNA_Reorg (Problem 2), Truth_Adjudication
    - Definition: Elevating weak findings to canonical status

20. **`schema_induced_hallucination.md`** - Format-driven distortion
    - Source: RNA_Reorg (Problem 3), Schema_Pressure
    - Definition: AI over-shapes weak evidence to fit destination format

21. **`narrative_summary.md`** - Prose-based reporting
    - Source: RNA_Reorg (Problem 7)
    - Definition: Human-readable summary (contrasted with control artifacts)

22. **`epistemic_humility.md`** - Uncertainty preservation
    - Source: Further_Research (Part 1.1), multiple contexts
    - Definition: Maintaining distinction between what we know vs. think vs. wonder

23. **`first_pass.md`** - Initial classification stage
    - Source: Multiple documents
    - Definition: The semantic typing stage before destination mapping

24. **`second_pass.md`** - Destination placement stage
    - Source: Two_Schema_Model
    - Definition: The representational fit stage after semantic classification

25. **`reusable_workflow.md`** - Generalizable procedure
    - Source: Task_Mode, First_Pass_Taxonomy
    - Definition: A procedure applicable beyond the source case

26. **`one_off.md`** - Case-specific material
    - Source: Multiple documents
    - Definition: Content too specific to a single case to be reusable

27. **`case_note.md`** - Local observation
    - Source: First_Pass_Taxonomy, RNA_Reorg
    - Definition: Observation tied to specific investigation, not generalized

28. **`cross_cutting_concern.md`** - Multi-system truth
    - Source: First_Pass_Taxonomy, Task_Mode
    - Definition: Truth that applies across multiple systems (reliability, security, etc.)

29. **`archive_only.md`** - Non-canonical material
    - Source: Multiple documents
    - Definition: Material that stays in archive, not promoted to canonical docs

30. **`reference_only.md`** - Deep-dive material
    - Source: Multiple documents
    - Definition: Valid material too detailed for core narrative, belongs in Reference

31. **`mode_drift.md`** - Unintentional task shift
    - Source: Task_Mode, RNA_Reorg
    - Definition: When task mode changes but approach doesn't adapt

32. **`ungoverned_mode_mixing.md`** - Implicit stage collapse
    - Source: Skill_Based_Approach
    - Definition: Multiple modes active without explicit separation

---

## Extraction Summary

**Total Concepts**: 18 (4 complete, 14 to create)
**Total Lexicon**: 32 (5 complete, 27 to create)
**Total New Files**: 41 markdown files to create

---

## Next Steps (Phases 4 & 5b)

1. Create all 27 remaining lexicon entries (Phase 4 comprehensive)
2. Create all 14 remaining concept documents (Phase 5b comprehensive)
3. Update QA checklist with comprehensive counts

