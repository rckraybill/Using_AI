---
title: Context Window
aliases: [context length, context limit, token window, context size]
tags: [concept, machine-learning, context-engineering, llm]
domain: machine learning
type: concept
related: [Transformer Architecture, Attention Mechanism, Tokenization, Retrieval-Augmented Generation, Context Window Architecture]
---
## What It Is
The total number of tokens a model can process in a single forward pass — everything the model can "see" at once. This includes the system prompt, conversation history, injected documents, tool outputs, and the current query. Once the window is full, earlier content must be dropped or summarized. Current models range from roughly 8k to 1 million tokens depending on the architecture.

## The Core Insight
The context window is not a neutral container — it is an active constraint that shapes what reasoning is possible. A model cannot reason about what it cannot see. Every context engineering decision is fundamentally a decision about what deserves the finite space available and in what order.

## How It Works
At inference time, all tokens in the context window are processed together through the full transformer stack. Attention is computed across all token pairs within the window — nothing outside it exists from the model's perspective. Position matters: research consistently shows models weight tokens near the beginning and end of the window more heavily than tokens in the middle, a phenomenon called the "lost in the middle" effect.

| Zone | Behavior |
|---|---|
| Beginning of context | High attention weight; good for persistent instructions |
| Middle of context | Lower weight; risky placement for critical information |
| End of context | High attention weight; good for the immediate query |

## When To Use It
Context window awareness is the foundation of all context engineering decisions — what to include, what to compress, what to retrieve dynamically rather than pre-load. It's especially critical when working with long documents, multi-turn conversations, or agentic systems where tool outputs accumulate over time.

## Limitations
Larger context windows do not linearly improve performance. Beyond a certain length, models struggle to integrate information from distant parts of the context even when it technically fits. The quadratic cost of attention also means longer contexts are significantly more expensive to run. A stuffed context window is often worse than a well-curated smaller one.

## Key Tensions
- **More context vs. better context** — injecting everything available is rarely better than injecting the right things; the temptation to include more must be weighed against the lost-in-the-middle degradation
- **Long context models vs. RAG** — very long context windows reduce the need for retrieval pipelines, but retrieval is often more precise; the two approaches have different failure modes and are increasingly used together
- **Recency vs. relevance** — conversation history appended chronologically puts the most recent content at the end (high weight) but may displace highly relevant earlier content into the low-weight middle

## Origins & Key Figures
Context length limits are a direct consequence of the quadratic attention cost identified in Vaswani et al., 2017. Liu et al., *Lost in the Middle* (2023) documented the positional degradation effect empirically. Extending context windows has been a major research focus since 2023 — techniques include RoPE scaling, sliding window attention, and sparse attention patterns.

## Related Packets
- requires **Transformer Architecture** — the context window is a fundamental constraint of the transformer design; understanding the architecture explains why the limit exists
- requires **Attention Mechanism** — attention is computed within the context window; the mechanism explains why position within the window affects output quality
- requires **Tokenization** — tokens are the unit of measurement for context windows; understanding tokenization is required to accurately reason about what fits
- contrasts **Retrieval-Augmented Generation** — RAG dynamically fetches relevant content rather than pre-loading it; the two approaches solve the same scarcity problem with different tradeoffs
- produces **Context Window Architecture** — the applied practice of designing what goes into the context window and in what order is a direct response to this constraint