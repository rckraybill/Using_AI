---
title: Embeddings
aliases: [embedding, vector representation, token embedding, word vectors, semantic vectors]
tags: [concept, machine-learning, deep-learning, context-engineering, rag]
domain: machine learning
type: concept
related: [Transformer Architecture, Attention Mechanism, Tokenization, Transformer Layers, Retrieval-Augmented Generation]
---
## What It Is
A way of representing discrete things — tokens, words, sentences, documents — as points in a high-dimensional vector space. Things that are semantically similar end up geometrically close together. The vectors are dense lists of floating-point numbers, typically hundreds to thousands of dimensions, that encode meaning in their spatial relationships.

## The Core Insight
Meaning becomes geometry. Once language is encoded as vectors, semantic relationships become mathematical operations — similarity is distance, analogy is vector arithmetic, and search becomes nearest-neighbor lookup. This is what makes it possible for a model to reason about meaning rather than just pattern-match on characters.

## How It Works
During training, the model learns an embedding for each token in its vocabulary — essentially a lookup table where each token ID maps to a high-dimensional vector. These initial embeddings are then transformed by each transformer layer through the attention mechanism, producing context-aware representations where the same token gets a different final vector depending on what surrounds it.

For retrieval use cases, a separate embedding model encodes entire chunks of text into single vectors. These are stored in a vector database and searched by computing cosine similarity or dot product between a query vector and stored vectors.

| Use | What Gets Embedded | Purpose |
|---|---|---|
| Model input | Individual tokens | Feed into transformer layers |
| Contextual representation | Token in context | Capture meaning given surroundings |
| Retrieval (RAG) | Text chunks | Enable semantic search |

## When To Use It
Embeddings are the foundation of RAG systems — understanding them explains why chunking strategy matters, why similar-sounding queries can retrieve different results, and why embedding model choice affects retrieval quality before any prompt is written. If you're building any retrieval pipeline, you need a working model of this.

## Limitations
Embeddings compress meaning into a fixed-size vector — information is inevitably lost. They struggle with negation ("not happy" and "happy" may be geometrically close), with rare or highly technical vocabulary that wasn't well-represented in training data, and with concepts that are domain-specific enough to sit in sparse regions of the space. The embedding space is also not human-interpretable — you cannot read what any individual dimension means.

## Key Tensions
- **Compression vs. fidelity** — a single vector must represent an entire chunk of text; longer chunks capture more context but the single-vector bottleneck means fine-grained details can be lost
- **General vs. domain-specific embeddings** — general-purpose embedding models perform well across many tasks but a model fine-tuned on your domain will often significantly outperform them on retrieval; the tradeoff is maintenance cost
- **Static vs. contextual embeddings** — earlier approaches gave each word one fixed vector; transformer-based embeddings are contextual, meaning the same token gets different vectors in different contexts, which is more powerful but harder to reason about

## Origins & Key Figures
Word2Vec (Mikolov et al., Google, 2013) demonstrated that meaningful geometry emerges in learned word vectors. GloVe (Pennington et al., Stanford, 2014) extended this. Contextual embeddings emerged from ELMo (Peters et al., 2018) and became central to BERT (Devlin et al., 2018). Sentence-BERT (Reimers & Gurevych, 2019) made sentence-level embeddings practical for retrieval.

## Related Packets
- requires **Tokenization** — tokenization happens before embedding; what gets tokenized determines what gets embedded
- extends **Transformer Architecture** — each transformer layer transforms token embeddings; the architecture is essentially a series of embedding refinements
- complements **Attention Mechanism** — attention operates on embedding vectors and produces updated embeddings; the two are inseparable in practice
- produces **Retrieval-Augmented Generation** — embeddings are the mechanism that makes semantic retrieval possible; RAG without understanding embeddings is a black box