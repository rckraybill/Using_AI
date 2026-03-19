---
title: Transformer Architecture
aliases:
  - transformers
  - transformer model
  - attention architecture
  - Transformer architecture
  - transformer architecture
tags:
  - concept
  - machine-learning
  - deep-learning
  - context-engineering
domain: machine learning
type: concept
related:
  - Attention Mechanism
  - Embeddings
  - Context Window
  - Tokenization
  - Instruction-Tuned Models
---
## What It Is
A neural network architecture that processes sequences of tokens in parallel rather than one at a time. It uses [[attention mechanism]]s to let every part of the input directly influence every other part, regardless of distance. Introduced in 2017, it became the foundation for virtually all modern large language models.

## The Core Insight
Distance doesn't degrade signal. In prior architectures, information had to travel sequentially — meaning what happened at position 1 became diluted by the time the model reached position 100. Transformers collapse that distance: every token can attend directly to every other token in a single operation.

## How It Works
Input tokens are converted to embeddings, then passed through a stack of identical layers. Each layer has two components: a multi-head attention block and a feed-forward network. The attention block lets each token gather weighted information from all other tokens. The feed-forward network then processes each token's updated representation independently. This stack repeats N times (depth), with each layer building increasingly abstract representations.

| Component | Role |
|---|---|
| Embedding layer | Converts tokens to vectors |
| Multi-head attention | Lets tokens attend to each other |
| Feed-forward network | Processes each token's representation |
| Layer normalization | Stabilizes training across layers |
| Output projection | Maps final representations to predictions |

## When To Use It
Understanding transformer architecture is the prerequisite for making sense of why context engineering choices matter — why order affects output, why long contexts degrade, why certain prompt structures outperform others. You're not building one; you're reasoning about what's happening inside one.

## Limitations
Attention scales quadratically with sequence length — doubling the context roughly quadruples the compute. This is why context windows have ceilings and why longer isn't always better in practice. The architecture also has no inherent memory between conversations; everything must be in the active context window.

## Key Tensions
- **Depth vs. interpretability** — more layers produce more capable models but make it harder to understand what any individual layer is doing or why outputs emerge the way they do
- **Parallelism vs. sequential reasoning** — processing everything at once is computationally efficient but may disadvantage tasks that require strict step-by-step logic, which is part of why chain-of-thought prompting helps
- **Scale vs. cost** — larger models with more layers are more capable but the quadratic attention cost means longer contexts become prohibitively expensive quickly

## Origins & Key Figures
Vaswani et al., *Attention Is All You Need*, Google Brain, 2017. The paper introduced the architecture that replaced RNNs and LSTMs as the dominant sequence modeling approach. BERT (Devlin et al., 2018) and GPT (Radford et al., 2018) were the first major models to demonstrate its range.

## Related Packets
- requires **Tokenization** — tokens are the input unit the architecture operates on; tokenization must be understood first
- requires **Embeddings** — token embeddings are what the architecture actually processes; the two are inseparable at the input stage
- produces **Context Window** — the finite processing space is a direct consequence of how attention is computed across the full token sequence
- extends **Attention Mechanism** — attention is the core operation inside each layer; this packet is the architecture that wraps it
- produces **Transformer Layers** — layers are the repeating structural unit the architecture is built from
- extends **Instruction-Tuned Models** — instruction-tuned models are transformers with additional post-training; the architecture is the foundation they build on