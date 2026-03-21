# Task Mode

## Concept

**Task mode** is the fundamental classification of what kind of work an AI-assisted task primarily involves, independent of the specific domain or tools being used.

Different task modes require different prompting patterns, control artifacts, and acceptance criteria. Treating all AI work as undifferentiated "read some stuff and produce output" leads to systematic failures.

## The Six Primary Task Modes

### 1. Structural Reorganization
**Core question**: Where should things go?

Moving known objects into a cleaner arrangement. Examples: reorganizing files into folders, consolidating documentation structures, renaming and restructuring known repositories.

**Key characteristics**:
- Source and destination are both known
- Success is primarily structural
- Main risks are omission and misplacement

**Required patterns**:
- Explicit destination schema
- Inventories before moves
- One-home rules
- Completion checklists

### 2. Validation Against Authority
**Core question**: What is actually true according to the authoritative source?

Comparing docs or claims against code, configuration, or another clear authority source.

**Key characteristics**:
- Clear source of truth exists
- Task is adjudicative, not creative
- Success depends on comparison accuracy

**Required patterns**:
- Explicit authority source
- Discrepancy logging
- No speculation rules
- Correction procedures

### 3. Knowledge Extraction
**Core question**: What useful knowledge is in this mess?

Reading investigations, experiments, notes, and mixed work artifacts to identify reusable findings.

**Key characteristics**:
- Source materials are heterogeneous
- Not everything is equally trustworthy
- Not everything should be promoted
- No single obvious destination

**Required patterns**:
- First-pass taxonomies
- Evidence labels
- Item-level extraction (not folder-level)
- Promotion rules

### 4. Truth Adjudication
**Core question**: What should be believed and promoted?

Determining which extracted items from mixed sources should become canonical truth.

**Key characteristics**:
- Requires evidence classification
- Demands validation labels
- Must refuse to promote unsupported material

**Required patterns**:
- Evidence matrices
- Acceptance/rejection policies
- One primary owner rule
- Contradiction handling rules

### 5. Canonical Documentation Integration
**Core question**: How do validated items fit into the documentation structure?

Taking already-validated knowledge and mapping it into a stable documentation schema.

**Key characteristics**:
- Must preserve documentation quality
- Must avoid duplication
- Should occur after truth filtering
- Must fit existing information architecture

**Required patterns**:
- Destination mapping tables
- Duplicate consolidation checks
- Semantic fit rules
- Provenance preservation

### 6. Concrete Execution
**Core question**: Please make the change.

Knowledge work is done; a concrete output needs to be produced (code, configuration, specific document).

**Key characteristics**:
- Requirements are clear
- Scope is narrow
- Main risk is scope creep

**Required patterns**:
- Explicit write targets
- Narrow acceptance criteria
- Verification commands/tests
- No upstream redesign

## Why Task Mode Recognition Matters

### Problem: Mode Confusion
When a task shifts from one mode to another (e.g., from structural reorganization to knowledge extraction) but the prompting approach doesn't adapt, the AI continues behaving as though it's still in the original mode. This causes:
- Polished output based on unvalidated claims
- Files moved without proper accounting
- Uncertainty smoothed over instead of tracked
- Truth filtering skipped in favor of structural tidying

### Solution: Explicit Mode Identification
Before prompting, ask: "What mode is this primarily?"

If unsure, look for signals:
- **Heterogeneous inputs** → probably extraction or adjudication, not reorganization
- **Clear authority exists** → validation mode
- **Mixed evidence quality** → adjudication mode needed
- **Already-decided scope** → execution mode

## The Fundamental Recognition Pattern

**Is this mainly a shape problem or a truth problem?**

- **Shape problem**: How should known things be arranged? → Structural reorganization
- **Truth problem**: What should be believed and promoted? → Extraction + Adjudication + Integration

Many failures occur when truth problems are treated as shape problems.

## Mode Transitions

Large projects often move through multiple modes:
1. Start: Structural reorganization (create folder structure)
2. Next: Validation (check docs against code)
3. Next: Knowledge extraction (pull insights from work folders)
4. Next: Truth adjudication (decide what's canonical)
5. Next: Canonical integration (fit validated items into docs)
6. Finally: Execution (make approved changes)

The key skill is recognizing when the mode has shifted and adapting the prompt, control artifacts, and acceptance criteria accordingly.

## Failure Signs By Mode

**Structural reorganization**: AI starts summarizing instead of moving and accounting
**Validation**: AI smooths over contradictions instead of recording discrepancies
**Knowledge extraction**: AI reports folders "processed" without item-level accounting
**Truth adjudication**: Polished docs appear before validation happens
**Canonical integration**: Empty sections get filled just because the schema expects content
**Execution**: AI redesigns upstream decisions instead of implementing them

## Reuse Across Domains

Task mode is domain-independent. Whether you're working with:
- Technical documentation
- Research notes
- Code repositories
- Project artifacts

The same six modes apply. The concept is reusable because it classifies **how you're working**, not **what you're working on**.

## Related Concepts

- **First-pass taxonomy**: The intermediate classification layer used in extraction mode
- **Truth adjudication**: The specific mode for deciding what becomes canonical
- **Schema pressure**: The danger when destination formats influence extraction too early
- **Control artifact**: The tracking documents that prevent mode drift
