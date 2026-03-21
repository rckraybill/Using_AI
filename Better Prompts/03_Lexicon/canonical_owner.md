# Canonical Owner

A **canonical owner** is the single system, domain, or documentation location that has primary responsibility for a piece of promoted knowledge.

The canonical ownership rule: **every promoted truth must have exactly one primary owner**.

Cross-references are allowed and encouraged. A finding about authentication might be canonically owned by the Auth Service but referenced from the API Gateway docs and the Architecture docs. But there should be one definitive location where that truth lives, and all other references point back to it.

Duplicate canonical homes cause:
- Inconsistent updates (one copy gets fixed, others don't)
- Unclear authority (which version is correct?)
- Maintenance burden (same truth written slightly differently in multiple places)

Canonical ownership prevents these failures by enforcing one primary home per truth, with references replacing duplication.
