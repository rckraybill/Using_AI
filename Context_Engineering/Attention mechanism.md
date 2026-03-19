---
title: Attention Mechanism
aliases: [attention, self-attention, multi-head attention, scaled dot-product attention]
tags: [concept, machine-learning, deep-learning, context-engineering]
domain: machine learning
type: concept
related: [Transformer Architecture, Transformer Layers, Embeddings, Context Window]
---
## What It Is
The operation inside each transformer layer that determines how much each token should influence every other token when building a new representation. For every token, it computes a weighted sum over all other tokens — tokens deemed more relevant receive higher weights. This happens in parallel across the entire sequence.

## The Core Insight
Relevance is computed, not assumed. Rather than treating all context equally or relying on proximity, attention learns to dynamically weight relationships based on content. The word "bank" in "river bank" and "bank account" will attend to entirely different surrounding tokens because the mechanism learns what matters for each context.

## How It Works
Each token is projected into three vectors: a Query (what am I looking for?), a Key (what do I offer?), and a Value (what do I actually contribute?). Attention scores are computed by comparing each token's Query against every other token's Key. Those scores are normalized and used to take a weighted sum of all Value vectors — the result is each token's new, context-aware representation.

Multi-head attention runs this process several times in parallel with different learned projections, allowing the model to attend to different types of relationships simultaneously (syntactic, semantic, positional, etc.).

| Vector | Question It Answers |
|---|---|
| Query (Q) | What am I looking for in other tokens? |
| Key (K) | What pattern do I match for other tokens? |
| Value (V) | What information do I contribute when selected? |

## When To Use It
Understanding attention is essential for reasoning about prompt structure. The mechanism explains why putting critical instructions at the start or end of a prompt is more reliable than burying them in the middle, and why highly relevant context injected near the query tends to outperform the same context placed far away.

## Limitations
Attention is computed across all token pairs — this is what makes it powerful but also what makes it expensive. It doesn't have an explicit notion of position by default; positional encodings have to be added separately. It also doesn't distinguish between correlation and causation — high attention weights mean tokens are related, not that one causes the other.

## Key Tensions
- **Global attention vs. local relevance** — full attention across all tokens is maximally expressive but means the model must learn to ignore irrelevant tokens rather than never seeing them; noise in context is a real problem
- **Multiple heads vs. interpretability** — multi-head attention captures richer relationships but makes it harder to read what any specific head has learned to attend to
- **Learned relevance vs. positional bias** — attention is theoretically position-agnostic, but in practice models develop strong positional biases that interact with how you structure prompts in non-obvious ways

## Origins & Key Figures
Introduced as the central mechanism in Vaswani et al., *Attention Is All You Need*, 2017. The Q/K/V formulation and multi-head design are from that paper. Earlier soft attention work by Bahdanau et al. (2015) in sequence-to-sequence models was the direct predecessor.

## Related Packets
- requires **Embeddings** — attention operates on embedding vectors; the mechanism cannot be understood without knowing what it operates on
- extends **Transformer Architecture** — attention is the core operation that defines the transformer; this packet zooms in on the mechanism the architecture is built around
- extends **Transformer Layers** — each layer runs attention as its first sub-component; understanding layers requires understanding this first
- produces **Context Window** — the cost of computing attention across all token pairs is what creates the practical limit on context length