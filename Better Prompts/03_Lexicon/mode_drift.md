# Mode Drift

**Mode drift** is when the task mode changes but the approach, prompting pattern, or control artifacts don't adapt accordingly.

Example: A project starts in structural reorganization mode (moving files into folders), then shifts to knowledge extraction mode (pulling validated insights from work folders). If the prompting approach stays focused on structural moves rather than adapting to require evidence labels and promotion policies, mode drift has occurred.

Consequences of mode drift:
- Wrong control artifacts for the current mode
- Mismatch between task needs and governance
- Polished output that doesn't match actual work completed
- Truth filtering skipped because approach assumes structural work

Prevention: Recognize when mode has shifted (often from simple to complex, or from structural to epistemic). When mode changes, update:
- Control artifacts
- Acceptance gates
- Stop conditions
- Prompt patterns

Mode drift is particularly dangerous because it's silent. Work continues, output looks complete, but the underlying rigor doesn't match the new task demands.
