# Better Prompts Domain

## What This Domain Is About

Better Prompts is a body of knowledge about improving AI-assisted work through systematic prompting practices.

It addresses three core problems:

1. **Mode Confusion**: Treating very different kinds of work as though they were all the same
2. **Schema Pressure**: Forcing messy source material directly into final formats too early
3. **Truth Drift**: Losing track of what is validated, what is inferred, and what is merely hypothetical

This domain exists because these problems create recurring failures in AI-assisted knowledge work, especially when working with complex technical documentation, reorganization projects, or knowledge extraction from heterogeneous sources.

---

## Why This Domain Exists

AI tools like Claude are powerful, but their effectiveness depends heavily on how work is framed and staged.

The wrong prompt pattern leads to:
- polished output that looks complete but is based on unvalidated claims
- files moved without proper accounting
- source material discarded before knowledge extraction is complete
- duplicate truths scattered across multiple canonical locations
- uncertainty smoothed over instead of explicitly tracked

This domain provides reusable patterns, frameworks, and thinking tools to prevent these failures.

---

## Major Themes

### Theme 1: Task Mode Awareness

Different kinds of work require different prompting patterns and control artifacts.

A **structural reorganization** (moving files into folders) needs:
- inventories
- move manifests
- one-home rules

A **knowledge extraction** (pulling insights from messy work folders) needs:
- first-pass taxonomies
- evidence labels
- promotion rules

A **validation task** (checking docs against code) needs:
- clear authority sources
- discrepancy logs
- conflict resolution rules

The core habit: **identify the dominant task mode before prompting**.

### Theme 2: Intermediate Representations

When source material is heterogeneous and the destination format is custom, direct mapping fails.

Use stable intermediate classification layers:
- classify **what** the artifact is (fact, flow, tool, decision, pattern)
- classify **how trustworthy** it is (validated, supported, inferred, hypothesis)
- classify **who owns** it (which system or domain)
- classify **what should happen** to it (promote to core, reference, archive, or reject)

Only after this intermediate classification should content be mapped into final documentation structures.

This prevents:
- schema pressure (forcing content into empty sections just because the format has them)
- overpromotion (treating one-off case notes as general truths)
- lost provenance (not knowing where knowledge came from)

### Theme 3: Control Artifacts

"Done" is easy to fake narratively.

An AI can report that folders were "processed" or notes were "reviewed" without actually producing accountable results.

Use explicit control artifacts to make fake completion impossible:
- **inventories**: every input accounted for
- **manifests**: every move or extraction logged
- **discrepancy logs**: every validation conflict recorded
- **evidence matrices**: every claim tied to support level
- **acceptance/rejection lists**: every promotion decision explained

These artifacts aren't bureaucratic overhead—they are what make large-scale AI-assisted work trustworthy.

### Theme 4: Destination Taxonomy

Content should be classified by **how it will be used**, not by **where it came from**.

In a learning-oriented architecture:
- **Domain** material orients the reader to the whole
- **Flow** material helps readers move through practical work by stitching concepts together
- **Concept** material explains atomic reusable ideas
- **Lexicon** material defines terms precisely and concisely

In a system documentation architecture:
- **Overview** material positions the system in the larger landscape
- **Flows** material shows state machines, lifecycles, data movement
- **Toolkit** material provides queries, commands, and investigation tools
- **Tutorials** material captures proven patterns from real investigations
- **Lenses** material shows recurring patterns, smells, tensions, and decisions
- **Cross-Cutting** material addresses reliability, observability, cost, security

The destination taxonomy should be chosen to match the **use context**, not inherited automatically from source material structure.

---

## How The Four Layers Relate

This domain's knowledge is organized into four layers:

### 00_Domain (Orientation)
Broad conceptual maps.
Read this first to understand what the domain is and how to navigate it.

### 01_Flows (Applied Synthesis)
Practical guides that stitch multiple concepts together for real work.
These show **how to proceed** through different kinds of tasks.

Read flows when you need to:
- decide which prompt pattern fits your task
- understand what control artifacts are required
- see how multiple ideas work together in practice

Flows are not diagrams or formal decision trees—they are contextual synthesis documents that bring concepts into applied settings.

### 02_Concepts (Reusable Ideas)
Atomic conceptual building blocks.
Each concept should be one main idea, distinction, model, or framework.

Read concepts when you need to:
- understand what a specific idea means in general
- see how a model or framework is structured
- learn a reusable thinking pattern

Concepts should be as atomic as practical so they can be recombined in different flows.

### 03_Lexicon (Vocabulary)
Short, precise definitions.
Each entry should be 1-2 paragraphs.

Read the lexicon when you need to:
- clarify what a specific term means
- distinguish between nearby ideas

If a term needs multiple sections and extensive examples, it should probably be promoted to a concept document instead.

---

## Habits This Domain Is Intended To Teach

### Habit 1: Ask "What Mode Is This?" Before Prompting
Not all AI tasks are the same. Identify whether you are reorganizing, extracting, validating, adjudicating, or integrating knowledge before choosing a prompt pattern.

### Habit 2: Use Intermediate Classifications For Messy Sources
Do not map heterogeneous source material directly into final formats. Use first-pass taxonomies to classify artifacts before routing them to destinations.

### Habit 3: Make Truth Status Explicit
Label whether claims are code-validated, empirically validated, document-supported, inferred, or hypothetical. Do not treat all assertions as equally trustworthy.

### Habit 4: Require Control Artifacts When "Done" Is Ambiguous
If completion can be claimed narratively, require manifests, logs, and checklists to make fake completion impossible.

### Habit 5: Separate Extraction From Archiving
Moving files to an archive folder is not the same as extracting knowledge. Extraction status should be explicit and tracked separately from archive status.

### Habit 6: Enforce One Primary Owner Per Promoted Truth
Cross-references are fine. Duplicate canonical truths scattered across multiple systems are not. Every promoted item should have exactly one primary owner.

---

## Navigation Guide

### If You Are About To Start A Substantial AI Task
Read: `01_Flows/2_Minute_Pre_Prompt_Checklist.md`

### If You Need To Choose A Prompt Pattern
Read: `01_Flows/AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md`

### If You Are Working With Heterogeneous Source Material
Read: `01_Flows/First_Pass_Taxonomy_Standard_For_AI_Knowledge_Extraction.md`

### If You Are Reorganizing A Knowledge Base
Read: `01_Flows/Better_Prompts_Reorganization_Scope.md`

### If You Need Case Studies Or Lessons Learned
Read: `01_Flows/RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md`

### If You Need To Understand A Specific Reusable Concept
Check: `02_Concepts/` for atomic models and frameworks

### If You Need A Quick Definition
Check: `03_Lexicon/` for short, precise term definitions

---

## When To Use This Domain

Use Better Prompts knowledge when:
- you are about to start a large-scale AI-assisted project
- you have messy source material that needs to be extracted and canonized
- you need to validate documentation against authoritative sources
- you are reorganizing knowledge bases or documentation structures
- you are building repeatable AI workflows for knowledge work
- you keep getting polished but untrustworthy output from AI tools

---

## What This Domain Is Not

This is not:
- a complete AI prompting guide for all contexts
- a replacement for domain expertise
- a formal academic framework
- a prescriptive methodology that must be followed exactly

This is:
- a practical synthesis of lessons learned from real projects
- a set of reusable patterns and thinking tools
- a collection of habits that prevent common AI workflow failures
- a starting point that can be adapted to your context

---

## Final Principle

If this entire domain compresses to one principle, it is this:

> Match the prompt, the workflow, and the control artifacts to the actual task mode, instead of assuming every AI task is just "read some stuff and produce the final output."

That habit prevents a large share of AI workflow failures.
