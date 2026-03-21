# 2 Minute Pre-Prompt Checklist

## Purpose

Use this before starting a substantial AI task.

The goal is not to design the perfect workflow.
The goal is to avoid starting in the wrong mode.

If you can answer these questions clearly, the task is usually scoped well enough to begin.
If you cannot, stop and tighten the prompt before asking the AI to execute.

---

# The Checklist

## 1. What Is The Primary Task Mode?

Pick the dominant first mode:
- structural reorganization
- validation against authority
- knowledge extraction
- truth adjudication
- canonical integration
- execution

If you are tempted to pick three at once, that usually means the task should be staged.

## 2. What Is The Real Unit Of Work?

Do not answer with something vague like "the folder" or "the docs" unless that is truly the atomic unit.

Possible units:
- file
- folder
- claim
- artifact
- discrepancy
- system
- section
- change set

If the wrong unit is chosen, completion will become ambiguous.

## 3. What Counts As Truth Here?

Identify the authority model:
- code is the source of truth
- runtime evidence is the source of truth
- a specific document is authoritative
- there is no single authority, so evidence classes are needed

If truth matters and no evidence model is named, the prompt is underspecified.

## 4. Are The Inputs Stable Or Heterogeneous?

Stable inputs usually allow direct mapping.
Heterogeneous inputs usually require a first-pass taxonomy.

Signals of heterogeneous input:
- mixed notes, scripts, results, hypotheses, and docs
- uneven quality
- cross-system material
- partial or contradictory conclusions

If the inputs are heterogeneous, do not start with destination formatting.

## 5. What Must Be Preserved Separately From The Final Output?

Examples:
- provenance
- discrepancy logs
- rejected items
- archive-only material
- unresolved questions
- evidence references

If everything is pushed directly into the final output, traceability is lost.

## 6. What Should Never Be Promoted Automatically?

Write this explicitly.

Typical answers:
- hypotheses
- one-off case notes
- unsupported conclusions
- obsolete material
- duplicate explanations
- bulky evidence that belongs in reference only

If this is not stated, overpromotion is likely.

## 7. What Control Artifacts Are Required?

Pick the minimum set that makes fake completion hard.

Examples:
- inventory
- move manifest
- discrepancy log
- extraction manifest
- evidence matrix
- accepted/rejected list
- destination mapping table
- verification checklist

If "done" could be claimed narratively, you need stronger artifacts.

## 8. What Does Done Actually Mean?

Define completion in observable terms.

Examples:
- every input accounted for
- every discrepancy resolved or labeled
- every promoted item has provenance
- every destination file updated and reviewed
- every rejected item recorded with a reason
- tests or validation checks passed

Avoid vague terms like:
- processed
- reviewed
- handled
- organized

## 9. What Are The Stop Conditions?

Examples:
- do not archive before extraction status is explicit
- do not write canonical docs before validation
- do not smooth over contradictions
- do not fill empty sections just because the schema has them
- do not implement beyond the agreed change set

Stop conditions prevent silent mode drift.

## 10. Should This Be One Pass Or Multiple Stages?

Use one pass only if:
- the inputs are stable
- the unit of work is simple
- truth is already established
- destination format is straightforward

Use staged execution if:
- the task mixes discovery, validation, and formatting
- the source material is heterogeneous
- there are many systems or owners
- completion can be faked by polished prose

A good default staged pattern is:
1. inventory
2. classify
3. validate
4. route
5. integrate
6. verify

---

# Fast Decision Rule

If the task involves messy source material, uncertain truth, and a strong destination format, do not ask for the final format first.

Use:
1. first-pass extraction
2. validation and adjudication
3. destination mapping

---

# 30 Second Version

Before prompting, ask:

1. What mode is this really?
2. What is the unit of work?
3. What is the source of truth?
4. Are the inputs messy enough to need a first-pass taxonomy?
5. What artifacts make fake completion impossible?
6. What should never be promoted automatically?
7. What does done mean in observable terms?

If those answers are fuzzy, the AI will usually drift.

---

# Final Rule

If a task mixes multiple modes, do not rely on one broad prompt unless you have explicitly staged the modes and defined what artifact each stage must produce.

That one habit prevents a large share of avoidable AI failures.
