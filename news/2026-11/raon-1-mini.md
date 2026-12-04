# Raon-1 mini

**Rank:** 10  
**Release date:** 2026-11-25  
**Area:** Model Releases  
**Primary source:** KRAFTON  
**Availability:** Apache-2.0 weights on Hugging Face, with serving forks and a separate DFlash2 draft model. Aju Press also reports the November 25 release. ([huggingface.co](https://huggingface.co/KRAFTON/Raon-1-mini))

## What Changed

Raon-1 mini is a 28.8B-parameter mixture-of-experts model with 4.3B active parameters per token. Its 18 fixed-state Raon Delta Attention layers decouple the erase and write gates used by Kimi Delta Attention; seven gated multi-head latent attention layers retain a growing KV cache. ([huggingface.co](https://huggingface.co/KRAFTON/Raon-1-mini))

Six request-selectable reasoning levels control output length. All except `max` use checkpoint-supplied steering vectors; `max` is unsteered. The `none` mode also closes the thinking block in the prompt, so it is an exception to prompt-invariant steering. ([huggingface.co](https://huggingface.co/KRAFTON/Raon-1-mini))

## Why It Matters

Engineers can test a latency–reasoning tradeoff without rewriting prompts for the thinking-enabled levels. The hybrid layout also offers a way to evaluate long-context memory costs when only a subset of layers maintains a growing KV cache. DFlash2 provides a separate speculative-decoding path whose benefit should be measured on the target workload. ([huggingface.co](https://huggingface.co/KRAFTON/Raon-1-mini))

## Evidence

**Kind:** Primary release and public implementation  
**Independently validated:** no

KRAFTON publishes the weights, model code, serving forks, and draft model. Its **developer-reported** estimates put the BF16 KV cache at about 8 KiB per token; benchmark results and any speculative-decoding benefits remain unverified here. ([huggingface.co](https://huggingface.co/KRAFTON/Raon-1-mini))

## Links

- [Raon-1 mini model card](https://huggingface.co/KRAFTON/Raon-1-mini) (weights and documentation)
- [DFlash2 draft model](https://huggingface.co/KRAFTON/Raon-1-mini-dflash2) (weights)
- [Raon vLLM fork](https://github.com/krafton-ai/vllm) (serving implementation)
- [Aju Press release report](https://www.ajupress.com/view/20261125152870767) (independent reporting)

## Assessment

- **Technical novelty:** meaningful — fixed-state delta attention, latent attention, and checkpoint-level effort steering are combined in a deployable MoE.
- **Practical significance:** medium — inference engineers should test effort levels and cache behavior against their own quality and latency requirements.
- **Confidence:** medium — the model card, artifacts, and release reporting were checked; performance and efficiency claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Request-level reasoning-effort steering in the serving fork.
- Fixed-state delta attention alongside cached latent attention.
- DFlash2 draft verification for speculative decoding.
