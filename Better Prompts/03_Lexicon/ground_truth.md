# Ground Truth

**Ground truth** is the authoritative source used to validate claims.

In technical documentation, common ground truths include:
- **Code**: The implementation is authoritative for how the system actually works
- **Runtime behavior**: Empirical observations of production systems
- **Configuration**: Deployed configs show actual settings
- **Test results**: Measurements and benchmarks

Ground truth constrains drift. When there's a clear ground truth, validation becomes adjudicative rather than creative: code wins over docs, observed behavior wins over theory.

Without ground truth, validation becomes a matter of opinion or plausibility. With ground truth, it becomes a matter of comparison: does the claim match the authority or not?

This is why "code is ground truth" is such a powerful constraint for documentation validation. It removes subjectivity and establishes an objective standard.
