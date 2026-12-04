# MiniMax M4

**Rank:** 5
**Release date:** 2026-12-03
**Area:** Model Releases
**Primary source:** MiniMax
**Availability:** Callable through MiniMax’s API and MiniMax Code. Weights were not available in the reviewed sources; MiniMax says it plans to release them after safety evaluations.

## What Changed

M4 is a natively multimodal mixture-of-experts model. Its MSA2 attention combines shared key-value heads, fine-grained block sparsity, compressed indexing, and two-layer lookahead. During decoding, the companion MFlashKV system places most KV-cache blocks on SSD while retaining hot blocks and indexes in high-bandwidth memory (HBM). Lookahead is intended to overlap index computation and SSD reads with the preceding layer’s computation.

## Why It Matters

Long-context agent workloads can exhaust accelerator memory with KV cache. The design aims to reduce that pressure without making SSD reads a decoding-latency bottleneck. Engineers evaluating long-running agents can test the model through the API, although they cannot yet independently deploy its serving architecture from the announced weights.

## Evidence

**Kind:** Primary release and developer-reported performance
**Independently validated:** no

MiniMax reports a fourfold reduction in per-token KV-cache requirements versus its previous attention version. It also claims that lookahead hides index computation and SSD loading during decoding. These are developer-reported results, not independently reproduced measurements. Reuters corroborated the launch date but did not independently validate the performance claims.

## Links

- [M4 announcement](https://www.minimax.io/blog/m4) (primary)
- [M4 repository](https://github.com/MiniMax-AI/MiniMax-M4) (repository)
- [Reuters launch report](https://www.itiger.com/news/2688040009) (reporting)

## Assessment

- **Technical novelty:** meaningful — sparse attention, lookahead, and SSD-backed cache management are combined to reduce accelerator-memory pressure.
- **Practical significance:** high — engineers building long-context agents should test the API against their own latency and quality requirements.
- **Confidence:** medium — the primary announcement, repository, and independent launch reporting were checked; performance and latency claims remain self-reported.

## GitHub signal

**Ideas worth investigating:**

- Sparse attention paired with SSD-backed KV-cache offloading.
- Multi-teacher on-policy distillation of specialist models into one model.
