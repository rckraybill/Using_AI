---
title: Inference Loop
aliases: [Inference Loop, Inference loop, inference loop, forward pass loop, token generation, autoregressive generation]
tags: [concept, machine-learning, context-engineering, llm]
domain: machine learning
type: concept
related: [Transformer Architecture, Attention Mechanism, Context Window, Tokenization, Embeddings, Transformer Layers]
---

# Inference Loop

## What It Is
The process by which a language model generates a response — one token at a time. Each token is predicted by running the entire context through the transformer once, appending the result to the page, and repeating until the response is complete. A 200 token response is 200 complete forward passes, each reading the full context window.

## The Core Insight
The model is not reading your message and then writing a response. It is predicting what comes next on a document, one word at a time, where each predicted word immediately becomes part of the document the next prediction reads from. There is no separate reasoning stage, no internal scratchpad hidden from the process — everything the model "thinks" has to be written onto the page to influence what follows.

## How It Works
Each time you send a message, the following sequence runs:

1. The full context window is assembled — system prompt, conversation history, your new message, all as one document
2. The transformer runs one forward pass across the entire document
3. The output is a probability distribution over every token in the vocabulary — which token is most likely to come next
4. One token is selected and appended to the document
5. The transformer runs another complete forward pass on the now-longer document
6. Repeat until the model predicts a stop token or hits a length limit

The weights of the model are fixed throughout this process. The only thing changing on each pass is the document — it grows by one token each time.

| Pass | Document State |
|---|---|
| Pass 1 | System prompt + history + your message |
| Pass 2 | Above + response token 1 |
| Pass 3 | Above + response token 2 |
| Pass N | Above + response token N-1 |

## When To Use It
Understanding the inference loop reframes almost every context engineering decision. Prompt placement, chain-of-thought design, compaction strategy, and why the model can contradict itself mid-response — all of these make more sense when you understand that generation is a document being extended one token at a time rather than a thought being translated into text.

## Limitations
Because each token is committed before the next is predicted, the model cannot revise. A bad early token becomes context that pulls subsequent tokens in the wrong direction. There is no backtracking, no internal draft-and-revise cycle. The response is the first draft, always. This is one reason why asking the model to reason before answering — chain-of-thought — produces better results: the reasoning tokens create better context for the answer tokens that follow.

## Key Tensions
- **Committed output vs. quality** — each token is irrevocable once selected; errors early in a response can cascade through everything that follows, with no mechanism for the model to catch and correct them
- **Cost vs. response length** — inference cost scales with both context length and response length; a long response against a large context window means many expensive forward passes, which is why verbose models cost significantly more to run than concise ones
- **Temperature vs. consistency** — each token selection involves some randomness controlled by a temperature setting; higher temperature produces more varied output but also more risk of an unlikely token cascading into an unexpected direction

## Origins & Key Figures
Autoregressive generation — predicting the next token conditioned on all previous tokens — predates transformers and goes back to early language modeling work. The application to large-scale transformers was established by GPT (Radford et al., OpenAI, 2018). The specific mechanics of how inference cost scales with context length and response length have become increasingly important as models have grown and inference costs have become a production concern.

## Related Packets
- requires **[[Transformer Architecture]]** — each forward pass is one complete run through the transformer; the inference loop is the architecture in motion
- requires **[[Context Window]]** — the document being extended on each pass lives in the context window; the loop and the window are inseparable
- requires **[[Attention Mechanism]]** — attention is computed fresh across the full document on every pass; understanding attention explains why each token has access to everything written before it
- requires **[[Tokenization]]** — the unit being predicted and appended on each pass is a token; the loop operates entirely in token space
- exemplifies **[[Transformer Architecture]]** — the inference loop is the concrete, runtime expression of what the transformer architecture actually does
- complements **[[Transformer Layers]]** — each forward pass runs the full document through every layer in sequence; the loop is what makes layers meaningful in practice