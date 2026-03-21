# Schema Pressure

**Schema pressure** is the force that occurs when a strong, well-defined destination format begins to distort how source material is classified or extracted.

Example: A documentation schema has numbered sections like `01_Overview`, `02_Flows`, `03_Toolkit`, etc. When AI is asked to extract knowledge from messy work folders directly into this schema, it tends to fill every section whether or not the source material genuinely supports it. Empty sections create implicit demand, and the AI generates content to satisfy the schema rather than accurately reflecting what the source material actually contains.

Schema pressure is especially dangerous when:
- the destination format is custom and highly structured
- the source material is heterogeneous and partially validated
- there is no intermediate classification step

The remedy is to use **intermediate representations**: classify source artifacts in a schema-neutral first pass (what is it? how trustworthy? who owns it?) before mapping to the final documentation structure. This breaks schema pressure by decoupling extraction from destination formatting.
