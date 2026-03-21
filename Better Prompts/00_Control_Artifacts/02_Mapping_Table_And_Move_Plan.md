# Mapping Table and Move Plan

## Stage-by-Stage Execution Plan

### Stage 2: Create Destination Structure ✓ (This stage)

Create folders:
- `00_Domain/`
- `01_Flows/`
- `02_Concepts/`
- `03_Lexicon/`
- `00_Control_Artifacts/` (for project tracking)

### Stage 3: Create Domain Document

**File to create**: `00_Domain/Better_Prompts_Domain.md`

**Content should cover**:
- What this domain is about (AI prompting, knowledge extraction, documentation)
- Why it exists (improve AI interaction effectiveness)
- Major themes (task modes, taxonomies, knowledge conversion)
- How the four layers relate
- Navigation guide

### Stage 4: Seed the Lexicon

**Files to create**:

| Filename | Term Definition | Source Context |
|----------|----------------|----------------|
| `provenance.md` | Tracking where knowledge originated | Used across taxonomy and reorg docs |
| `control_artifact.md` | Explicit tracking documents for projects | From scope and reorg lessons |
| `promotion_rule.md` | When to elevate content to canonical status | From taxonomy standards |
| `schema_pressure.md` | Forces that shape information architecture | From reorganization contexts |
| `bounded_context.md` | Clear boundaries for term/concept meaning | From domain modeling discussions |

### Stage 5: Move Flow Documents

**Direct moves (as-is)**:

| Source | Destination | Notes |
|--------|-------------|-------|
| `2_Minute_Pre_Prompt_Checklist.md` | `01_Flows/` | No edits needed |
| `AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md` | `01_Flows/` | No edits needed |
| `Better_Prompts_Reorganization_Scope.md` | `01_Flows/` | No edits needed |
| `Further_Research_Topics_For_AI_Knowledge_Extraction_And_Documentation.md` | `01_Flows/` | No edits needed |
| `Per_Folder_First_Pass_Extraction_Context_Template.md` | `01_Flows/` | No edits needed |
| `RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md` | `01_Flows/` | No edits needed |
| `Skill_Based_Approach_to_Knowledge_Coversion.md` | `01_Flows/` | No edits needed |
| `Why_A_Common_First_Pass_Taxonomy_Makes_Custom_Formats_Work.md` | `01_Flows/` | No edits needed |
| `First_Pass_Taxonomy_Standard_For_AI_Knowledge_Extraction.md` | `01_Flows/` | Move as-is, will extract concept later |

### Stage 5b: Extract Initial Concepts

**Files to create** (extracted from flows):

| Filename | Extract From | Focus |
|----------|-------------|-------|
| `task_mode.md` | `AI_Task_Mode_Decision_Tree_And_Prompt_Patterns.md` | The concept of task mode as a reusable distinction |
| `first_pass_taxonomy.md` | `First_Pass_Taxonomy_Standard_For_AI_Knowledge_Extraction.md` | The taxonomy model as an atomic concept |
| `destination_taxonomy.md` | Multiple flow docs | The concept of classifying by destination use |
| `truth_adjudication.md` | `RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md` | The concept of resolving conflicting sources |

### Stage 6: QA Checklist

**Acceptance criteria to verify**:

- [ ] All four destination areas exist
- [ ] Every current file is classified and routed
- [ ] Domain doc exists and provides real orientation
- [ ] At least one meaningful initial lexicon set exists (5 terms)
- [ ] No document left unplaced without explanation
- [ ] Difference between flow, concept, and lexicon is legible
- [ ] Concepts are atomic target artifacts
- [ ] Flows contextualize concepts (not just link to them)
- [ ] Preserved documents remain available

## Cross-Reference Update List

After moving files, update any internal cross-references:
- Check if any flow docs reference other flow docs by path
- Update relative paths if needed
- Verify links still work

## Notes

- Preserve all original documents
- Minimal edits during moves
- Concept extraction is deliberate, not automatic
- Lexicon entries stay short (1-2 paragraphs max)
