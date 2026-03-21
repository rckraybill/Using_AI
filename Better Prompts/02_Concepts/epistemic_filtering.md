# Epistemic Filtering

## Concept

**Epistemic filtering** is the process of determining what knowledge is trustworthy enough to become canonical, as distinct from merely organizing where things should be placed.

Epistemic filtering asks truth questions. Structural organization asks placement questions.

## The Core Distinction

### Structural Reorganization Asks
- Where should this thing live?
- How should folders be arranged?
- What is the right information architecture?

### Epistemic Filtering Asks
- What **is** this thing?
- How **trustworthy** is it?
- Should it **become canonical**?
- If so, **where**?

The second set of questions strictly dominates the first when working with heterogeneous source material.

## Why This Distinction Matters

### The Failure Pattern
Work folders contain mixed epistemic material:
- Validated facts
- Empirical observations
- Working hypotheses
- Dead ends
- Obsolete conclusions
- Speculative notes
- Proven workflows
- One-off workarounds

If all of this is treated as just "content to organize," there's no stable basis for deciding what should become system truth.

Structural thinking says: "Put this in the Architecture folder"
Epistemic thinking says: "Is this validated enough to document as architecture?"

### The Consequence
When epistemic filtering is weak but structural organization is strong, you get:
- Well-organized documentation
- That contains unvalidated claims
- Mixed with validated truths
- With no way to distinguish

The structure **looks** good. The content isn't **trustworthy**.

## Epistemic Filtering vs. Structural Organization

| Dimension | Structural Organization | Epistemic Filtering |
|-----------|------------------------|---------------------|
| **Primary question** | Where does it go? | What is it, really? |
| **Success metric** | Everything has a place | Only validated truths promoted |
| **Main risk** | Misplacement, omission | Overpromotion, false certainty |
| **Control artifact** | Inventory, move manifest | Evidence labels, validation reports |
| **Failure mode** | Lost files, wrong folders | Hypotheses become facts |
| **When it matters** | Known, stable objects | Mixed, uncertain evidence |

## When Each Dominates

### Structural Organization Dominates When
- Objects are known and stable (established docs, repositories)
- Truth status is already settled
- The problem is genuinely about arrangement
- Sources are homogeneous and clean

Examples:
- Moving repos into `_Repositories/` folder
- Consolidating `_Reference` into `_Systems` (if already validated)
- Renaming and restructuring known documentation

### Epistemic Filtering Dominates When
- Source material is mixed and messy
- Truth status is uncertain
- Evidence quality varies
- The problem is determining what to believe and promote

Examples:
- Extracting knowledge from `_Work` folders
- Deciding what investigation conclusions are reusable
- Determining which findings should become canonical docs

## The RNA Reorganization Lesson

The RNA reorganization worked well in early phases (structural work on stable objects).

It degraded in later phases because the task shifted from **structural** to **epistemic**, but the approach didn't adapt.

Quote from the retrospective:
> "The reorganization treated `_Work` as though it were another documentation corpus to be consolidated. But `_Work` is not just documentation. It is a mixed epistemic environment."

When the mode shifted from "where should these docs go?" to "what from these investigations is true enough to promote?", epistemic filtering should have become the primary concern.

## Implementing Epistemic Filtering

### 1. Evidence Classification
Label every extracted item:
- code_validated
- empirically_validated
- document_supported
- inferred
- hypothesis_only
- obsolete

This is the foundation of epistemic filtering.

### 2. Promotion Policy
Define what evidence level is required for canonical status:
- core_docs: requires `code_validated` or `empirically_validated`
- reference: requires validation or clear marking as inference
- archive_only: everything else

### 3. Truth Adjudication Mode
Recognize when the task requires adjudication, not just placement:
- Multiple competing claims → adjudicate
- Uncertain evidence → validate before promoting
- Mixed quality → filter

### 4. Rejection as a Feature
Epistemic filtering means saying "no" to weak material:
- Hypotheses stay out of canonical docs
- One-offs stay in archive
- Unverified claims get validated or rejected

Rejection is not failure. It's quality control.

## Epistemic Filtering in First-Pass Taxonomy

The four-dimension model supports epistemic filtering:

1. **Artifact kind**: What type of knowledge?
2. **Evidence status**: How trustworthy? ← Epistemic
3. **Scope and ownership**: Who owns? ← Structural
4. **Promotion class**: What should happen? ← Epistemic + Structural

Dimensions 2 and 4 are explicitly epistemic. They force truth questions before placement questions.

## The Cosmetic vs. Truthful Distinction

**Cosmetic reorganization**: Files moved, folders renamed, structure improved, but no truth filtering occurred.

**Truthful reorganization**: Structure improved AND weak material filtered out, validated material promoted, evidence preserved.

If epistemic filtering is weak, reorganization becomes cosmetic rather than truthful, no matter how good the structure looks.

## Common Patterns

### Pattern 1: Folder as Epistemic Unit (Wrong)
Treating the entire folder as uniformly true or uniformly false.

**Better**: Item-level epistemic evaluation. One folder may contain validated facts, working hypotheses, and obsolete notes.

### Pattern 2: Polish as Proxy for Truth (Wrong)
Well-written prose assumed to be validated.

**Better**: Evidence labels independent of writing quality.

### Pattern 3: Archive as Trash (Wrong)
Archiving seen as discarding.

**Better**: Archive preserves evidence and context; epistemic filtering determines what gets promoted FROM archive.

## Related Concepts

- **Truth adjudication**: The task mode focused on epistemic filtering
- **Evidence classification**: The mechanism for epistemic filtering
- **Promotion policy**: The rules that implement epistemic filtering
- **Control plane vs. content plane**: Epistemic filtering is control plane
- **Two-schema model**: Separates epistemic classification from structural placement
