# Evidence Status

**Evidence status** is the classification of how trustworthy a knowledge claim is, based on what supports it.

Standard evidence status labels:
- `code_validated`: Directly supported by code, configuration, or authoritative implementation
- `empirically_validated`: Supported by tests, measurements, or observed production behavior
- `document_supported`: Supported by existing documentation but not directly validated against code
- `inferred`: Reasoned synthesis from evidence, but not directly proven
- `hypothesis_only`: Exploratory claim that must not be promoted to canonical truth
- `obsolete_or_superseded`: Historical claim that has been disproven or replaced

Evidence status is critical for truth adjudication. Without explicit labels, AI workflows tend to flatten all strong-sounding prose into promotable content, losing the distinction between validated truth and speculation. Maintaining this distinction is what keeps canonical documentation trustworthy.
