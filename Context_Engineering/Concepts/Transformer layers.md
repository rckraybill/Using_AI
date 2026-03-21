---
title: Transformer Layers
aliases: [layers, transformer depth, neural network layers, hidden layers]
tags: [concept, machine-learning, deep-learning, context-engineering]
domain: machine learning
type: concept
related: [Transformer Architecture, Attention Mechanism, Embeddings, Instruction-Tuned Models]
---
## What It Is
The repeated processing stages stacked inside a transformer model. Each layer takes a set of token representations as input, refines them through attention and a feed-forward network, and passes the updated representations to the next layer. A model's depth is how many of these layers it has — GPT-3 has 96, smaller models may have 12 or 24.

## The Core Insight
Abstraction is built incrementally. Early layers capture low-level patterns — syntax, local word relationships, punctuation. Middle layers build phrase-level and semantic structure. Later layers handle abstract reasoning, task-relevant relationships, and context integration. The same token representation passes through all of them, becoming progressively richer and more abstract with each stage.

## How It Works
Each layer is structurally identical and contains two sub-components run in sequence:

1. **Multi-head attention** — lets each token gather information from all other tokens; produces a context-aware update to each token's representation
2. **Feed-forward network** — applies a two-layer fully connected network independently to each token's updated representation; this is where much of the model's factual knowledge is thought to be stored

Both sub-components use residual connections (the input is added back to the output) and layer normalization to stabilize training. The residual connection means each layer is learning a correction to the previous representation rather than building from scratch.

## When To Use It
Understanding layers helps explain capability differences between model sizes — a 7B parameter model and a 70B model aren't just different in size, they process context through fundamentally different depths of abstraction. It also contextualizes why fine-tuning on specific layers (as in LoRA and similar techniques) can efficiently shift model behavior without full retraining.

## Limitations
Individual layers are not interpretable in isolation — you cannot point to layer 14 and say "this is where syntax lives" with any precision. The residual connections mean information is distributed non-linearly across layers. Probing experiments give probabilistic signals about what different layers tend to encode, but it's not a clean mapping.

## Key Tensions
- **Depth vs. compute** — more layers increase model capability but also increase inference cost; for a given parameter budget, depth and width must be traded off against each other
- **Early vs. late layer relevance** — research suggests factual recall is concentrated in middle-to-late layers while syntactic processing is earlier, but in practice the distribution is fuzzy and task-dependent
- **Universality vs. specialization** — all layers are architecturally identical, yet they develop different functional roles through training; the same structure produces very different behaviors at different depths

## Origins & Key Figures
The stacked layer design comes directly from Vaswani et al., 2017. The residual connection design was borrowed from ResNets (He et al., 2016). Mechanistic interpretability work by Anthropic, EleutherAI, and others (2022–present) has produced the most detailed picture to date of what different layers actually encode.

## Related Packets
- extends **Transformer Architecture** — layers are the structural units the architecture is built from; this packet zooms in on one component of that architecture
- requires **Attention Mechanism** — the first and most important operation inside each layer; understanding layers requires understanding attention first
- requires **Embeddings** — layers take embeddings as input and produce refined embeddings as output; the two are linked at every stage of processing
- complements **Instruction-Tuned Models** — fine-tuning selectively adjusts layer weights; understanding what layers do contextualizes why fine-tuning works