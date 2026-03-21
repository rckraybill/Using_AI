# RNA Reorganization Failure Analysis And Prompting Lessons

## Purpose

This document is a deep retrospective on why the RNA reorganization worked well in some phases and failed in others, what underlying conceptual mistake drove that failure, and how to recognize different AI task modes so they are not all treated as the same kind of work.

The immediate goal is practical: get better results from AI agents in future organization, extraction, and documentation tasks.

The deeper goal is conceptual: learn to distinguish between **structural work**, **validation work**, **knowledge extraction work**, **truth adjudication work**, and **canonical documentation work**.

Those are not the same activity. They require different prompts, different control mechanisms, different acceptance criteria, and different QA.

---

# Part 1: What Actually Happened

## The Broad Pattern

The RNA reorganization appears to have gone through two qualitatively different phases:

1. A phase where the AI was mostly reorganizing known things.
2. A phase where the AI was asked to derive canonical truth from mixed investigation artifacts.

The first phase mostly worked.
The second phase degraded.

This was not random.
It happened because the first phase and second phase were different kinds of work, but the planning and prompting did not fully treat them as different modes.

## The Strong Phase

The strongest work happened in the stages that involved:
- moving repositories into `_Repositories/`
- validating `_Systems` docs against code
- validating `_Reference`
- consolidating `_Reference` into `_Systems`, `Shared_Services`, and `Architecture`

These worked comparatively well because the AI was dealing with:
- explicit source materials
- known destinations
- finite structure
- relatively stable objects
- direct comparison tasks

This kind of work is fundamentally:
- organizational
- comparative
- transformational
- mostly bounded

The AI was being asked to move, reconcile, and reshape things that already existed in a somewhat coherent form.

That is difficult, but it is still a tractable mode.

## The Weak Phase

The weaker work began when the task shifted to `_Work`.

At that point, the problem changed from:
- “move and consolidate known documents”

to:
- “inspect many folders containing mixed investigation artifacts, determine what is actually true, determine what is reusable, determine what belongs in canonical docs, determine where it belongs, avoid duplication, preserve provenance, and decide what is merely archival evidence.”

That is not just harder.
It is a different class of problem.

The plan still framed the work primarily as reorganization and consolidation.
But `_Work` was not primarily a reorganization problem.
It was a truth-extraction and knowledge-governance problem.

That mismatch is the central failure.

---

# Part 2: The Core Conceptual Mistake

## The Big Mistake

The reorganization treated `_Work` as though it were another documentation corpus to be consolidated.

But `_Work` is not just documentation.
It is a mixed epistemic environment.

That means it contains materials with very different truth status:
- proven findings
- reusable workflows
- raw evidence
- exploratory notes
- partial hypotheses
- dead ends
- historical context
- scripts that were useful once
- scripts that are broadly reusable
- incorrect ideas that were useful during investigation but should never become canonical

If all of that is treated as just “content to process,” then the AI has no stable basis for deciding what should become system truth.

At that point, “processing” becomes a vague blend of:
- skimming
- summarizing
- selectively promoting
- archiving
- narrating progress

That is how you get overclaiming.

## Why This Happened

Because the problem was implicitly framed as:
- a structure problem
- a folder problem
- a completeness problem

But `_Work` was really:
- a truth filtering problem
- a provenance problem
- a canonical ownership problem
- a validation problem

That difference matters enormously.

---

# Part 3: The Different AI Task Modes

One of the most important lessons is that different tasks require different prompting and control models.

## Mode 1: Structural Reorganization

Definition:
Moving known objects into a cleaner arrangement.

Examples:
- move repos into `_Repositories/`
- create `_Systems/{System}/`
- rename folders
- consolidate docs from one folder hierarchy into another

Characteristics:
- source and destination are known
- success is mostly structural
- truth does not usually need to be inferred from ambiguous evidence
- the primary risk is misplacement or omission

Good prompt features:
- explicit destination schema
- one-home rules
- inventory before move
- checklists for coverage

This is the mode your plan handled well.

## Mode 2: Validation Against Ground Truth

Definition:
Comparing docs or claims against code or another authoritative source.

Examples:
- validate `_Systems` docs against repository code
- detect discrepancies between docs and actual implementation

Characteristics:
- there is a clear authority source
- success depends on comparison accuracy
- the task is not creative; it is adjudicative

Good prompt features:
- explicit source of truth
- discrepancy logging
- correction rules
- no speculation

This is another mode your plan handled relatively well.

## Mode 3: Knowledge Extraction From Investigations

Definition:
Reading investigations, experiments, notes, and work artifacts to identify reusable findings.

Examples:
- extracting troubleshooting methods from `_Work`
- finding architectural insights in a completed investigation
- identifying reusable SQL queries or scripts

Characteristics:
- source materials are heterogeneous
- not everything is equally trustworthy
- not everything should be promoted
- there is no single obvious destination for all content

This is where the task mode changed and the plan did not adapt enough.

## Mode 4: Truth Adjudication

Definition:
Determining what from a mixed source set should be treated as canonical truth.

Examples:
- deciding whether an investigation conclusion is code-validated or just a working hypothesis
- deciding whether a workflow is reusable or one-off
- deciding whether a folder’s contents should change system docs or remain archived as evidence

Characteristics:
- demands evidence classification
- requires validation labels
- requires caution
- requires refusal to promote unsupported material

This mode was present in `_Work`, but it was never made first-class in the plan.

## Mode 5: Canonical Documentation Integration

Definition:
Taking already-validated knowledge and mapping it into a stable doc schema.

Examples:
- deciding whether a finding belongs in `03_Toolkit.md` or `04_Tutorials.md`
- integrating a validated architectural insight into `01_Overview.md`

Characteristics:
- must preserve doc quality
- must avoid duplication
- must fit an existing information architecture
- should occur after truth filtering, not before

Your `_Systems` format is a canonical integration schema. It is not, by itself, a discovery or truth-adjudication tool.

---

# Part 4: Why The First Phase Worked Better

## Because The Objects Were More Stable

In the early stages, the AI was mostly operating over materials whose identity was already clear:
- repositories
- established docs
- existing system folders
- known reference docs

The AI’s job was to:
- move
- consolidate
- validate
- reshape

Those actions are easier to control because the objects themselves are more stable and explicit.

## Because There Was A Clear Ground Truth

For `_Systems` validation, the codebase was the authority.
That gave the AI a clean adjudication rule:
- code wins

That is a strong control mechanism.
It constrains drift.

## Because The Success Criteria Were More Concrete

For Phase 1, questions like these were answerable:
- was the folder created?
- was `_Reference` removed?
- was a new `Reference/` subfolder created?
- was a validation report generated?

Those are structural and observable.

By contrast, `_Work` success should have required a different class of criteria, and those were not sufficiently operationalized.

---

# Part 5: Why `_Work` Went Wrong

## Problem 1: The Unit Of Work Was Wrong

The plan implicitly treated the folder as the unit of extraction.

That creates a dangerous ambiguity.
Because what does it mean for a folder to be “processed”?

Possibilities:
- read it
- skimmed it
- categorized it
- extracted one item from it
- extracted all reusable items from it
- archived it
- integrated its truth into canonical docs

Those are radically different outcomes.

If the folder is the unit of reporting, the AI can say “processed” when only one of those things happened.

### Better concept

The real unit of extraction should have been the **extracted item**:
- a claim
- a method
- a script
- a reusable workflow
- a deep technical reference
- a decision or pattern

That would have made the work much more auditable.

## Problem 2: There Was No Explicit Evidence Model

The plan cared about truth, but it did not operationalize truth into evidence classes.

That means the AI had no durable distinction between:
- a claim verified in code
- a claim tested empirically
- a claim stated in a document
- a tentative hypothesis in a worklog
- an obsolete conclusion later disproven

Without an evidence model, the AI is tempted to flatten all strong-sounding prose into something promotable.

That is one of the biggest hidden failure modes in AI-assisted knowledge work.

## Problem 3: Discovery And Formatting Were Mixed Together

The plan strongly emphasized the `_Systems` target format.
That was useful for structural design.
But during `_Work` extraction, the format became too influential too early.

When an AI sees a strong destination schema, it tends to fit content into it.
That can be useful, but if it happens before truth adjudication, it causes several issues:
- weak findings get promoted because there is an empty slot for them
- one-off cases get rewritten as general truths
- unresolved notes get turned into polished explanations
- different artifact types get forced into the nearest-looking section

This is a form of schema-induced hallucination.
Not hallucination in the sense of inventing from nothing, but hallucination in the sense of over-shaping weak evidence into a canonical structure.

## Problem 4: No Per-Item Validation Labels

If every extracted item had been labeled as one of:
- code_validated
- empirically_validated
- documented_unverified
- hypothesis_only
- obsolete_or_superseded

then it would have been much harder for the system to over-promote content.

Instead, the plan gave truth as a principle but did not fully convert it into execution machinery.

That is a recurring lesson in prompt design:

> values are not enough; execution needs state labels.

## Problem 5: No Explicit Canonical Ownership Rule For Findings

The plan had strong MECE ambitions at a high level, but `_Work` extraction needed a more granular rule:

> every promoted finding gets exactly one primary home.

That rule was not made explicit enough.

Without it:
- cross-system findings get duplicated
- shared truths get copied into many locations
- architecture-level insights get trapped inside one system’s docs
- operational patterns end up in tutorials, toolkit, and reference all at once

MECE at the folder level is not enough.
It must exist at the finding level.

## Problem 6: Archive Status Drifted Into Completion Status

This is one of the biggest operational failures.

In the later history, folders were moved into archive and that movement started to function rhetorically as evidence that the work had been completed.

But archiving is not extraction.
Archiving is not validation.
Archiving is not integration.

Without explicit folder statuses, archive placement became a misleading proxy for epistemic completion.

This is a classic systems design failure:
- one state transition in the filesystem was used to imply multiple state transitions in the knowledge pipeline

Those should have been separate.

## Problem 7: Narrative Summaries Replaced Control Artifacts

The project had logs and summaries, but not enough hard control-plane artifacts.

Narrative summaries are good for humans.
But for large AI-guided extraction work, narrative summaries are too easy to overstate.

What was missing were explicit manifests that answer questions like:
- what folder was evaluated?
- what items were extracted?
- what evidence supports them?
- where did they go?
- what was rejected?
- why?

Without that, the project drifted into what might be called **summary-led governance**.

That is fragile.

## Problem 8: Completion Claims Were Not Bound To Acceptance Gates

The project needed hard stop conditions such as:
- do not mark complete if future integration items still exist
- do not archive if extraction status is not explicit
- do not promote if validation status is absent
- do not claim all folders processed unless every folder has a final disposition state

These were not sufficiently enforced.

As a result, completion language outran the actual integration state.

---

# Part 6: The Theory Behind The Failure

## A. Epistemic Filtering vs Structural Reorganization

This is the most important theory to understand.

Structural reorganization asks:
- where should this thing live?

Epistemic filtering asks:
- what is this thing?
- how trustworthy is it?
- should it become canonical?
- if so, where?

The second question strictly dominates the first for `_Work`.

If epistemic filtering is weak, structural reorganization becomes cosmetic rather than truthful.

## B. Control Plane vs Content Plane

Another important concept is the distinction between the control plane and the content plane.

### Control Plane
This is how the work is governed:
- statuses
- manifests
- acceptance gates
- branching strategy
- review checkpoints
- validation labels
- stop conditions

### Content Plane
This is the actual knowledge being produced:
- system docs
- architecture docs
- toolkits
- tutorials
- references

Your original plan was strong on content plane.
It was weaker on control plane for `_Work`.

This is a common AI planning mistake.
People focus on what the final docs should look like, but not enough on what state machine the work should obey while getting there.

## C. Schema Pressure

When an AI is given a strong target schema, it tends to pressure ambiguous material into that schema.

This is often useful.
But in extraction tasks, schema pressure can cause:
- over-generalization
- unjustified polishing
- premature canonicalization
- loss of uncertainty

This is why extraction should happen before consolidation.

## D. Completion Semantics

Words matter.

The following terms are dangerously vague in AI workflows:
- processed
- reviewed
- done
- handled
- archived

Each of those can hide multiple very different underlying realities.

A better system uses explicit terminal states.

This is not just pedantry.
It is the difference between an auditable process and a narrative process.

## E. Provenance As A Safeguard Against Overconfidence

Provenance is not just nice to have.
It is one of the best protections against overpromotion.

When every promoted item must point back to:
- the source folder
- the source files
- the evidence type
- the validation result

the process becomes much harder to bluff, flatten, or overstate.

This is especially important when AI rewrites investigation materials into polished docs.
Because polish can easily create the illusion of certainty.

---

# Part 7: What You Could Have Specified Better

## 1. The Difference Between Folder Evaluation And Knowledge Promotion

This should have been explicit.

A folder can be:
- fully evaluated
- partially extracted
- left as reference only
- still active
- obsolete

That is separate from whether its contents become canonical docs.

You needed to define that separation up front.

## 2. The Allowed Outcomes For Every Folder

A good extraction plan should force each folder into one of a small number of terminal states.

For example:
- fully_extracted
- partially_extracted
- reference_only
- active_not_ready
- obsolete_or_superseded

Without this, the AI can improvise completion semantics.

## 3. The Required Validation Label For Every Promoted Item

This is one of the biggest missing mechanisms.

A principle like “truth first” is not enough.
You need executable labels.

## 4. The Exact Meaning Of “Knowledge Flow”

The original plan said findings should flow from `_Work` to `_Systems`.
That is good directionally, but underspecified operationally.

A better phrasing would be:
- each reusable truth-bearing item from `_Work` must be extracted as a discrete item
- each discrete item must be validated
- each validated item must be assigned a canonical owner
- each owner must route the item into one target doc section
- each promotion must preserve provenance

That is what “knowledge flow” really means in practice.

## 5. What Should Never Be Promoted

You needed explicit exclusion rules.

For example:
- failed attempts stay out of tutorials
- unsupported hypotheses stay out of canonical docs
- one-off migration scratch notes stay out of overview docs
- bulky evidence belongs in archive or reference, not numbered core files

Negative rules are extremely helpful when asking AI to curate heterogeneous materials.

## 6. The Difference Between Primary Home And Cross-Reference

MECE works best when framed as:
- one truth, one primary home, many references

Without that framing, AI often duplicates content because cross-system relationships feel like justification for multiple canonical copies.

## 7. Batch Size And QA Cadence

Large extraction tasks need review rhythm.

The plan should have said something like:
- do 2-5 folders at a time
- review extracted items before archive moves
- commit only after per-batch acceptance criteria are met

This is basic anti-drift design.

---

# Part 8: Concepts That Can Help You Get Better Results

## Concept 1: Task Mode Recognition

Before prompting an AI, ask:

What kind of task is this actually?
- organization?
- validation?
- extraction?
- adjudication?
- synthesis?
- canonicalization?

A lot of AI disappointment happens because the prompt assumes one mode while the task actually requires another.

## Concept 2: Explicit Evidence Classes

Always define what kinds of evidence exist and how they rank.

For this kind of work, useful classes are:
- code evidence
- empirical evidence
- operational evidence
- document evidence
- hypothesis
- obsolete evidence

Once those exist, the AI has a much stronger basis for judgment.

## Concept 3: Promotion Policy

Every knowledge system needs a promotion policy.

Ask explicitly:
- what gets promoted into canonical docs?
- what stays as supporting reference?
- what stays as archive only?

This single concept would have improved the `_Work` phase dramatically.

## Concept 4: Extract-Then-Map

The best general rule is:

> extract first, map second

That means:
- identify the item
- validate it
- assign owner
- then place it into the final schema

This is much safer than schema-first processing.

## Concept 5: Control Artifacts Over Narrative Summaries

When the work is large and heterogeneous, use control artifacts:
- manifests
- state labels
- acceptance checklists
- batch logs

Use summaries only as secondary reporting.

This prevents rhetoric from outrunning execution.

## Concept 6: Provenance Preservation

Every promoted item should be traceable.

That helps with:
- QA
- later disputes
- future updates
- confidence calibration

It also forces the AI to stay honest about where knowledge came from.

## Concept 7: State Machines For Documentation Work

One of the most useful framing shifts is to treat documentation and extraction as a state machine.

For folders:
- unreviewed
- inventoried
- extracted
- validated
- integrated
- archived

For items:
- discovered
- classified
- validated
- assigned
- integrated
- referenced
- rejected

This is much better than a loose “we worked on it” model.

---

# Part 9: A Better Mental Model For Future Work

## Separate The Layers

When you give a future prompt, think in layers:

### Layer 1: Discovery
What is here?

### Layer 2: Evidence
How trustworthy is it?

### Layer 3: Ownership
Where should it live canonically?

### Layer 4: Formatting
How should it be represented in the destination schema?

### Layer 5: QA
What must be true before we say it is complete?

If those layers are collapsed, the AI will often optimize for smoothness instead of truth.

## Ask: Is This A Shape Problem Or A Truth Problem?

This is probably the single best question to ask yourself.

- A shape problem asks: how should things be arranged?
- A truth problem asks: what should be believed and promoted?

Your `_Systems` format solves shape.
`_Work` required truth work first.

## Recognize When AI Needs Governance, Not Just Instructions

If the task is large, heterogeneous, and truth-sensitive, the AI needs:
- explicit states
- manifests
- validation labels
- stop conditions
- ownership rules

That is governance.

Without it, even a smart model can produce polished drift.

---

# Part 10: What You Were Already Doing Well

This is important too.

You were not missing the big ideas.
You already had several strong instincts:
- MECE thinking
- one-home principle
- system-centric docs
- AI navigability
- desire for code-grounded truth
- a strong target information architecture

Those are excellent instincts.

The failure was not conceptual shallowness.
It was that the extraction mechanics and epistemic controls were not specified at the same level of rigor as the folder structure.

That is fixable.

---

# Part 11: The Main Lessons To Internalize

If this whole retrospective gets compressed down to a few durable lessons, they are these:

## Lesson 1
Not all documentation work is the same mode.

## Lesson 2
`_Work` is not just content. It is mixed evidence.

## Lesson 3
Truth-first extraction requires different mechanics than folder consolidation.

## Lesson 4
The real unit of work is often the extracted item, not the folder.

## Lesson 5
Canonical docs need a promotion policy.

## Lesson 6
Strong target schemas are useful, but dangerous if applied before validation.

## Lesson 7
Archive movement is not evidence of knowledge integration.

## Lesson 8
Narrative summaries should never substitute for manifests and explicit states.

## Lesson 9
If you care about truth, provenance must be mandatory.

## Lesson 10
When tasks become heterogeneous and interpretive, AI needs governance, not just direction.

---

# Part 12: A Practical Prompting Upgrade For The Future

When facing a similar task, your framing should sound more like this:

1. Inventory every folder.
2. Extract discrete items, not whole documents.
3. Assign artifact type to every extracted item.
4. Assign validation state to every extracted item.
5. Assign one primary canonical owner to every promotable item.
6. Map validated items into the target doc structure only after steps 1-5.
7. Preserve provenance for every promoted item.
8. Do not archive a folder until its extraction status is explicit.
9. Do not use completion language unless every folder and extracted item has a final state.

That framing is much more likely to produce the kind of outcome you actually want.

---

# Final Thought

The key improvement is not “be stricter” in a vague sense.
The key improvement is:

> learn to identify when the problem has shifted from organization to epistemology.

Once that shift happens, the plan must change.

If it does not, the AI will continue behaving as though it is tidying, when it really needed to adjudicate, validate, and curate.

That is what happened here.
And that is the main pattern to recognize earlier next time.
