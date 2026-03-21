# One-Home Rule

## Concept

The **one-home rule** (also called the **canonical ownership principle**) states that every promoted truth must have exactly one primary location where it is authoritatively maintained.

Cross-references are allowed and encouraged. Duplication is not.

## The Rule

**Every promoted knowledge item has:**
- **One** primary owner (canonical home)
- **Many** potential cross-references (pointers from other locations)

## Why This Matters

### Without One-Home Rule
- Same truth written slightly differently in multiple places
- When truth changes, some copies get updated, others don't
- Unclear which version is authoritative
- Maintenance burden scales with duplication
- Trust degrades because versions conflict

### With One-Home Rule
- Truth lives in one place
- Updates happen once
- Authority is clear
- Cross-references point to single source
- Trust maintained through consistency

## Examples

### Good: One Home, Many References
**Canonical home**: `Auth_Service/01_Overview.md` - "This system uses JWT tokens with 1-hour expiration"

**Cross-references**:
- `API_Gateway/02_Flows.md` - "Authentication is handled by Auth Service (see [Auth Service Overview](../Auth_Service/01_Overview.md))"
- `Architecture/06_Cross_Cutting.md` - "All services use JWT-based auth managed by Auth Service"

Result: One definitive statement, multiple pointers

### Bad: Duplicate Canonical Homes
**Auth_Service**: "System uses JWT tokens with 1-hour expiration"
**API_Gateway**: "Auth uses JWT with 60-minute timeout"
**Architecture**: "JWT authentication tokens expire after one hour"

Problems:
- Three slightly different phrasings (1-hour vs 60-minute vs one hour)
- If expiration changes to 2 hours, which gets updated?
- Which version is authoritative?

## Applying the One-Home Rule

### During First-Pass Extraction
Assign `primary_owner` to every extracted item:
```
Item: JWT expiration period
- artifact_kind: configuration_fact
- evidence_status: code_validated
- primary_owner: Auth_Service
- secondary_owners: [API_Gateway, Architecture]
```

### During Truth Adjudication
Check for duplicates:
- Is this truth already documented somewhere?
- If yes, should the new finding replace, supplement, or reference the existing?
- If no, proceed with promotion to assigned owner

### During Canonical Integration
When integrating into docs:
- Write the full truth at primary owner
- Write cross-references at secondary owners
- Do NOT copy full explanation to multiple places

## Cross-System Truths

The hardest case: truths that apply across multiple systems.

Options:
1. **One system owns canonically, others reference**
   - Choose most relevant system as owner
   - Others point to it

2. **Architecture/cross-cutting layer owns**
   - Create shared documentation layer
   - Systems reference it

3. **Shared services documentation owns**
   - For infrastructure, common services
   - Application services reference

What NOT to do:
- Copy truth into every affected system's docs

## The MECE Connection

One-home rule is how MECE (Mutually Exclusive, Collectively Exhaustive) works at the **finding level**, not just the folder level.

MECE folders are necessary but not sufficient. You also need MECE canonical homes for truths.

## Enforcement Mechanisms

### Explicit Primary Owner Field
Every promoted item requires `primary_owner` assignment.

### Duplicate Detection
Before writing canonical docs:
- Check if truth already exists
- If yes, consolidate rather than duplicate
- Update existing or merge, don't create parallel versions

### Cross-Reference Patterns
Use consistent markdown patterns:
```markdown
See [System Name - Topic](../System_Name/doc.md#anchor)
```

Makes references explicit and auditable.

## Exceptions and Edge Cases

### When Duplication is Acceptable
1. **Summary vs. Detail**: High-level overview in one place, detailed reference in another (but mark as summary vs. full version)
2. **Tutorial vs. Reference**: Tutorial shows how to use, reference shows complete spec (different purposes, not duplicate truth)
3. **Cached for Performance**: Sometimes systems cache shared data, but acknowledge the canonical source

### When It's Actually Not Duplication
- Different perspectives on same system (operational view vs. developer view)
- Different levels of abstraction (high-level vs. detailed)
- Different audiences (external API docs vs. internal implementation notes)

Key: if the versions would need to change together when truth changes, it's duplication.

## Common Violations

### System-Centric Duplication
Each system writes its own version of shared infrastructure truths.

**Remedy**: Shared services or Architecture layer owns, systems reference

### Migration Documentation
Multiple systems document "how we migrated from X to Y."

**Remedy**: One migration doc in Architecture or appropriate owner, systems reference

### Repeated Patterns
Same design pattern explained in every system that uses it.

**Remedy**: Pattern documented once in Architecture/Lenses, systems reference

## Benefits

1. **Single Point of Update**: Truth changes once
2. **Clear Authority**: No ambiguity about which version is correct
3. **Reduced Maintenance**: Less to keep synchronized
4. **Improved Trust**: Consistency breeds confidence
5. **Easier AI Navigation**: Clear source for each truth

## Related Concepts

- **Canonical owner**: The primary home assigned by one-home rule
- **Promotion policy**: Enforces one-home rule during promotion decisions
- **Truth adjudication**: Where duplicate detection and consolidation happens
- **Cross-cutting concern**: The hardest case for applying one-home rule
- **MECE principle**: One-home rule is MECE applied to knowledge items
