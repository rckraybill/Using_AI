# Discrepancy Log

A **discrepancy log** is a control artifact that records conflicts between sources during validation.

Format typically includes:
- What the doc claims
- What the authority source shows
- Severity (critical, moderate, minor)
- Resolution (doc corrected, doc removed, marked uncertain, etc.)

Discrepancy logs prevent **narrative smoothing**: the tendency to resolve contradictions by creating plausible synthesis rather than acknowledging that sources disagree.

When validating docs against code, a discrepancy log ensures:
- Every conflict is recorded, not silently resolved
- Corrections are applied systematically
- Residual uncertainty is labeled explicitly
- The validation is auditable

Without discrepancy logs, AI validation can produce clean-looking docs that actually paper over real conflicts between documentation and implementation.
