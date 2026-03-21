# Terminal State

A **terminal state** is an explicit, unambiguous end status for a work item or artifact.

Examples for folders:
- `fully_extracted`
- `partially_extracted`
- `reference_only`
- `active_not_ready`
- `obsolete_or_superseded`

Examples for extracted items:
- `promoted_to_core`
- `promoted_to_reference`
- `archived`
- `rejected`

Terminal states prevent completion ambiguity. Without them, words like "processed," "done," or "handled" can hide vastly different realities. A folder can be marked "processed" whether one item was extracted or all items were fully validated and integrated.

Explicit terminal states make completion observable and auditable. They force clarity about what actually happened to each work unit.
