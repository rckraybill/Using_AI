# Second Pass

The **second pass** is the destination placement stage that occurs after semantic classification.

In a two-schema model, the second pass answers:
- Where should this validated item live in the documentation structure?
- How should it be represented in this specific format?
- What level of detail is appropriate?

The second pass maps from common semantic classes to project-specific documentation locations. For example:
- `reusable_workflow` + `code_validated` → `04_Tutorials.md`
- `query_or_script` → `03_Toolkit.md`
- `pattern_or_smell` → `05_Lenses.md`
- `deep_reference` → `Reference/` folder

The second pass should only occur after the first pass is complete. If destination mapping happens before semantic classification, schema pressure can distort extraction and cause overpromotion.

The first pass is about semantic identity. The second pass is about representational fit.
