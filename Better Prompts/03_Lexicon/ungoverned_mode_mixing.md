# Ungoverned Mode Mixing

**Ungoverned mode mixing** is when multiple task modes are active in one context without explicit separation of stages.

A single context can handle multiple modes successfully if:
- Stages are explicitly named
- Output artifact of each stage is defined
- Promotion rules are clear
- AI is not allowed to collapse stages together

Ungoverned mode mixing occurs when these separations are missing. Example: extraction, validation, routing, and integration all happen in one prompt without stage boundaries. AI tends to skip ahead to polished final output, bypassing intermediate validation.

Consequences:
- Truth filtering gets skipped
- Intermediate representations are lost
- Polish arrives before validation
- Hard to identify where failures occurred

The remedy is not to avoid mixing modes. It's to **govern** the mixing: make stages explicit, require artifacts at each stage, enforce acceptance gates between stages.

Ungoverned mode mixing creates drift. Governed mode mixing creates robust multi-stage workflows.
