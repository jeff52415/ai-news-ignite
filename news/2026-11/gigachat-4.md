# GigaChat 4

**Rank:** 9  
**Release date:** 2026-11-26  
**Area:** Model Releases  
**Primary source:** GigaChat  
**Availability:** Download instruction-tuned weights from Hugging Face. The 708B model is MIT-licensed; the 37B model uses Noncommercial License 1.0. ([huggingface.co](https://huggingface.co/ai-sage/GigaChat4-708B-A41B))

## What Changed

GigaChat 4 adds DeepSeek Sparse Attention (DSA) to the multi-head latent attention layers of the GigaChat 3.5 hybrid backbone. Both new MoE models interleave Gated DeltaNet and DSA layers at a 3:1 ratio: DeltaNet maintains a fixed-size recurrent state, while DSA selects 2,048 preceding tokens per query for attention. The final models have a configured context length of 1,048,576 tokens. ([giga.chat](https://giga.chat/blog/en/posts/gigachat-4))

The 708B model activates approximately 41B parameters per token; the 37B model activates approximately 4B. Unlike GigaChat 3.5’s separate checkpoints, each instruction-tuned model supports instant and reasoning modes within one checkpoint, selected per request. ([huggingface.co](https://huggingface.co/ai-sage/GigaChat4-708B-A41B))

## Why It Matters

The released weights let serving engineers test the memory and retrieval tradeoffs of recurrent state plus sparse attention at long context lengths, and compare reasoning modes without loading separate models. The 37B license limits use, while the 708B deployment has substantial hardware requirements. ([huggingface.co](https://huggingface.co/ai-sage/GigaChat4-708B-A41B))

## Evidence

**Kind:** Primary release, public weights and developer-reported benchmarks  
**Independently validated:** no

GigaChat published model cards, weights and an implementation repository. For the 708B model in reasoning mode, the developer reports 80.89% on SWE-bench Verified with a seven-hour timeout. This is a developer-reported result, not an independent reproduction; long-context quality and serving performance should be tested on the intended workload. ([huggingface.co](https://huggingface.co/ai-sage/GigaChat4-708B-A41B))

## Links

- [GigaChat 4 announcement](https://giga.chat/blog/en/posts/gigachat-4) (primary)
- [708B model card and weights](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) (weights)
- [37B model card and weights](https://huggingface.co/ai-sage/GigaChat4-37B-A4B) (weights)
- [GigaChat 4 repository](https://github.com/salute-developers/gigachat4) (implementation and technical report)

## Assessment

- **Technical novelty:** meaningful — DSA extends an existing hybrid recurrent/latent-attention backbone rather than replacing it.
- **Practical significance:** medium — serving and evaluation teams should try it where licensing and hardware permit.
- **Confidence:** medium — the announcement, model cards and repository were checked; benchmark results remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Interleave fixed-state Gated DeltaNet layers with indexed sparse latent attention for long-context retrieval.
- Reuse a single multi-token prediction layer recurrently for speculative decoding. ([github.com](https://github.com/salute-developers/gigachat4))
