# Intent Drift

**Intent drift** is the progressive divergence between original specification intent and actual implementation behavior through accumulated small changes.

Each individual code edit may be reasonable in isolation, but over time they shift the system away from what was originally intended without any deliberate decision to change direction. Intent drift is especially dangerous because it is invisible in code review—each diff looks correct—and only becomes apparent when someone asks "why does it work this way?" and no one can answer. Specifications that are maintained alongside code prevent intent drift by providing a stable record of what was intended and why.
