# Better Prompts Reorganization Scope

## Purpose

This scope defines how to reorganize the `Better Prompts` folder into a more intentional learning structure.

The target structure is not the same as the structure used for system documentation.
This is a different context with a different purpose.

The purpose of this folder is not just to store reference material.
It is to support:
- learning
- retrieval
- conceptual understanding
- reusable thinking patterns
- practical execution

That means the information architecture should reflect how the material is learned and reused, not merely how it was originally produced.

---

# 1. Context And Intent

## Current State

The folder currently contains a set of strong documents, but they are organized mainly by how they were generated during the recent analysis sequence.

Current files:
- `2_Minute_Pre_Prompt_Checklist.md`
- `AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md`
- `First_Pass_Taxonomy_Standard_For_AI_Knowledge_Extraction.md`
- `Further_Research_Topics_For_AI_Knowledge_Extraction_And_Documentation.md`
- `Per_Folder_First_Pass_Extraction_Context_Template.md`
- `RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md`
- `Skill_Based_Approach_to_Knowledge_Coversion.md`
- `Why_A_Common_First_Pass_Taxonomy_Makes_Custom_Formats_Work.md`

This is useful as a creation history, but weaker as a durable learning environment.

## Desired State

The new structure should support four learning-oriented content types:
- a high-level domain document for broad orientation
- flow documents that stitch concepts together in practice
- concept documents for atomic reusable ideas
- a lexicon folder for compact definitions

The structural goal is:
- one clear place for broad orientation
- one clear place for applied synthesis material
- one clear place for atomic reusable conceptual building blocks
- one clear place for short definitions

---

# 2. Target Information Architecture

## Proposed Folder Structure

```text
Better Prompts/
  00_Domain/
    Better_Prompts_Domain.md
  01_Flows/
    AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md
    2_Minute_Pre_Prompt_Checklist.md
    Better_Prompts_Reorganization_Scope.md
    ...additional applied synthesis docs
  02_Concepts/
    first_pass_taxonomy.md
    task_mode.md
    destination_taxonomy.md
    truth_adjudication.md
    ...additional atomic concept docs extracted over time
  03_Lexicon/
    provenance.md
    promotion_rule.md
    control_artifact.md
    schema_pressure.md
    bounded_context.md
    ...additional short definitions
```

## Meaning Of Each Area

### `00_Domain`
This is the orientation layer.
It should answer:
- what this body of knowledge is about
- why it exists
- what major themes govern it
- how the other folders relate
- how to navigate the domain

There should usually be one dominant domain document.

### `01_Flows`
This is the applied movement layer.
These documents should help a reader move through real work by stitching multiple concepts together in practice.

These documents may include:
- practical sequences
- applied walkthroughs
- synthesis across several ideas
- checklists used in context
- examples of how to proceed through a problem

They are not defined by format.
A flow does not need to be a diagram, branching chart, or formal decision tree.

A flow should not merely cite concepts with one-line glosses.
It should bring the concept into the local context, explain why it matters here, and show what it changes about the current task.

This is where a user goes when asking:
- how do these ideas work together in practice?
- how should I move through this kind of work?
- what applied path should I follow?

### `02_Concepts`
This is the reusable conceptual layer.
These documents should be atomic where possible: one main idea, distinction, or model per document.
They should explain:
- one reusable idea
- one distinction
- one model
- one framework
- one abstraction

A concept document should aim to stand on its own outside any one immediate workflow.

This is where a user goes when asking:
- what does this idea mean in general?
- how should I think about this concept?
- what reusable model explains what I saw?

### `03_Lexicon`
This is the prerequisite vocabulary layer.
Each file should be short.
Usually 1-2 paragraphs.
It should define one term cleanly and directly.

If a term naturally wants a page or two of explanation, distinctions, examples, and reuse across many contexts, it is probably a concept, not a lexicon entry.

This is where a user goes when asking:
- what does this term mean?
- what is the precise distinction between two nearby ideas?

---

# 3. Why This Reorganization Is Different From The RNA `_Systems` Structure

This reorganization is a useful test case because it is not the same as the `_Systems` documentation problem.

The `_Systems` structure is primarily a canonical system knowledge architecture.
The `Better Prompts` structure is primarily a learning and thinking architecture.

That means the classification rules differ.

In `Better Prompts`:
- atomic concepts matter more than system ownership
- applied synthesis value matters more than implementation location
- lexicon clarity matters more than full-reference completeness
- flows should contextualize concepts rather than merely point at them

This is precisely why the reorganization should not be done by shallow file moving alone.
It still needs mode awareness.

---

# 4. Scope Of Work

## In Scope

- define the target learning-oriented architecture
- classify each current file by its dominant role
- decide whether a file should be moved as-is, lightly revised, or split
- create the domain document
- create initial lexicon entries
- preserve provenance of original documents during restructuring
- ensure that old documents still survive even if some become source material for more refined destination docs

## Out Of Scope For The First Pass

- rewriting every existing document for ideal style
- exhaustive deduplication across all files
- turning every concept into a lexicon entry immediately
- deleting original material purely because a better summary now exists
- building a full multi-layer publishing system

The first pass should prioritize sound structure and clear routing.
Perfect consolidation can happen later.

---

# 5. Dominant Task Modes In This Project

This project deliberately mixes several modes.
They should be staged explicitly.

## Mode 1: Structural Reorganization
Questions:
- what folders should exist?
- where should each document live?

## Mode 2: Concept Classification
Questions:
- is this document mainly an applied synthesis flow, a concept packet, a lexicon item, or domain-level orientation?

## Mode 3: Light Truth Adjudication
Questions:
- does the current title and placement reflect what the document really is?
- are there cases where one file should be split because it mixes modes too heavily?

## Mode 4: Canonical Integration
Questions:
- what should become the domain doc?
- what should remain intact as a flow doc?
- what should become a concept packet?
- what terms deserve lexicon entries?

## Mode 5: Concrete Execution
Questions:
- what folders/files should be created or moved?
- what minimal edits are required to align the structure?

The project should not collapse all of these into one undifferentiated move step.

---

# 6. Recommended Execution Strategy

## Phase 0: Inventory

Create a file inventory with one row per current document.
For each file, record:
- current filename
- current dominant purpose
- likely target area
- whether it can move as-is
- whether it should be revised
- whether it should be split

## Phase 1: Establish The Destination Structure

Create:
- `00_Domain/`
- `01_Flows/`
- `02_Concepts/`
- `03_Lexicon/`

Do not move everything first and decide meaning later.
The destination structure should exist before migration.

## Phase 2: Classify Existing Documents

For each current file, assign:
- dominant mode
- target folder
- move-as-is / revise / split

Suggested first-pass mapping for the current files:

### Likely `01_Flows`
- `AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md`
- `2_Minute_Pre_Prompt_Checklist.md`
- `Better_Prompts_Reorganization_Scope.md`

These belong in `Flows` not because they are trees or diagrams, but because they help a reader apply multiple ideas together in practice.

### Transitional Or Split Candidates
- `Why_A_Common_First_Pass_Taxonomy_Makes_Custom_Formats_Work.md`
- `RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md`
- `First_Pass_Taxonomy_Standard_For_AI_Knowledge_Extraction.md`
- `Per_Folder_First_Pass_Extraction_Context_Template.md`
- `Skill_Based_Approach_to_Knowledge_Coversion.md`
- `Further_Research_Topics_For_AI_Knowledge_Extraction_And_Documentation.md`

These are better treated as flows, synthesis docs, or source material for future concept extraction rather than as already-finished atomic concept docs.

### Likely `02_Concepts`
- concepts are largely a target-state layer, not a current-state layer
- initial concept docs should be extracted deliberately from the stronger synthesis documents over time

### To Be Created In `00_Domain`
- `Better_Prompts_Domain.md`

### To Be Created In `02_Concepts`
Initial concept targets:
- `task_mode.md`
- `first_pass_taxonomy.md`
- `destination_taxonomy.md`
- `truth_adjudication.md`

These are concept-sized ideas, not lexicon-sized terms.

### To Be Created In `03_Lexicon`
Initial lexicon targets:
- `provenance.md`
- `control_artifact.md`
- `promotion_rule.md`
- `schema_pressure.md`
- `bounded_context.md`

## Phase 3: Create The Domain Document

The domain document should not just repeat the file list.
It should explain:
- what this domain is
- what major problem families it addresses
- how the four layers fit together
- when to read flows vs concepts vs lexicon
- what habits this body of knowledge is intended to teach

This is the conceptual front door.

## Phase 4: Seed The Lexicon

Create a small starting lexicon.
Do not try to make it exhaustive yet.
Start with high-leverage terms that recur across multiple docs.

A good initial target is a small set of high-leverage entries, but only for terms that are truly lexicon-sized. Some ideas that first look like terms may need to be promoted to full concept docs instead.

## Phase 5: Move And Lightly Normalize Documents

Move existing files into their new folders.
Apply only minimal edits needed for:
- title alignment
- cross-reference alignment
- introductory positioning text if necessary

Do not do major rewriting during the same pass unless a file clearly cannot function in its new location without it.

## Phase 6: QA The Structure

Check:
- each document has a clear home
- the domain doc correctly orients the reader
- flow docs truly function as applied synthesis guides
- concept docs are truly conceptual
- lexicon entries are short and definitional
- there is no major confusion between concepts and flows

---

# 7. Mapping Rules

## Rule 1: Classify By Dominant Use, Not Origin

A document should be placed according to how it is meant to be used, not according to how it was created.

## Rule 2: Preserve Strong Documents Intact Unless Splitting Is Necessary

Do not rewrite a good document just to make the reorg feel more complete.

## Rule 3: Flows Should Stitch Concepts Together In Practice

A flow document should help a reader move through real work by applying several ideas together.
It is defined by practical synthesis, not by visual form.
A flow does not need to be a diagram or formal decision tree.
If a file is mainly explanatory or theoretical rather than applied, it belongs in concepts instead.

## Rule 4: Concepts Should Be Atomic Reusable Ideas

A concept document should explain one main reusable distinction, framework, model, or idea.
It should be as atomic as practical.
If a document mainly stitches several ideas together for a practical purpose, it is probably a flow.

## Rule 5: Lexicon Entries Should Be Small And Precise

If a file needs several sections, examples, and multiple competing arguments, it is probably not a lexicon item. It is likely a concept doc.

## Rule 6: Concepts Should Be Treated As A Target Layer

In the current folder, many substantive documents are better treated as flows or synthesis source docs. Do not force them into the `Concepts` folder just because they contain important ideas. Extract atomic concepts deliberately over time.

## Rule 7: Flows Should Contextualize Concepts

A flow should not merely link to a concept and move on.
It should restate the relevant part of the concept in local terms, explain why it matters in this context, and show what it changes about the path through the work.

## Rule 8: Domain Should Orient, Not Duplicate

The domain document should map the territory.
It should not become a dumping ground for all content.

---

# 8. Control Artifacts

This project should use lightweight but explicit control artifacts.

## Required
- file inventory
- mapping table
- move plan
- lexicon seed list
- QA checklist

## Optional But Helpful
- split candidates list
- unresolved classification list
- cross-reference update list

These artifacts prevent the reorganization from turning into an intuitive but unreviewable series of moves.

---

# 9. Acceptance Criteria

This reorganization is successful when:
- the four destination areas exist
- every current file is classified and routed
- the domain doc exists and provides real orientation
- at least one meaningful initial lexicon set exists
- no document is left unplaced without explanation
- the difference between flow, concept, and lexicon is legible in practice
- concepts are treated as atomic target artifacts rather than assumed from current composite docs
- flows contextualize concepts rather than merely listing them
- preserved documents remain available even if later refinement is desired

---

# 10. Failure Modes To Avoid

- moving files by intuition without recording the rationale
- treating all documents as the same content type
- rewriting strong source material unnecessarily
- overfilling the domain doc
- creating lexicon entries that are really concept essays
- treating flows as though they must be diagrammatic or decision-tree shaped
- leaving concepts too composite to be reusable
- making flows into thin link-hubs instead of contextual synthesis docs
- using the final structure before the classification logic is clear
- declaring success based only on folder creation

---

# 11. Example Of A Properly Scoped Prompt For This Project

```text
Reorganize the `Better Prompts` folder into a learning-oriented structure with four areas: Domain, Flows, Concepts, and Lexicon.

Do this in staged form.

Stage 1: inventory the current files and classify each by dominant role.
Stage 2: propose a mapping table showing target folder and whether each file should move as-is, be lightly revised, or be split.
Stage 3: create the destination folders and a domain document.
Stage 4: seed the lexicon with an initial set of short definition files.
Stage 5: move the existing documents into their new homes with minimal necessary edits.
Stage 6: perform a QA pass against the acceptance criteria.

Do not treat all files as the same content type.
Do not heavily rewrite strong existing documents unless a split is clearly necessary.
Use explicit control artifacts during the process.
```

---

# 12. Why This Is A Good Practice Exercise

This project is a useful test because it lets the same principles be applied in a smaller and safer environment.

It exercises:
- mode identification
- classification before placement
- destination-taxonomy discipline
- light control-plane artifacts
- acceptance criteria design
- separation of learning architecture from system documentation architecture

In other words, it is a chance to walk the walk.

---

# 13. Recommended Next Step

The next operational step should be:
- create a file inventory and mapping table before moving anything

That keeps the project aligned with the principles it is meant to embody.
