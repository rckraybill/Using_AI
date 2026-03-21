# Why A Common First-Pass Taxonomy Makes Custom Formats Work

## Purpose

This document explains a core idea that emerged from the RNA reorganization failure analysis:

> before forcing heterogeneous source material into a custom documentation format, run a first pass that classifies the material into a smaller set of common knowledge categories.

This is not just a workflow preference.
It is a deep practical principle for knowledge extraction, AI-assisted synthesis, and structured documentation.

The goal of this document is to explain:
- why a common first-pass taxonomy is useful
- what theory supports it
- why it reduces failure
- why it makes custom formats easier to fill correctly
- how to use it in AI work going forward

---

# Part 1: The Core Claim

The core claim is simple:

A custom target format should usually be the **second schema**, not the first schema.

The first schema should be a more general, stable classification layer that answers:
- what kind of thing is this?
- what kind of truth claim does it represent?
- how trustworthy is it?
- what kind of reuse does it support?

Only after those questions are answered should the material be mapped into a custom destination like:
- `01_Overview.md`
- `02_Flows.md`
- `03_Toolkit.md`
- `04_Tutorials.md`
- `05_Lenses.md`
- `06_Cross_Cutting.md`
- `Reference/`

The first pass is about **semantic identity**.
The second pass is about **representational fit**.

That distinction is the whole point.

---

# Part 2: Why This Matters

## Custom Formats Are Powerful But Dangerous

A custom documentation format is useful because it gives:
- consistency
- navigability
- predictable destination structure
- better retrieval for humans and AI
- clarity about where things belong

But a custom format also creates pressure.

Once a schema exists, an AI will try to fit source material into it.
That is often helpful, but it can produce failure if the source material is still epistemically messy.

Examples of what goes wrong:
- a one-off debugging note gets rewritten as a general tutorial
- an unverified inference gets polished into an architectural truth
- a script used in one emergency gets promoted into the canonical toolkit
- a local observation gets generalized into a system-wide lens
- the AI fills empty sections because the format “expects” content there

This is the key danger:

> a strong destination schema can cause premature canonicalization.

A common first-pass taxonomy helps resist that pressure.

---

# Part 3: The Two-Schema Model

A good extraction pipeline usually needs two schemas.

## Schema 1: Common Extraction Taxonomy

This is a generic classification layer used across many projects.

Its purpose is to answer:
- what kind of artifact is this?
- how validated is it?
- what kind of ownership does it have?
- is it promotable, reference-only, or archive-only?

Examples of common first-pass categories:
- architecture fact
- system responsibility
- flow fact
- toolkit item
- query or script
- reusable workflow
- empirical result
- decision / tradeoff
- pattern / smell
- cross-cutting concern
- deep reference
- archive-only note

This layer is relatively stable.
It can be reused across many documentation systems.

## Schema 2: Custom Destination Format

This is the project-specific representation.

Examples:
- your `_Systems` format
- Diataxis
- an ADR system
- a wiki navigation tree
- an operational handbook structure

Its purpose is to answer:
- where in this specific information architecture should the item live?
- how should it be represented here?
- what level of summary or detail is appropriate?

This layer is local and project-specific.

## Why Two Schemas Are Better Than One

Because source material is usually closer to the first schema than the second.

Raw source artifacts rarely arrive already shaped like your destination model.
What they arrive with is semantic type:
- this is a script
- this is an empirical result
- this is a troubleshooting sequence
- this is an architecture inference
- this is a decision rationale

If you classify that first, then destination mapping becomes much easier and much safer.

---

# Part 4: The Theory Behind It

## 1. Type Before Placement

This principle shows up in many domains.

In programming:
- determine the type of a value before deciding how to operate on it

In library science:
- classify an item before shelving it

In data engineering:
- parse and type fields before loading them into curated tables

In knowledge work:
- identify the semantic nature of a knowledge artifact before assigning it to a canonical documentation location

The first-pass taxonomy is effectively a typing system for knowledge artifacts.

That is a very powerful idea.

## 2. Separation Of Concerns

Another theoretical lens is separation of concerns.

Without a first-pass taxonomy, one step is trying to do too much at once:
- understand the content
- assess truth
- determine reuse value
- determine ownership
- fit into target format
- write polished canonical documentation

That is too many coupled decisions.

A first-pass taxonomy separates concerns into stages:
- classify what the thing is
- assess how trustworthy it is
- then decide where it belongs

This reduces reasoning overload and drift.

## 3. Intermediate Representation

A good first-pass taxonomy acts like an intermediate representation.

This is another idea borrowed from computing and language processing.

In compilers:
- you do not go straight from source code to final machine output without intermediate structure

In data pipelines:
- you often have raw -> normalized -> curated

In knowledge extraction:
- raw folder contents -> typed extracted items -> custom documentation format

The common first-pass taxonomy is the normalized intermediate layer.

That is why it is so useful.

## 4. Anti-Hallucination Through Constraint

A first-pass taxonomy constrains the AI.

Instead of asking it to immediately produce polished docs, you first ask it to answer narrower questions:
- what is this artifact type?
- what evidence supports it?
- is it validated?
- what owner should it have?

These questions reduce the room for rhetorical overreach.

That is not a guarantee against mistakes, but it meaningfully lowers the probability of schema-driven overpromotion.

## 5. Better Canonicalization

Canonical documentation should not merely be well-organized.
It should be ontologically clean.

That means the items inside it should already have:
- clear semantic identity
- clear truth status
- clear ownership
- clear relationship to source evidence

A first-pass taxonomy helps create that cleanliness before anything becomes canonical.

---

# Part 5: Why Common Categories Work Better Than Going Directly To A Custom Format

## Because Common Categories Are Closer To Raw Reality

A raw `_Work` folder often contains mixed material.
A custom destination format is a polished information architecture.

Those are different levels of abstraction.

A common first-pass category system sits between them.
It is closer to the raw material.

For example, a source item might naturally be recognized as:
- empirical_result
- query_or_script
- pattern_or_smell
- reusable_tutorial

That is much more natural than immediately deciding:
- this belongs in `05_Lenses.md` paragraph 3

The first question is about identity.
The second is about placement.
Identity should come first.

## Because Common Categories Reduce Project-Specific Bias

Custom formats encode local assumptions.
For example:
- every system needs a toolkit
- every system has cross-cutting concerns
- every system benefits from tutorials

These assumptions may be broadly useful, but if you apply them too early, they create pressure to fill slots whether or not the source material genuinely supports them.

A common first-pass taxonomy is less biased.
It does not ask:
- how do I fill `04_Tutorials.md`?

It asks:
- do I actually have a reusable workflow here?

That is a far better question.

## Because Common Categories Travel Across Systems

A custom format is local.
A common taxonomy can be reused across many systems and projects.

This gives you consistency of extraction.
It means your process for identifying:
- a workflow
- a pattern
- a flow fact
- a decision
- a script

can remain stable even if your destination structures change.

That stability is valuable.
It turns your extraction method into a transferable skill.

---

# Part 6: The Main Failure You Avoid By Doing A First Pass

The first-pass taxonomy mainly prevents one big class of error:

> confusing representational fit with epistemic legitimacy

Just because something can be placed into a destination section does not mean it belongs there.

That mistake is extremely easy for AI to make.
Because AI is very good at producing plausible placement and polished prose.

But plausibility of placement is not the same as legitimacy of promotion.

The first-pass taxonomy interrupts that failure.
It forces the system to ask:
- what kind of thing is this really?
- is it validated enough to promote?
- is it reusable enough to deserve a canonical home?

Only then does placement happen.

---

# Part 7: How This Helps With Your `_Systems` Format Specifically

Your `_Systems` format is strong, but it works best when items arrive already typed.

## `01_Overview.md`

This section wants:
- stable architecture facts
- durable system responsibilities
- core concepts

A first-pass taxonomy helps by distinguishing those from:
- local debugging notes
- runbook procedures
- one-off migration details

## `02_Flows.md`

This section wants:
- actual flows
- lifecycle sequences
- state transitions

A first-pass taxonomy helps separate those from:
- tooling used during a flow investigation
- observations about a flow failure
- scripts that exposed the flow

## `03_Toolkit.md`

This section wants:
- commands
- queries
- scripts
- repeatable investigation tools

A first-pass taxonomy helps distinguish toolkit items from:
- broader tutorials
- non-repeatable case notes
- deep technical references

## `04_Tutorials.md`

This section wants:
- reusable workflows
- successful investigation patterns
- repeatable step-by-step procedures

A first-pass taxonomy helps prevent accidental promotion of:
- failed attempts
- ad hoc explorations
- partially reusable one-offs

## `05_Lenses.md`

This section wants:
- heuristics
- patterns
- smells
- tradeoffs
- interpretive frameworks

A first-pass taxonomy helps distinguish these from:
- raw evidence
- local conclusions
- unsupported philosophical flourishes

## `06_Cross_Cutting.md`

This section wants:
- reliability
- observability
- security
- cost
- dependencies
- operational risk

A first-pass taxonomy helps identify whether a finding is really cross-cutting or just system-local.

## `Reference/`

This section wants:
- deep evidence-backed technical content
- long-form derivations
- detailed supporting material

A first-pass taxonomy helps determine what is:
- valuable deep reference
versus
- archive-only raw material that should remain source evidence

In other words, the first-pass taxonomy helps each destination file receive the right type of content.

---

# Part 8: Common Taxonomy As A Bridge Between Truth And Format

A useful way to think about the first-pass taxonomy is that it is a bridge between two different questions.

## Question A: What is true enough to keep?

This is an epistemic question.

## Question B: Where should it live in our documentation system?

This is an information architecture question.

Those questions are related, but not identical.

The first-pass taxonomy bridges them by introducing a middle question:

## Question C: What kind of thing is this?

Once Question C is answered, A and B become easier.

If it is a `reusable_tutorial`, then:
- you know what validation standard to expect
- you know what custom destination sections are plausible

If it is a `large_reference`, then:
- you know it probably does not belong in a high-level overview
- you know it may belong in `Reference/`

If it is an `empirical_result`, then:
- you know it may support architecture, toolkit, or tutorial content
- but it may not itself be the final canonical prose

This intermediate semantic layer is what makes the whole workflow more robust.

---

# Part 9: Why Direct Mapping Feels Efficient But Usually Is Not

Going directly from source material to custom format feels efficient because it reduces steps.

But that efficiency is deceptive.

It often creates hidden costs:
- misclassification
- duplication
- overgeneralization
- unstable canonical docs
- unclear provenance
- painful cleanup later

These costs are especially high when source materials are messy and mixed.

The first-pass taxonomy adds an extra step, but often reduces total work because:
- fewer bad promotions happen
- less later cleanup is needed
- QA becomes easier
- the custom docs stay cleaner
- provenance remains intact

So although it looks slower locally, it is usually faster globally.

---

# Part 10: The Deeper Pattern: Normalize Before Specialize

This is the broadest theoretical principle underneath all of this.

A common first-pass taxonomy is an instance of a larger pattern:

> normalize before specialize

This pattern appears everywhere:
- raw data -> normalized schema -> downstream views
- source code -> intermediate representation -> optimized output
- intake triage -> typed case categories -> specialist handling
- raw knowledge artifacts -> typed semantic classes -> project-specific documentation structure

The reason it works is that normalization creates shared language and stable intermediate states.

Once normalized, specialization becomes more reliable.

This is exactly what you want when AI is handling heterogeneous materials.

---

# Part 11: What A Good First-Pass Taxonomy Does For You

A good first-pass taxonomy should do all of the following:

1. Reduce ambiguity.
2. Separate identity from placement.
3. Reduce schema pressure from the final format.
4. Preserve uncertainty where uncertainty still exists.
5. Make validation easier.
6. Make routing to canonical owners easier.
7. Make later consolidation easier.
8. Preserve provenance.
9. Be reusable across many projects.
10. Keep your custom format clean and higher-quality.

If it does those things, it is doing its job.

---

# Part 12: The Practical Prompting Lesson

When asking AI to extract from complex source materials, a better prompt sequence is:

1. Read the source material.
2. Extract discrete items.
3. Classify each item into a common artifact taxonomy.
4. Label validation status for each item.
5. Assign canonical owner.
6. Only then map accepted items into the project’s custom format.
7. Preserve provenance links.

This is much safer than:
- read the source material
- update the final docs directly

The second version sounds efficient.
The first version is usually more truthful.

---

# Part 13: A Final Compression

If this whole idea gets compressed into one sentence, it is this:

> a common first-pass taxonomy makes custom documentation formats work better because it classifies knowledge by what it is before forcing it into what you want it to become.

That is the essence.

And that is why this should be a reusable pattern in future AI-assisted knowledge extraction work.
