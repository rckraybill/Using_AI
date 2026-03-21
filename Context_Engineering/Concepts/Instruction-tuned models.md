---
title: Instruction-Tuned Models
aliases: [instruction tuning, RLHF, fine-tuning, chat models, aligned models, SFT]
tags: [concept, machine-learning, context-engineering, llm, alignment]
domain: machine learning
type: concept
related: [Transformer Architecture, Transformer Layers, Prompt Engineering, Context Window]
---
## What It Is
A base language model that has been further trained to follow instructions, answer questions, and engage in dialogue rather than simply predict the next token in a document. Instruction tuning is a post-training process applied on top of a pretrained transformer. The result is what most people interact with as a "chat model" or "assistant."

## The Core Insight
Pretraining teaches a model what language looks like. Instruction tuning teaches it what a helpful response looks like. These are different objectives — a base model given "What is the capital of France?" is equally likely to continue with more questions as it is to answer. An instruction-tuned model has learned that a question is a cue to produce an answer.

## How It Works
Instruction tuning typically involves two stages applied after standard pretraining:

1. **Supervised Fine-Tuning (SFT)** — the model is trained on a curated dataset of instruction-response pairs, learning to map inputs that look like instructions to outputs that look like helpful responses
2. **Reinforcement Learning from Human Feedback (RLHF)** — human raters compare model outputs and a reward model is trained on their preferences; the language model is then fine-tuned to maximize that reward signal, pushing it toward outputs humans rate as more helpful, harmless, and honest

Some approaches replace RLHF with Direct Preference Optimization (DPO), which achieves similar alignment without the separate reward model.

| Stage | What It Teaches |
|---|---|
| Pretraining | Language patterns, world knowledge |
| SFT | Instruction-following format |
| RLHF / DPO | Human preference alignment |

## When To Use It
Understanding the distinction between base and instruction-tuned models matters when choosing a model for a task, interpreting unexpected model behavior, and designing system prompts. Instruction-tuned models are more sensitive to prompt framing than base models — the fine-tuning process has made them responsive to the style and structure of how instructions are written, not just their content.

## Limitations
Instruction tuning can reduce a model's raw capability on certain tasks — the alignment process optimizes for human preference, which is not always the same as optimizing for correctness. Fine-tuned models can become overly cautious, verbose, or sycophantic as artifacts of training on human rater preferences. They also tend to be more format-sensitive than base models, sometimes failing on tasks simply because the prompt doesn't match patterns seen in fine-tuning data.

## Key Tensions
- **Helpfulness vs. alignment** — RLHF pushes models toward outputs humans rate positively, but human raters sometimes prefer confident-sounding wrong answers over hedged correct ones; the training signal is imperfect
- **General instruction following vs. specialized capability** — instruction tuning on broad data produces versatile assistants but may reduce peak performance on specialized domains compared to a domain-specific fine-tune
- **Prompt sensitivity** — instruction-tuned models respond to framing, tone, and structure in ways base models don't; this is useful when understood but a source of fragility when it isn't

## Origins & Key Figures
InstructGPT (Ouyang et al., OpenAI, 2022) was the landmark paper demonstrating that RLHF significantly improved instruction-following behavior and human preference ratings. FLAN (Wei et al., Google, 2021) showed the power of fine-tuning on diverse instruction datasets. Constitutional AI (Anthropic, 2022) introduced an alternative alignment approach using AI feedback rather than exclusively human feedback.

## Related Packets
- extends **Transformer Architecture** — instruction-tuned models are transformers; tuning modifies the weights of the same architecture without changing its structure
- complements **Transformer Layers** — fine-tuning techniques like LoRA selectively update specific layers; understanding layer function contextualizes why targeted fine-tuning works
- produces **Prompt Engineering** — instruction-tuned models are the target of prompt engineering; the techniques only apply because fine-tuning has made the model sensitive to instruction framing
- complements **Context Window** — instruction-tuned models process system prompts, history, and queries within the same context window; the tuning process shapes how the model weights different parts of that window