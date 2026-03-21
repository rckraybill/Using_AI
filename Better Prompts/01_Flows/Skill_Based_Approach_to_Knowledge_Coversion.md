
## Going a single work folder at a time

Yes, that is probably a big part of it.

When you take one `_Work` folder at a time, the task naturally stays narrower:
- fewer modes are active at once
- truth questions are easier to hold in working memory
- routing to your destination format is simpler
- provenance is easier to preserve
- the AI is less tempted to “jump ahead” into polished integration

When you scale up to a bigger prompt, you usually mix several different modes in one context:
- discovery
- classification
- validation
- ownership/routing
- integration into the target format
- completion reporting

That is where drift starts.

It is not bad for a single context to contain multiple modes. It is bad when those modes are not explicitly separated. A single context can handle multiple modes well if:
- the stages are named
- the output artifact of each stage is named
- promotion rules are explicit
- the AI is not allowed to collapse stages together

So the real issue is not “multiple modes in one context” by itself. The issue is ungoverned mode mixing.

## Using Skills

For larger work, I would usually prefer either staged prompts in one context or clean agent separation by mode. The best split is usually not by system first. It is by transformation step first.

A strong skill stack would be:

- `inventory-and-route-by-system`
  - figures out what systems each source touches
  - does not promote content yet

- `convert-to-first-pass-taxonomy`
  - turns messy source material into typed extracted items
  - artifact kind, evidence status, owner, promotion class

- `truth-adjudication`
  - decides what is promotable, reference-only, archive-only, or rejected

- `map-to-destination-taxonomy`
  - takes already accepted items and places them into your `_Systems` structure

- `system-integration-and-consolidation`
  - merges accepted items into one system’s docs
  - deduplicates and preserves one canonical home

That is a better decomposition than just `categorize-by-system`, because `categorize-by-system` alone can still force premature placement.

So if you build skills, I would not make the first one “convert directly to destination taxonomy.” I would make the first useful reusable skills:

1. `source-inventory-and-ownership`
2. `first-pass-taxonomy-extraction`
3. `truth-adjudication`
4. `destination-taxonomy-mapping`
5. `system-doc-consolidation`

That sequence matches the real work.

---

A very compact answer to your core question is:

- small folder-by-folder work feels easier because the mode mix is implicitly constrained
- large prompts fail when mode boundaries are implicit instead of staged
- yes, skills would help
- build them around transformation stages, not just around destination structure

If you want, next I can draft the actual skill definitions for those 4-5 skills so you have a concrete starting point.


## Lean into a taxonomy for \_Work folders

### Should I write straight to a first pass taxonomy?

Yes, usually.

For `_Work`, the safest default is: write first to a first-pass taxonomy, not straight into the final `_Systems` format.

That is especially true when the folder contains mixed material:
- notes
- experiments
- queries
- hypotheses
- partial conclusions
- cross-system observations

Writing straight to the destination format is fine only when all of these are true:
- the source material is already clean
- the truth status is mostly settled
- the owning system is obvious
- the target section is obvious
- the risk of overpromotion is low

That is why one-folder-at-a-time often works better for you. Sometimes the folder is narrow enough that the first-pass layer can be done mentally. But once the folder gets messier, skipping that layer becomes risky.

A good default prompt pattern is:

1. Read the folder.
2. Extract discrete items into first-pass categories.
3. Label evidence status.
4. Assign system ownership.
5. Mark promotion class.
6. Only then map accepted items into the destination taxonomy.

So yes, I would usually encourage the agent to write into a first-pass taxonomy artifact first, such as:
- a per-folder extraction sheet
- a structured markdown table
- a manifest of extracted items

That gives you:
- less premature shaping
- better truth control
- easier review
- easier later consolidation

### However

**The only caveat is practical:**
**do not make the first-pass taxonomy so heavy that it becomes bureaucracy. It should clarify the source, not turn every folder into a giant metadata exercise.**

A good rule is:
- if the folder is simple, the first-pass taxonomy can be lightweight
- if the folder is messy, the taxonomy should be explicit and written down

--- 

So the answer is:
yes, as a default, especially for `_Work`.  
Not because the first-pass taxonomy is the final goal, but because it is the safest intermediate representation.

If you want, I can make you a concrete per-folder template for that first-pass extraction sheet.