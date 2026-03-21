# Control Plane vs. Content Plane

## Concept

In knowledge work, the **control plane** is how the work is governed, while the **content plane** is what is produced.

Many AI workflow failures occur because focus is on the content plane while the control plane remains weak or implicit.

## Definitions

### Content Plane
The actual knowledge artifacts being produced:
- System documentation
- Architecture docs
- Toolkits and tutorials
- Reference materials
- Canonical truths

This is what users see and use.

### Control Plane
The governance mechanisms that ensure quality and accountability:
- State machines (what stage is work in?)
- Manifests (what items were processed?)
- Acceptance gates (what criteria must be met?)
- Validation labels (what evidence supports claims?)
- Stop conditions (what boundaries exist?)
- Branching strategy (how is work isolated?)
- Review checkpoints (where does QA happen?)

This is what ensures the content plane is trustworthy.

## Why This Distinction Matters

### Strong Content, Weak Control
Plans that specify:
- Detailed destination documentation structure (content)
- Custom information architecture (content)
- Beautiful final formatting (content)

But omit:
- How to track extraction status (control)
- What states folders can be in (control)
- What manifests are required (control)
- What acceptance gates must pass (control)

Result: **Beautiful docs that can't be trusted**, because there's no accountability for how they were produced.

### Strong Control, Weak Content
Plans that specify:
- Rigorous state tracking (control)
- Comprehensive manifests (control)
- Multiple QA gates (control)

But provide no guidance on:
- What the documentation should contain (content)
- How to organize knowledge (content)
- What format to use (content)

Result: **Auditable process producing unclear output**. Less common failure mode, but possible.

### Strong Control AND Content
Plans that specify both:
- What docs should look like (content)
- How to ensure they're trustworthy (control)

Result: **Documentation that is both useful and reliable.**

## Control Plane Elements

### State Labels
Explicit statuses for work units:
- Folders: `unreviewed`, `inventoried`, `extracted`, `validated`, `integrated`, `archived`
- Items: `discovered`, `classified`, `validated`, `assigned`, `integrated`, `rejected`

Without state labels, "processed" can mean anything.

### Manifests
Comprehensive lists that make fake completion impossible:
- Folder manifest: every artifact in the folder
- Extraction manifest: every item pulled from folder
- Move manifest: every file relocated
- Promotion manifest: every item elevated to canonical

Without manifests, AI can claim completion narratively.

### Acceptance Gates
Required checkpoints before proceeding:
- "Do not archive until extraction status is explicit"
- "Do not promote without evidence label"
- "Do not integrate before truth adjudication"

Without gates, stages get skipped silently.

### Validation Labels
Evidence classifications that prevent overpromotion:
- code_validated, empirically_validated, inferred, hypothesis_only

Without labels, speculation becomes fact.

### Stop Conditions
Boundaries that prevent overreach:
- "Do not smooth over contradictions"
- "Do not fill empty sections"
- "Do not implement beyond agreed scope"

Without stop conditions, AI drifts toward polish over truth.

## Common Failure Pattern

**Planning focuses on destination format (content) while extraction mechanics (control) remain implicit.**

Example:
- "Extract knowledge from `_Work` and update `_Systems` docs"
- Destination format: well-defined
- Control plane: missing

What's missing:
- How to classify heterogeneous material?
- What evidence labels are required?
- When is a folder "done"?
- How to prevent overpromotion?
- What manifests track progress?

Result: Work proceeds, docs get updated, but quality is unverifiable because control plane is weak.

## How to Strengthen Control Plane

### 1. Explicit State Machines
Define what states exist and what transitions are allowed:
```
Folder states: unreviewed → inventoried → extracted → integrated → archived
```

### 2. Required Artifacts Per Stage
Each stage produces explicit outputs:
- Extraction stage → extraction manifest with items + evidence labels
- Validation stage → validation report with discrepancies
- Integration stage → updated docs + provenance links

### 3. Acceptance Criteria As Gates
Block progression until criteria met:
- Cannot move to integration until validation complete
- Cannot archive until extraction status explicit

### 4. Observable Metrics
Track what can be measured:
- Number of folders in each state
- Number of items extracted vs. promoted
- Percentage with evidence labels
- Discrepancy count and resolution rate

### 5. Review Rhythm
Regular checkpoints:
- Review 5 folders, then checkpoint
- Review manifests before archiving
- QA promotion decisions before integration

## The Anti-Pattern: Summary-Led Governance

When control plane is weak, governance becomes **narrative**:
- "I reviewed the folders"
- "Work is mostly complete"
- "Findings were integrated"

These statements can be true or false, and there's no way to verify.

With strong control plane, governance becomes **observable**:
- Manifest shows 47 items extracted
- State log shows 12 folders in `integrated`, 3 in `validated`
- 41 items have evidence labels, 6 pending
- 35 promoted, 8 archived, 4 rejected

Observable governance is auditable governance.

## Content Plane Without Control Plane

What happens when control is weak:
- Polished docs appear
- Completion is claimed
- But underneath:
  - Unvalidated claims mixed with facts
  - Hypotheses promoted to truths
  - One-offs treated as reusable
  - Duplicate canonical homes
  - Provenance lost
  - Uncertainty erased

The docs **look** complete. They **aren't** trustworthy.

## Control Plane Without Content Plane

What happens when control is strong but content guidance is weak:
- Process is rigorous
- Manifests are comprehensive
- States are tracked
- But:
  - Unclear what should be documented
  - No shared vocabulary for knowledge types
  - Inconsistent organization
  - No guidance on level of detail

The process is **auditable**. The output is **unclear**.

## The Balance

Both planes matter:
- **Content plane**: Defines what good documentation looks like
- **Control plane**: Ensures documentation is actually good

Strong content + weak control = untrustworthy docs
Weak content + strong control = unclear output
Strong content + strong control = reliable documentation

## In Practice

When designing an AI workflow:

**For content plane, define**:
- Destination documentation structure
- Information architecture
- Knowledge types and categories
- What belongs where
- Level of detail expected

**For control plane, define**:
- State machines for work units
- Required manifests
- Acceptance gates
- Validation labels
- Stop conditions
- Review checkpoints
- Metrics to track

## Related Concepts

- **Control artifact**: The tools of the control plane
- **Acceptance gate**: A specific control plane mechanism
- **Manifest**: A control plane artifact
- **Evidence classification**: A control plane requirement
- **State machine**: A control plane structure
- **Destination taxonomy**: A content plane framework
