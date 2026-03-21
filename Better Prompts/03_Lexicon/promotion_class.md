# Promotion Class

**Promotion class** is the classification of what should happen to a knowledge item after extraction.

Standard promotion classes:
- `promote_to_core_docs`: Validated, general, important enough for canonical numbered documentation
- `promote_to_reference`: Valid and valuable, but too detailed or specialized for core narrative
- `archive_with_reference`: Stays in archive but can be pointed to from canonical docs
- `retain_as_active_work`: Belongs to ongoing work, not yet ready for canonization
- `reject_from_canonical_docs`: Should not influence canonical docs (hypothesis, obsolete, one-off, or redundant)

Promotion class is assigned during truth adjudication, after artifact kind and evidence status have been determined. It represents the outcome decision: what actually happens to this extracted item. Without explicit promotion class labels, everything tends toward overpromotion because there's no clear filter.
