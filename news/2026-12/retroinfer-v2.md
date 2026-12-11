# RetroInferV2

**Rank:** 1  
**Release date:** 2026-12; exact day unspecified  
**Area:** Inference & Infrastructure  
**Primary source:** Microsoft RetrievalAttention repository  
**Availability:** Public source on the repository’s `main` branch; the original implementation remains on `checkpoint-v1`. ([github.com](https://github.com/microsoft/RetrievalAttention))

## What Changed

RetroInferV2 extends the original sparse KV-cache retrieval system with three changes. Its attention estimator uses diagonal cluster-key variance to correct the first-order estimate. A parallel GPU-side CLOCK kernel takes over cache management from the original CPU-side control plane. A fused sparse-attention kernel combines exact and estimated attention while reading scattered GPU and CPU KV blocks without intermediate execution-buffer copies. ([github.com](https://github.com/microsoft/RetrievalAttention?utm_source=openai))

## Why It Matters

For long-context decoding, these changes offer a way to investigate whether reduced CPU orchestration and copying improve tiered-memory inference without sacrificing too much attention accuracy. The repository also supports CUDA Graph capture and provides benchmark scripts. ([github.com](https://github.com/microsoft/RetrievalAttention))

## Evidence

**Kind:** Open-source implementation and developer-reported benchmarks  
**Independently validated:** no

Microsoft’s repository describes the V2 implementation and reports improved accuracy and peak decoding throughput versus V1. The authors’ VLDB paper documents the original system and its GPU–CPU wave buffer; it does not independently validate the V2 claims. ([github.com](https://github.com/microsoft/RetrievalAttention))

## Links

- [RetrievalAttention repository](https://github.com/microsoft/RetrievalAttention) (repository)
- [RetroInfer: A Vector Storage Engine for Scalable Long-Context LLM Inference](https://www.vldb.org/pvldb/vol19/p1016-lu.pdf) (original-system paper)

## Assessment

- **Technical novelty:** meaningful — combines variance-aware estimation with GPU-resident cache control and fused sparse attention.
- **Practical significance:** high — engineers working on long-context, GPU–CPU inference should test it against their own workloads.
- **Confidence:** medium — the repository and original-system paper were checked, but V2 performance and accuracy claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Parallel GPU-side CLOCK cache management.
- Diagonal key-variance correction for attention estimation.
- Fused attention over scattered GPU and CPU KV blocks.
