# Completion Semantics

## Concept

**Completion semantics** refers to the explicit definition of what "done" means for a work unit, as opposed to using vague terms that can mean many different things.

Without explicit completion semantics, words like "processed," "done," "handled," or "reviewed" can hide vastly different realities.

## The Problem

### Vague Completion Terms

**"Processed"** can mean:
- Read
- Skimmed
- Categorized
- Had one item extracted
- Had all items extracted
- Was moved to archive
- Was fully integrated into canonical docs

**"Done"** can mean:
- Started
- Partially complete
- Awaiting review
- Integrated
- Archived

**"Reviewed"** can mean:
- Glanced at
- Read carefully
- Validated against code
- Had findings extracted
- Was adjudicated for promotion

When completion terms are vague, AI (and humans) can claim completion at any of these points, making actual progress invisible.

## The Solution: Explicit States

Replace vague terms with explicit terminal states.

### For Folders

Instead of "done," use explicit states:
- `unreviewed`: Not yet examined
- `inventoried`: Contents cataloged
- `extracted`: Discrete items pulled out
- `validated`: Items checked for truth
- `integrated`: Validated items placed in canonical docs
- `archived`: Moved to archive (separate from extraction status)
- `obsolete`: No longer relevant
- `active_not_ready`: Still being worked on

### For Extracted Items

Instead of "handled," use explicit states:
- `discovered`: Found but not yet classified
- `classified`: Type and evidence assigned
- `validated`: Evidence verified
- `promoted_to_core`: Integrated into core docs
- `promoted_to_reference`: Integrated into reference docs
- `archived`: Kept in archive only
- `rejected`: Explicitly excluded from canonical docs

## Why Explicit States Matter

### 1. Verifiable Completion
"Is folder X extracted?" is verifiable against extraction manifest.
"Is folder X done?" is not verifiable—depends on what "done" means.

### 2. Prevents Fake Completion
Easy to claim "processed" when only partially complete.
Harder to claim "extracted" without extraction manifest showing items.

### 3. Enables Progress Tracking
Can count: 12 folders `integrated`, 5 `validated`, 3 `inventoried`.
Can't meaningfully count "done" when "done" means different things.

### 4. Surfaces Bottlenecks
If many folders stuck in `validated` state, shows integration is bottleneck.
If everything is just "in progress," can't see where blockage is.

### 5. Supports QA
Can verify: "All items in `promoted_to_core` state have evidence_status = code_validated or empirically_validated"
Can't verify vague "all reviewed items are good."

## Terminal vs. Intermediate States

### Terminal States
Work unit has reached end state:
- `fully_extracted`
- `integrated`
- `archived`
- `obsolete`
- `rejected`

No further action expected.

### Intermediate States
Work unit is in progress:
- `inventoried` (extraction not yet done)
- `extracted` (validation not yet done)
- `validated` (integration not yet done)

Further action expected.

Explicit distinction prevents claiming completion at intermediate state.

## State Machines

Completion semantics work best with explicit state machines showing allowed transitions:

```
Folder States:
unreviewed → inventoried → extracted → validated → integrated → archived
                                                  ↘ rejected → archived
```

State machine makes:
- Current state clear
- Valid next states clear
- Completion criteria for each transition clear

## The Narrative Trap

Without explicit completion semantics, completion becomes **narrative**:

**Narrative completion**:
```
"I reviewed the folders and integrated the findings."
```

Questions this doesn't answer:
- How many folders?
- What does "reviewed" mean?
- How many findings?
- What does "integrated" mean?
- What was rejected?

**Explicit completion**:
```
Folders processed: 15
- 12 in state: `integrated`
- 2 in state: `validated` (integration pending)
- 1 in state: `obsolete` (skipped)

Items extracted: 47
Items validated: 41 (6 pending code check)
Items promoted: 35 (32 to core, 3 to reference)
Items archived: 8
Items rejected: 4 (2 hypothesis_only, 2 one-off)
```

Second version is verifiable. First is not.

## Common Failure: Archive as Completion

**Dangerous pattern**:
Moving folder to archive used as evidence that extraction is complete.

**Why dangerous**:
Archive status (where folder physically is) is separate from extraction status (whether knowledge has been pulled out).

A folder can be:
- Archived but not extracted
- Archived and partially extracted
- Archived and fully extracted

Archive location doesn't tell you extraction status unless extraction status is explicitly tracked.

**Solution**:
Separate states:
- `extraction_status`: [unreviewed / inventoried / extracted / fully_extracted]
- `archive_status`: [active / archived]

Don't conflate physical location with epistemic status.

## Acceptance Gates Based on States

Explicit states enable acceptance gates:

**Gate 1**: Cannot move to `extracted` state without extraction manifest listing items

**Gate 2**: Cannot move to `validated` state without evidence labels on all items

**Gate 3**: Cannot move to `integrated` state without promotion decisions and placement records

**Gate 4**: Cannot move to `archived` state without explicit extraction_status

Gates tie state transitions to verifiable criteria.

## In Control Artifacts

Manifests and logs should track states:

**Folder Manifest**:
| Folder | Current State | Items Extracted | Items Promoted | Items Archived | Items Rejected |
|--------|--------------|----------------|---------------|---------------|---------------|
| Folder_A | integrated | 12 | 10 | 2 | 0 |
| Folder_B | validated | 8 | 0 (pending) | 0 | 2 |

**State Transition Log**:
| Folder | From State | To State | Timestamp | Reason |
|--------|-----------|----------|-----------|--------|
| Folder_A | extracted | validated | 2024-03-15 | All items evidence-checked |
| Folder_A | validated | integrated | 2024-03-16 | 10 items placed in docs |

Makes completion observable and auditable.

## The Operational Definition Principle

Operational definitions: Define terms by observable operations.

**Vague**: "Folder is done"
**Operational**: "Folder is in `integrated` state, meaning: extraction manifest exists, all extracted items have promotion decisions, promoted items are placed in docs with provenance links, archive status recorded."

Operational definitions make completion verifiable.

## When Vague Terms Are Acceptable

For informal, low-stakes work, vague terms are fine:
- "I looked at that"
- "Mostly finished"
- "In progress"

But for large-scale, truth-sensitive, AI-assisted work with accountability requirements, explicit completion semantics are necessary.

## Related Concepts

- **Terminal state**: The explicit end states completion semantics defines
- **Acceptance gate**: The criteria tied to state transitions
- **Control artifact**: The manifestsand logs that track states
- **State machine**: The structure that makes completion semantics explicit
- **Unit of work**: What completion semantics applies to (folder, item, etc.)
