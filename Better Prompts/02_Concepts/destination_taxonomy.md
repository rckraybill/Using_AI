# Destination Taxonomy

## Concept

A **destination taxonomy** is a classification system that organizes content by **how it will be used**, not by **where it came from** or **what form it takes**.

The core principle:

> Content should be routed based on its intended use and audience, not on its origin or surface characteristics.

## Why This Matters

### Common Anti-Pattern
Organizing content by:
- Source folder structure ("this came from the investigation folder")
- Artifact type alone ("this is a script, put it with scripts")
- Creation chronology ("recent stuff goes in recent folders")
- Author or team ("Bob's notes go in Bob's folder")

### Better Pattern
Organizing content by:
- **Intended use**: What question does this answer? What task does this support?
- **Audience need**: What is the reader trying to accomplish?
- **Knowledge function**: Does this orient, teach, provide tools, or serve as deep reference?

## Two Major Destination Taxonomies

### 1. Learning-Oriented Architecture
For knowledge bases meant to support learning and thinking:

**00_Domain**: Broad orientation
- What is this domain about?
- Why does it exist?
- How do the pieces fit together?
- How do I navigate?

**01_Flows**: Applied synthesis
- How do I proceed through this kind of work?
- How do these concepts work together in practice?
- What path should I follow?

**02_Concepts**: Reusable ideas
- What does this idea mean in general?
- What reusable model explains this?
- How should I think about this concept?

**03_Lexicon**: Vocabulary
- What does this term mean?
- How is it different from similar terms?

### 2. System Documentation Architecture
For technical system documentation:

**01_Overview**: System position and purpose
- Where does this system fit in the larger landscape?
- What is its responsibility?
- What are its key boundaries?

**02_Flows**: State machines, lifecycles, data movement
- How does data move through the system?
- What are the key state transitions?
- What lifecycles matter?

**03_Toolkit**: Investigation tools
- What queries help me understand this system?
- What commands help me debug it?
- What monitoring tools exist?

**04_Tutorials**: Proven patterns from investigations
- How have others successfully debugged this?
- What workflows actually work?
- What lessons emerged from past investigations?

**05_Lenses**: Patterns, smells, tensions, decisions
- What patterns recur in this system?
- What smells indicate problems?
- What design tensions exist?
- What decisions shaped this system?

**06_Cross_Cutting**: Reliability, observability, cost, security
- How does this system handle failures?
- How is it monitored?
- What are cost implications?
- What security properties matter?

**Reference/**: Deep-dive technical content
- Comprehensive schemas
- Detailed configurations
- Extensive evidence
- Material too large for core narrative

## Key Design Principles

### Principle 1: Use Determines Location
A debugging technique belongs in Tutorials (if it's a proven workflow) or Toolkit (if it's a query/command), not in a generic "debugging" folder. The question "how is this used?" determines placement.

### Principle 2: Core vs. Reference Separation
Not everything belongs in the main narrative. Deep technical details, extensive evidence, and comprehensive references should live in a Reference layer, even if they're important. This keeps core documentation navigable.

### Principle 3: One Primary Home, Many References
A piece of knowledge should have one canonical location (its primary home) but can be referenced from many places. This prevents duplication while maintaining accessibility.

### Principle 4: Flows Contextualize, Concepts Generalize
Flows bring concepts into specific applied contexts. Concepts remain general and reusable. A flow might say "here's how first-pass taxonomy helps with this extraction task," while the concept document defines first-pass taxonomy generally.

### Principle 5: Lexicon Is Short, Concepts Are Deep
If a term needs extensive explanation, examples, and multi-context reuse, it's probably a concept, not a lexicon entry. Lexicon entries should be 1-2 paragraphs of precise definition.

## Classification Rules

### When To Use Domain
- Broad orientation needed
- Multiple subsystems or concepts need connecting
- Reader needs to understand "what is this whole thing about?"

### When To Use Flows
- Multiple concepts need to work together for a practical task
- Reader is asking "how do I proceed?"
- Applied synthesis across ideas is needed

### When To Use Concepts
- One atomic reusable idea needs explanation
- The idea applies across multiple contexts
- Reader is asking "what does this mean in general?"

### When To Use Lexicon
- Short, precise term definition needed
- Distinguishing between similar terms
- Prerequisite vocabulary for concepts

### When To Use Reference
- Content is too detailed for core narrative
- Evidence is extensive but specific
- Material is important but specialized
- Comprehensive schemas or configurations needed

## Avoiding Common Failures

### Failure: Schema Pressure Filling
Don't put content into a section just because the section exists. If you have no meaningful flows, don't fabricate flow content. Empty sections are acceptable.

### Failure: Format Over Function
Don't assume "flows must be diagrams" or "concepts must be essays." A flow is defined by its applied synthesis purpose, not its visual form. A concept is defined by its atomic reusability, not its length.

### Failure: Duplicate Canonical Homes
Don't create multiple canonical copies of the same truth. Cross-reference instead.

### Failure: Mixing Use Contexts
Don't put orientation material in deep-dive reference sections, or vice versa. Respect the intended use patterns.

## Relationship To First-Pass Taxonomy

The destination taxonomy is **not** the same as a first-pass extraction taxonomy.

**First-pass taxonomy** classifies source material by:
- What it is (artifact kind)
- How trustworthy it is (evidence status)
- Who owns it (scope and ownership)
- What should happen to it (promotion class)

**Destination taxonomy** organizes promoted content by:
- How it will be used
- What audience need it serves
- What knowledge function it performs

The first-pass taxonomy is **upstream** of the destination taxonomy. Items are classified first, validated, and then mapped into the appropriate destination based on use.

## Choosing The Right Destination Taxonomy

Different contexts need different taxonomies:

**Learning-oriented work**: Use Domain/Flows/Concepts/Lexicon
- Personal knowledge bases
- Training materials
- Thinking frameworks
- Reusable methodologies

**System documentation**: Use Overview/Flows/Toolkit/Tutorials/Lenses/Cross-Cutting/Reference
- Technical systems
- Software services
- Infrastructure components
- Multi-system architectures

**Don't mix the two**: A learning-oriented taxonomy optimizes for teaching concepts. A system documentation taxonomy optimizes for operating and understanding production systems. Trying to force one structure into the other creates confusion.

## Final Principle

The destination taxonomy should match the **use case**, not the source material structure or an inherited template.

Ask: "How will this content actually be used?" Then organize accordingly.

## Related Concepts

- **First-pass taxonomy**: The upstream classification before destination routing
- **Schema pressure**: What happens when destination format influences extraction too early
- **Task mode**: Recognition that different work modes need different organizational approaches
- **Bounded context**: The scope where a particular taxonomy or term structure applies
