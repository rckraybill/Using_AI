# Narrative Summary

A **narrative summary** is a human-readable prose description of work progress or outcomes.

Narrative summaries are useful for communication and context-setting, but they are fragile as the primary accountability mechanism for large-scale work.

Why narrative summaries are insufficient alone:
- They can claim completion without item-level verification
- Phrases like "processed," "handled," or "reviewed" can hide vastly different realities
- Polish creates the illusion of thoroughness
- Hard to audit after the fact

Narrative summaries should be **secondary reporting**, supported by control artifacts like:
- Manifests (explicit item lists)
- State labels (terminal statuses)
- Acceptance checklists (gate verification)
- Discrepancy logs (conflict records)

The pattern: use narrative summaries for humans, use control artifacts for accountability. When control artifacts exist, narrative summaries can provide valuable context. Without control artifacts, narrative summaries enable **summary-led governance**: work claims can outrun actual execution state.
