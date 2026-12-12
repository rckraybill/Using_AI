# Using AI

Working notes on using coding agents well: what they can hold in context, how to structure a prompt that survives editing, and where these approaches stop working.

These are not tutorials and they are not finished. They are notes I reread when a workflow starts producing bad output.

## Contents

| Path | What it covers |
|---|---|
| `Context_Engineering/` | What fits in a context window, why long prompts degrade, and the mechanics underneath: attention, embeddings, tokenization |
| `Better Prompts/` | A prompt structure built from domain, flows, concepts, and a lexicon, plus the control documents used to reorganize a prompt library at scale |
| `Spec_Driven_Development/` | Writing the specification first and treating it as the source of truth for generated code |
| `GAAI_Theory/` | Comparisons of capability and theory against other frameworks |
| `Genericizing Strategy/` | Turning one-off prompts into a repeatable AI-assisted delivery lifecycle |
| `Get-Shit-Done/` | An execution loop in three parts: overview, mechanics, theory |
| `Bug Fixing and Research Framework.md` | A debugging and investigation loop |

## Where to start

`Context_Engineering/` for the concepts, then `Better Prompts/` for the practice.

## The one piece worth reading in full

`Better Prompts/01_Flows/RNA_Reorg_Failure_Analysis_And_Prompting_Lessons.md` is a retrospective on reorganizing a large prompt library with an agent. It worked in the phase where the work was moving known objects around, and failed in the phase where the agent was asked to derive canonical truth from mixed investigation artifacts. The failure was predictable and the document explains why.

"RNA" is the name of the note vault being reorganized. Nothing to do with biology.

## Reading these on GitHub

They were written in Obsidian. Wiki-style links such as `[[Concept]]` show as plain text here rather than as links, and some point at notes that stayed in the private vault.

## Status

Personal notes, shared as-is. Written for my own use, so expect shorthand, dead ends, and documents that assume context from the rest of the vault.
