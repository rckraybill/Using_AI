# Promotion Rule

A **promotion rule** is an explicit policy that defines when extracted knowledge should be elevated to canonical documentation status.

Typical promotion rules specify:
- minimum evidence requirements (e.g., "must be code-validated or empirically validated")
- reusability thresholds (e.g., "must apply beyond the single source case")
- ownership requirements (e.g., "must have one clear primary owner")
- quality gates (e.g., "hypotheses and one-off case notes cannot be promoted")

Promotion rules prevent common failures:
- promoting unsupported claims
- treating local observations as general truths
- filling documentation sections with low-quality material just because the schema has empty slots

Without explicit promotion rules, AI workflows tend to overpromotion: everything gets pushed into canonical docs because there is no clear filter. Good promotion rules make the filter explicit and consistent.
