# DFly2: target-cache reuse for speculative decoding

**Rank:** 3  
**Release date:** 2026-11-26  
**Area:** Inference & Infrastructure  
**Primary source:** Tencent AngelSpec  
**Availability:** Public training code and draft weights. The DeepSeek-V4.1-Flash model card says vLLM serving support is in progress. 3source3 ([github.com](https://github.com/Tencent/AngelSpec))

## What Changed

DFly2 is a block-parallel drafter for sparse-attention targets. Instead of maintaining a separate drafter KV cache, each draft layer reads the cache and sparse-index selections of a paired target layer. It runs no drafter indexer and does not participate in prefill. The November 26 release expanded the available training support and weights; AngelSpec had first added DFly2 training on November 18. 3source3 ([huggingface.co](https://huggingface.co/AngelSlim/DS-V4.1-Flash-DFly2-B6))

## Why It Matters

Reusing target state avoids a persistent drafter KV cache and a separate sparse-selection pass. This is worth testing for long-context serving, particularly with prefill/decode disaggregation. Measure end-to-end latency and throughput as well as decode speed: faster decoding alone need not make a request faster.

## Evidence

**Kind:** Open-source implementation and developer-reported benchmarks  
**Independently validated:** no

Tencent’s repository reports that, on GLM-5.3-Flash MemAgent with greedy decoding and concurrency one, DFly2 achieved **2.20× decode speed** but **0.98× end-to-end speed**, both relative to autoregressive decoding. These are developer-reported results, not an independent reproduction. The repository and model card describe the released implementation and weights. 3source3 ([github.com](https://github.com/Tencent/AngelSpec))

## Links

- [AngelSpec repository](https://github.com/Tencent/AngelSpec) (repository)
- [DFly2 technical report](https://arxiv.org/abs/2611.34776) (paper)
- [AngelSpec draft weights](https://huggingface.co/collections/AngelSlim/angelspec) (model collection)

## Assessment

- **Technical novelty:** meaningful — the drafter combines target KV and sparse-index reuse to avoid its own persistent cache and indexer.
- **Practical significance:** high — engineers serving supported sparse-attention models should test it against their own latency, throughput, and memory baselines.
- **Confidence:** medium — the repository and model card corroborate the mechanism and availability; performance remains developer-reported, and serving support varies.

## GitHub signal

**Ideas worth investigating:**

- Pair draft layers with target sparse-attention layers to reuse their KV and selected positions.
- Keep the drafter out of prefill and evaluate the resulting prefill-to-decode handoff.
