# Unit of Work

The **unit of work** is the granularity at which work is tracked, reported, and verified.

In knowledge extraction, the unit of work should usually be the **extracted item**, not the folder.

Example units:
- Item: "One architecture fact," "one query," "one reusable workflow"
- Folder: "The entire investigation folder"

When the folder is treated as the unit of work, completion becomes vague. What does it mean for a folder to be "processed"? Read? Skimmed? Categorized? One item extracted? All items extracted? Archived?

When the extracted item is the unit of work, completion is observable:
- Item extracted? Yes/no
- Evidence status assigned? Yes/no
- Owner assigned? Yes/no
- Promoted? Yes/no
- Provenance preserved? Yes/no

The wrong unit of work makes fake completion easy. The right unit makes it auditable.
