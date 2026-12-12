---
title: Context and Prompt Engineering
aliases:
tags:
  - guide
domain: Context Engineering
type: domain_guide
related:
---
## Summary

**Prompt engineering** is the craft of designing the instructions, questions, and framing that you send directly to an AI model to elicit better outputs. It's about *what you say and how you say it* within a single interaction. **Context engineering** is a broader discipline focused on what information you put into the context window — not just the prompt itself, but all the surrounding data the model can "see" when generating a response. Think of prompt engineering as a subset of context engineering.

Let me visualize how they relate and their key techniques:
![Context and prompt engineering](../attachments/Pasted%20image%2020260315080131.png)

## Prompt engineering

Focuses tightly on the instruction itself. The most-used techniques are:

- **Chain-of-thought / step-by-step**: asking the model to reason aloud before answering, which significantly improves accuracy on complex tasks
- **Few-shot examples**: providing 2–5 input/output pairs so the model learns the pattern by demonstration rather than description
- **Role/persona setting**: "You are a senior data analyst..." to steer tone, depth, and style
- **Output format specification**: telling the model exactly how to structure its response — JSON, bullet points, a specific template
- **Self-consistency**: asking for multiple answers and selecting the most common one, useful for tricky reasoning problems

## Context engineering

Zooms out and treats the entire context window as a design surface. Its most-used techniques are:

- **RAG (Retrieval-Augmented Generation)**: dynamically fetching relevant documents or database entries and injecting them before the model answers — this is probably the most widely deployed context engineering technique in production systems
- **Conversation history management**: deciding what prior turns to include, summarize, or drop as a thread grows
- **System prompts**: persistent instructions at the top of the context that shape the model's behavior throughout an entire session
- **Tool and API output injection**: feeding the results of function calls, search results, or code execution back into context so the model can act on real data
- **Memory compression**: summarizing or distilling older conversation or document content so you don't blow out the context window

## Compare and contrast: 

Prompt engineering is more about *craft* — it's the writing and rhetorical skill of communicating what you want clearly and effectively. Context engineering is more *architectural* — it's about data pipelines, what information flows in and when, and how you manage the finite space the model has to work with. Prompt engineering is typically deterministic (you write it once), while context engineering is often dynamic (content is assembled at runtime).

## Should you use one or both?

Almost always both, but the balance shifts by use case. For quick, one-off queries — summarizing a pasted article, writing an email — prompt engineering is sufficient. For any real application — a customer support bot, a coding assistant, an agent that needs to access user data — you need context engineering too, because the model needs grounding in real-world information it wasn't trained with. In practice, skilled context engineering often makes prompt engineering *easier*: when the right information is already in context, you need less cleverness in the instruction itself.