# Anti-Hallucination Through Constraint

## Concept

**Anti-hallucination through constraint** is the practice of reducing AI overreach and rhetorical drift by asking narrow, constrained questions rather than broad, open-ended requests.

Constrained questions reduce the room for hallucination, overpromotion, and false certainty.

## The Core Idea

Instead of asking AI to produce polished final output directly, constrain the request to narrow classification tasks that are harder to hallucinate through.

### Broad Request (High Hallucination Risk)
```
Read this investigation folder and write documentation.
```

AI has freedom to:
- Decide what's important
- Determine what's validated
- Choose promotion status
- Invent structure
- Create polished prose

Lots of room for overreach.

### Constrained Request (Lower Hallucination Risk)
```
For each item in this folder:
1. What is the artifact_kind? (Choose from: fact, flow, query, pattern, case_note)
2. What is the evidence_status? (Choose from: code_validated, inferred, hypothesis_only)
3. Is it reusable beyond this case? (Yes/No)
4. Should it be promoted? (Yes/No, with reason)
```

AI has constraints:
- Limited menu of options
- Explicit criteria
- Yes/no decisions
- Required justifications

Less room for overreach.

## Why Constraints Work

### 1. Limited Options Reduce Improvisation
Multiple choice is harder to hallucinate than free-form prose.

"What type of artifact?" from a menu of 10 options is more constrained than "describe this artifact."

### 2. Explicit Criteria Reduce Subjectivity
"Is this code_validated?" (verifiable) is better than "Is this well-supported?" (subjective).

### 3. Staged Questions Prevent Skipping
Asking validation questions before formatting questions makes it harder to skip validation.

### 4. Narrow Scope Reduces Rhetoric
"Does this script work?" is more constrained than "Is this a valuable contribution to the toolkit?"

First is verifiable. Second invites rhetorical elaboration.

### 5. Required Justifications Create Accountability
"Promotion class: promote_to_core. Reason: [required]" forces explicit reasoning rather than silent promotion.

## The Schema-Pressure Connection

Broad requests create schema pressure:
```
"Update the system docs"
```

AI sees:
- Overview section empty → must fill it
- Tutorials section short → needs more content
- Format expects comprehensive coverage → pressure to promote everything

Constrained requests break schema pressure:
```
"Classify these items by artifact_kind and evidence_status.
Only items marked code_validated or empirically_validated are promotable."
```

Constraint prevents format from creating implicit promotion pressure.

## Examples of Constrained vs. Broad

### Example 1: Classification

**Broad**:
```
Summarize what's in this folder
```

AI can say anything. Hard to verify. Easy to over-polish.

**Constrained**:
```
List each file. For each, state:
- artifact_kind: [menu]
- evidence_status: [menu]
- one sentence description
```

Structured output. Verifiable against source. Limited rhetoric.

### Example 2: Validation

**Broad**:
```
Is this documentation accurate?
```

Invites subjective judgment. Hard to verify.

**Constrained**:
```
Compare each claim against code:
- Claim: [exact text from doc]
- Code location: [file:line]
- Match status: [exact match / discrepancy / not found]
If discrepancy: describe difference
```

Explicit comparison. Verifiable.

### Example 3: Promotion

**Broad**:
```
What should be promoted to canonical docs?
```

AI decides criteria. May overp promote.

**Constrained**:
```
For each item:
- evidence_status: [menu]
- IF code_validated OR empirically_validated: eligible
- IF hypothesis_only OR obsolete: reject
- IF eligible AND reusable AND has_owner: promote
- ELSE: archive or reference
```

Explicit rules. Less subjective judgment.

## Not Just Multiple Choice

Constraints aren't just about menus. They're about:
- **Narrow scope**: One question at a time
- **Explicit criteria**: Observable conditions
- **Verifiable answers**: Can be checked against source
- **Required fields**: Can't skip
- **Rejection as option**: "No" is valid answer

## The Classification Pattern

This is why first-pass taxonomies work:

Instead of:
```
Create documentation from this mess
```

Use:
```
Classify each item into taxonomy:
1. artifact_kind: [menu]
2. evidence_status: [menu]
3. primary_owner: [system name]
4. promotion_class: [menu]
5. Justification: [required]
```

Taxonomy constrains the classification task, reducing hallucination surface area.

## When Constraints Are Most Important

### High Risk Contexts
- Heterogeneous inputs
- Mixed quality sources
- Truth-sensitive domains
- Unclear ground truth
- High stakes (operational docs)

### Lower Risk Contexts
- Homogeneous inputs
- Clear source of truth
- Low stakes
- Creative tasks where improvisation is desired

## Common Mistake: Over-Constraining

Constraints can be too tight:
```
Choose artifact_kind from exactly these 47 categories...
```

If menu is too large or too specific, it becomes burdensome without adding value.

Good constraint:
- Limited enough to reduce drift
- General enough to be practical
- Covers common cases
- Has "other" option for exceptions

## The Prompt Engineering Principle

Good prompt engineering often means:
**Replace broad requests with sequences of narrow, constrained questions.**

Not because narrow is always better, but because narrow is **verifiable** and less prone to rhetorical overreach.

## AI's Natural Tendency

LLMs naturally tend toward:
- Completion
- Coherence
- Confident-sounding prose
- Filling gaps
- Smoothing contradictions

Constraints counteract these tendencies by:
- Forcing incomplete answers when data is incomplete
- Requiring explicit uncertainty labels
- Limiting prose generation
- Making gaps visible
- Surfacing contradictions rather than smoothing

## Related Concepts

- **First-pass taxonomy**: Implements anti-hallucination through constrained classification
- **Evidence classification**: Constrains trust evaluation to explicit labels
- **Schema pressure**: What happens when destination format is unconstrained prompt
- **Control artifact**: Explicit structures that constrain AI output
- **Separation of concerns**: Breaking one broad question into many narrow ones
