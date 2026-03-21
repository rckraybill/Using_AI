# Semantic Identity vs. Representational Fit

## Concept

**Semantic identity** answers "what IS this?" while **representational fit** answers "where should it GO?"

These are two different questions, and semantic identity should be determined before representational fit.

## The Two Questions

### Semantic Identity
What kind of thing is this knowledge artifact?

Examples:
- This is an empirical measurement
- This is a reusable workflow
- This is an architectural constraint
- This is a debugging technique
- This is a one-off case note
- This is a hypothesis

Semantic identity is about the **nature** of the knowledge.

### Representational Fit
Where should this artifact be placed in the documentation structure?

Examples:
- This belongs in Overview
- This belongs in Tutorials
- This belongs in Toolkit
- This should stay in archive
- This needs its own Reference section

Representational fit is about **location and presentation**.

## Why Order Matters

### Identity Before Fit
When you determine semantic identity first:
- You know what evidence supports it
- You know how reusable it is
- You know who should own it
- You can then choose the best representational home

Example flow:
1. Extract item: "Steps to debug timeout issues"
2. Classify: `reusable_workflow` + `empirically_validated`
3. Validate: Confirmed used successfully multiple times
4. Map: Belongs in `04_Tutorials.md`

### Fit Before Identity (Anti-Pattern)
When you jump to placement first:
- Schema creates demand ("Tutorials section needs content")
- Available material gets shaped to fit demand
- Semantic clarity is lost
- One-offs become "tutorials"
- Hypotheses become "architecture facts"

This is schema pressure in action.

## The First Pass / Second Pass Split

This distinction maps directly to the two-schema model:

**First pass** = Semantic identity
- What kind of artifact?
- How trustworthy?
- Who owns it?
- Should it be promoted?

**Second pass** = Representational fit
- Where in the custom format?
- How should it be written?
- What level of detail?

## Examples

### Example 1: Debugging Technique

**Semantic identity**:
- artifact_kind: `debugging_method`
- evidence_status: `empirically_validated` (used successfully 3 times)
- reusability: high (applies to class of timeout issues)

**Representational fit**:
- Option A: `04_Tutorials.md` (if step-by-step procedure)
- Option B: `03_Toolkit.md` (if mainly a query or command)
- Option C: `05_Lenses.md` (if more about pattern recognition than procedure)

Identity determined first. Fit chosen based on identity + doc structure purpose.

### Example 2: Architecture Observation

**Semantic identity**:
- artifact_kind: `architecture_fact`
- evidence_status: `inferred` (reasoned from code structure, not directly stated)
- confidence: medium

**Representational fit**:
- If `code_validated`: Goes in `01_Overview.md` as definitive architecture
- If `inferred`: Either goes in Reference with caveat, or validated first, or marked as inference

Identity (especially evidence status) determines whether it's promotable at all, let alone where.

### Example 3: Script

**Semantic identity**:
- artifact_kind: `query_or_script`
- evidence_status: `code_validated` (exists, works)
- reusability: unclear (used once for migration)

**Representational fit**:
- If reusable: `03_Toolkit.md`
- If one-off: Archive with reference note
- Decision depends on semantic property (reusability), not on destination availability

## The Confusion Pattern

**What goes wrong**: Destination format creates implicit questions that get answered before semantic identity is clear.

Format says: "We need Tutorials content"
Pressure says: "This procedure looks tutorial-ish"
Result: One-off case gets promoted to Tutorial

Better:
1. What is it? (one-off case procedure)
2. Is it reusable? (no, too context-specific)
3. Should it be promoted? (no, archive-only)
4. Representational question never reached

## Identity is Portable, Fit is Local

**Semantic identity travels**: A `reusable_workflow` with `code_validated` status remains that regardless of what documentation system receives it.

**Representational fit is local**: The same workflow might go to:
- `04_Tutorials.md` in the `_Systems` format
- "How-To" section in Diataxis
- "Runbooks" in an operational handbook

Identity is stable. Fit depends on destination schema.

This is why identity should come first: it's the durable classification.

## In Prompt Design

### Bad Prompt
```
Read this investigation folder and update the System docs.
```

Problem: Jumps straight to representational fit without semantic identity.

### Better Prompt
```
1. Extract discrete items from folder
2. Classify each item:
   - What kind of thing is it?
   - How validated is it?
   - Is it reusable?
3. For accepted items:
   Map to appropriate doc sections
```

This separates identity from fit.

## The Bridge Question

The transition question between identity and fit:

**Given what this item IS, where does it best BELONG in this documentation structure?**

Not: "Where can I place this?"
But: "Given its nature, where does it fit?"

## Related Concepts

- **Two-schema model**: Identity is Schema 1, fit is Schema 2
- **First-pass taxonomy**: The framework for determining semantic identity
- **Destination taxonomy**: The framework for representational fit
- **Schema pressure**: What happens when fit pressures identity determination
- **Extract-then-map**: The pattern that separates identity from fit
