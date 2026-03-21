# Authority Source

An **authority source** is the definitive reference used to adjudicate truth claims during validation.

Authority sources provide the standard against which claims are compared. Common authority sources:
- **Code repositories**: For how systems are actually implemented
- **Production configurations**: For deployed settings and parameters
- **Test results**: For empirical measurements
- **Official specifications**: For intended behavior
- **Observed runtime behavior**: For actual system operation

The key characteristic of an authority source is that it **wins** in case of conflict. If docs say X but the authority source shows Y, Y is correct and docs must be updated.

Without an explicit authority source, validation becomes subjective comparison ("which source sounds more plausible?"). With an explicit authority source, validation becomes objective verification ("does the claim match the authority?").

This distinction is critical for AI-assisted validation, which otherwise tends toward narrative smoothing rather than conflict resolution.
