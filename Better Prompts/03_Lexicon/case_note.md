# Case Note

A **case note** is an observation or finding tied to a specific investigation or incident.

Case notes are valuable as:
- Evidence of what was tried
- Context for decisions made during investigation
- Raw material that might contain generalizable patterns

But case notes should not be promoted directly to canonical documentation unless they contain validated, reusable truths.

The extraction question: is this observation specific to this case, or does it reveal something true about the system more broadly?

Examples:
- "This particular query timed out on 2024-03-15" → case note
- "Queries over 10M rows typically time out" → promotable pattern (if validated)

AI tends to smooth case notes into general truths. The remedy is to classify them explicitly during first-pass extraction, then filter them during truth adjudication. Case notes can stay in archive, be referenced from canonical docs, or have generalizable patterns extracted—but the raw case note itself typically doesn't belong in core documentation.
