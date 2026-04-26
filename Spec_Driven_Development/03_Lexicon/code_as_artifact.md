# Code As Artifact

**Code as artifact** is the perspective that treats generated code as a disposable build output rather than the maintained source of truth.

This inverts the traditional model where code is the primary artifact and documentation is secondary. When code is treated as an artifact, it is expected to be regenerated from specifications rather than manually evolved. Just as compiled binaries are not hand-edited, generated code in a spec-as-source workflow is replaced wholesale when the specification changes. This perspective only holds when specification quality is high enough to produce reliable regeneration and when verification criteria exist to validate the output.
