# AI Task Mode Decision Tree And Prompt Patterns

## Purpose

This document turns the broader theory into a practical operating tool.

Its job is to help answer three questions before starting a new AI-assisted task:

1. What kind of task is this really?
2. What prompting pattern fits that task mode?
3. What control artifacts or QA mechanisms are required?

The aim is to prevent a recurring failure pattern:
- treating very different kinds of work as though they were all the same
- using one prompt style for everything
- discovering too late that the AI needed stronger governance, intermediate representations, or narrower task decomposition

This is meant to be a practical decision aid, not an abstract essay.

---

# Part 1: The High-Level Decision Rule

Before prompting, ask this first:

> Is this mainly a shape problem, a truth problem, a synthesis problem, or an execution problem?

That is the top-level branch.

## Shape Problem

The main question is:
- how should known things be arranged?

Examples:
- reorganizing files
- moving docs into new folders
- applying a new structure to known content

## Truth Problem

The main question is:
- what should be believed, validated, or promoted?

Examples:
- validating docs against code
- extracting truth from investigations
- deciding which findings are canonical

## Synthesis Problem

The main question is:
- how do multiple sources get merged into a coherent whole?

Examples:
- combining overlapping notes
- writing canonical docs from many sources
- distilling recurring lessons from investigations

## Execution Problem

The main question is:
- what concrete change or output needs to be produced?

Examples:
- editing code
- writing a script
- creating a doc file from already-decided content

Many tasks contain multiple modes. The trick is to identify the **dominant first mode**.

That determines how the task should start.

---

# Part 2: The Main Task Modes

## Mode 1: Structural Reorganization

### What It Is

Known objects need to be rearranged into a cleaner structure.

### Typical Inputs
- folders
- files
- repos
- existing documentation sets
- named artifacts with reasonably stable identity

### Typical Risks
- omission
- duplication
- wrong placement
- inconsistent naming
- partial migration

### Best Prompt Pattern

Use:
- explicit target schema
- one-home rules
- inventory before move
- completion checklist
- move log / manifest

### Required Control Artifacts
- inventory list
- move manifest
- destination schema
- verification checklist

### Good Acceptance Criteria
- every input accounted for
- every moved item has one destination
- no dangling references
- no duplicate canonical homes

### Failure Sign
- AI starts summarizing or rewriting instead of moving and reconciling

---

## Mode 2: Validation Against Authority

### What It Is

Claims or docs need to be checked against an authoritative source.

### Typical Inputs
- docs vs code
- docs vs config
- docs vs observed behavior
- migration claims vs current reality

### Typical Risks
- shallow spot-checking
- trusting the doc more than the authority
- incomplete discrepancy tracking
- updating some docs but not all related ones

### Best Prompt Pattern

Use:
- explicit source of truth
- discrepancy report format
- correction rules
- severity labels
- no speculation rule

### Required Control Artifacts
- discrepancy log
- conflict resolution log
- validation report per unit
- changed-files checklist

### Good Acceptance Criteria
- every checked claim ties back to authority
- every discrepancy has disposition
- corrections applied consistently
- residual uncertainty labeled explicitly

### Failure Sign
- AI starts smoothing contradictions instead of recording them

---

## Mode 3: Knowledge Extraction

### What It Is

Mixed source materials need to be turned into extracted knowledge items.

### Typical Inputs
- work folders
- investigation notes
- notebooks
- handoff docs
- scripts
- experimental results
- technical scratch material

### Typical Risks
- promoting noise
- treating a folder as a single unit of truth
- flattening evidence and hypothesis together
- losing provenance
- prematurely archiving source material

### Best Prompt Pattern

Use:
- extract discrete items, not whole folders
- first-pass taxonomy
- evidence status labels
- ownership routing
- promotion rules
- explicit folder outcomes

### Required Control Artifacts
- folder manifest
- extraction manifest
- artifact taxonomy
- evidence labels
- promotion classes

### Good Acceptance Criteria
- every folder inventoried
- every promoted item validated and owned
- every promoted item has provenance
- archive status separated from extraction status

### Failure Sign
- AI says folders were “processed” without item-level accountability

---

## Mode 4: Truth Adjudication

### What It Is

Mixed candidate knowledge must be judged for canonical status.

### Typical Inputs
- extracted findings from many folders
- overlapping claims
- conflicting explanations
- local observations with uneven evidence

### Typical Risks
- overpromotion
- false certainty
- duplicate canonical truths
- unsupported generalization
- unresolved conflicts getting silently harmonized

### Best Prompt Pattern

Use:
- evidence classes
- acceptance/rejection policy
- one primary owner rule
- contradiction handling rules
- “do not promote if validation absent” rule

### Required Control Artifacts
- evidence matrix
- adjudication log
- accepted/rejected item list
- provenance references

### Good Acceptance Criteria
- every accepted item has support level
- every rejected item has a reason
- contradictions are surfaced, not smoothed over
- one canonical owner per promoted truth

### Failure Sign
- polished prose appears before uncertainty is resolved

---

## Mode 5: Canonical Documentation Integration

### What It Is

Validated items need to be mapped into a formal documentation structure.

### Typical Inputs
- extracted items
- accepted claims
- known target schema
- destination docs

### Typical Risks
- forcing items into wrong sections
- bloating overview docs with evidence details
- turning local case notes into generalized tutorials
- duplication across sections

### Best Prompt Pattern

Use:
- map item type to destination section
- preserve one-home rule
- distinguish core docs from reference docs
- consolidate duplicates before writing prose

### Required Control Artifacts
- destination mapping table
- per-system candidate queue
- duplicate check log
- source-to-destination trace

### Good Acceptance Criteria
- each item placed by semantic fit
- core docs remain concise and stable
- evidence-heavy material goes to reference
- cross-references replace duplicate prose

### Failure Sign
- empty sections get filled just because the format expects content

---

## Mode 6: Concrete Implementation / Execution

### What It Is

The knowledge work is already done and now a concrete output needs to be produced.

### Typical Inputs
- clear requirements
- accepted change set
- target code or docs

### Typical Risks
- scope creep
- unreviewed side effects
- changing more than agreed

### Best Prompt Pattern

Use:
- explicit write target
- narrow acceptance criteria
- verification commands/tests
- no extra redesign unless asked

### Required Control Artifacts
- change checklist
- diff review
- test/verification evidence

### Good Acceptance Criteria
- output matches decided scope
- verification completed or limitation stated
- no unrelated collateral changes

### Failure Sign
- AI starts rethinking upstream decisions instead of implementing them

---

# Part 3: Practical Decision Tree

Use this in order.

## Step 1: What Is The Dominant Initial Question?

If the question is:
- “Where should things go?” -> start in `Structural Reorganization`
- “What is actually true?” -> start in `Validation` or `Truth Adjudication`
- “What useful knowledge is in this mess?” -> start in `Knowledge Extraction`
- “How do I fit accepted material into my system?” -> start in `Canonical Documentation Integration`
- “Please make the change” -> start in `Execution`

## Step 2: Are The Inputs Stable Or Heterogeneous?

If inputs are stable and clearly typed:
- you can move faster
- direct mapping may be acceptable

If inputs are heterogeneous and mixed:
- use first-pass taxonomy
- require manifests
- defer final formatting

## Step 3: Is There A Clear Authority Source?

If yes:
- use validation mode
- create discrepancy logs

If no:
- use evidence classes and adjudication rules
- do not pretend authority exists where it does not

## Step 4: Is The Destination Schema Already Strong?

If yes:
- be careful of schema pressure
- avoid direct mapping from messy sources
- use intermediate classification first

If no:
- you may need content modeling first

## Step 5: Is “Done” Easy To Fake?

If yes, you need stronger control-plane artifacts.

Examples where “done” is easy to fake:
- processed folders
- reviewed notes
- summarized docs
- archived work

In these cases, require:
- item-level manifests
- explicit statuses
- acceptance gates

---

# Part 4: Prompt Patterns By Mode

## Pattern A: Structural Reorganization Prompt

Use when:
- source objects are known
- the job is to rearrange and account for them

Prompt skeleton:
- inventory all items first
- map each item to exactly one destination
- log moves explicitly
- do not summarize instead of moving
- report unplaced items separately

## Pattern B: Validation Prompt

Use when:
- there is a clear authority source

Prompt skeleton:
- treat X as source of truth
- compare every claim against X
- record discrepancies explicitly
- do not smooth over conflicts
- update docs only after discrepancy logging

## Pattern C: Knowledge Extraction Prompt

Use when:
- source material is messy and mixed

Prompt skeleton:
- inventory every source folder
- extract discrete items, not whole documents
- assign artifact kind
- assign evidence status
- assign owner
- assign promotion class
- preserve provenance
- do not archive anything before extraction status is explicit

## Pattern D: Truth Adjudication Prompt

Use when:
- many extracted items compete for canonical status

Prompt skeleton:
- assess each item’s support level
- reject unsupported or one-off items from canonical docs
- require one primary owner per accepted truth
- record rejected items with reasons
- flag unresolved contradictions explicitly

## Pattern E: Canonical Integration Prompt

Use when:
- accepted knowledge must be placed into a local format

Prompt skeleton:
- map each accepted item to destination section by semantic fit
- keep core docs concise
- move bulky material to reference
- consolidate duplicates before writing
- preserve source provenance

## Pattern F: Execution Prompt

Use when:
- decisions are already made
- output is concrete

Prompt skeleton:
- implement only the agreed scope
- verify with explicit checks
- do not redesign upstream decisions
- state any unverified areas clearly

---

# Part 5: Required Control Artifacts By Mode

## Structural Reorganization
- inventory
- move manifest
- destination map
- verification checklist

## Validation
- discrepancy report
- conflict log
- correction checklist
- residual uncertainty notes

## Knowledge Extraction
- folder manifest
- extraction manifest
- first-pass taxonomy
- evidence labels
- promotion policy

## Truth Adjudication
- evidence matrix
- accepted/rejected item list
- ownership map
- contradiction log

## Canonical Integration
- section mapping table
- destination candidate queue
- duplicate/consolidation log
- provenance trace

## Execution
- implementation checklist
- verification results
- diff summary

---

# Part 6: Red Flags That Mean You Chose The Wrong Mode

## Red Flag 1
The AI starts writing polished destination docs before classification or validation has happened.

Meaning:
- you likely skipped extraction/adjudication mode

## Red Flag 2
The AI reports “processed” or “handled” without item-level accounting.

Meaning:
- the task probably needed stronger manifests

## Red Flag 3
Archive movement starts functioning as proof of completion.

Meaning:
- extraction and archive states are being conflated

## Red Flag 4
The AI fills every section of the custom format whether or not the source material truly supports it.

Meaning:
- schema pressure is dominating

## Red Flag 5
You cannot tell which claims came from code, which came from tests, and which came from notes.

Meaning:
- evidence mode was never made explicit

## Red Flag 6
Different systems contain the same truth in slightly different wording.

Meaning:
- canonical ownership was not enforced

---

# Part 7: Practical Default Rules

If unsure, use these defaults.

## Default Rule 1
If the source material is heterogeneous, start with extraction, not final formatting.

## Default Rule 2
If truth matters, require evidence labels.

## Default Rule 3
If completion could be faked narratively, require manifests.

## Default Rule 4
If the destination schema is custom and strong, do not map to it first.

## Default Rule 5
If multiple systems are involved, require one primary owner per accepted item.

## Default Rule 6
If the task is large, batch it.

---

# Part 8: Compact Operating Checklist

Before starting a new AI task, answer these:

1. What mode is this primarily?
2. Is the input stable or heterogeneous?
3. Is there a clear source of truth?
4. Do I need a first-pass taxonomy?
5. What control artifacts are required?
6. What counts as done?
7. What are the stop conditions?
8. What must never be promoted automatically?

If you cannot answer those, the prompt is probably underspecified.

---

# Final Compression

If this whole document gets reduced to one operating principle, it is this:

> match the prompt, the workflow, and the control artifacts to the actual task mode, instead of assuming every AI task is just “read some stuff and produce the final output.”

That is the habit that prevents a large share of AI workflow failures.
