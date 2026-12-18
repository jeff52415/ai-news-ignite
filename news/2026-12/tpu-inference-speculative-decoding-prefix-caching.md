# TPU inference speculative decoding with recurrent prefix caching

**Rank:** 1  
**Release date:** 2026-12-15  
**Area:** Inference & Infrastructure  
**Primary source:** vLLM TPU inference v0.35.0  
**Availability:** Public source and release tag.

## What Changed

Hybrid models can retain Mamba/Gated DeltaNet prefix caching while using n-gram speculative decoding. Previously, speculative verification forced that prefix cache off. The implementation partitions recurrent state into scheduler-owned prefix checkpoints and per-request verification scratch slots. Device-side slot resolution selects the starting state; after verification, a read offset selects the last accepted checkpoint, while block-boundary states are copied into scheduler slots for later reuse. ([github.com](https://github.com/vllm-project/tpu-inference/releases/tag/v0.35.0))

The release also supports MTP drafting for native JAX hybrid models, with a separate draft KV cache and the same recurrent-state pipeline. The combined prefix-cache path requires the batched RPA kernel and pipeline parallelism of one; n-gram disables asynchronous scheduling. ([github.com](https://github.com/vllm-project/tpu-inference/pull/4062))

## Why It Matters

The separation lets a serving system roll back rejected speculative tokens without sacrificing reusable block-aligned recurrent checkpoints. TPU operators serving repeated prefixes can evaluate speculative decoding without automatically losing prefix-cache savings, though scratch-state memory and workload-dependent latency remain relevant tradeoffs.

## Evidence

**Kind:** Public implementation and developer-reported tests and benchmark  
**Independently validated:** no

The implementation author reports TPU end-to-end parity and boundary-checkpoint reuse tests on Qwen3.5-4B. For a single-host Qwen3.5-397B-A17B-FP8 multi-turn workload on TPU7x with tensor parallelism of eight, the developer reports **1.48× output throughput** over prefix caching without speculation. Average time to first token was higher in that comparison; the result should not be generalized without workload-specific testing. ([github.com](https://github.com/vllm-project/tpu-inference/pull/4032))

## Links

- [v0.35.0 release](https://github.com/vllm-project/tpu-inference/releases/tag/v0.35.0) (release notes)
- [N-gram and prefix-cache implementation](https://github.com/vllm-project/tpu-inference/pull/4032) (implementation and benchmark)
- [State-slot resolution and boundary copies](https://github.com/vllm-project/tpu-inference/pull/4007) (implementation)
- [Native JAX hybrid MTP support](https://github.com/vllm-project/tpu-inference/pull/4062) (implementation)

## Assessment

- **Technical novelty:** meaningful — separates speculative rollback checkpoints from reusable recurrent-state block boundaries.
- **Practical significance:** high — TPU operators serving hybrid models with repeated prefixes should test it against their own traffic and memory constraints.
- **Confidence:** medium — release notes and implementation PRs were checked; correctness results and performance remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Partition recurrent-state storage between scheduler-owned cache blocks and per-request verification scratch groups.
- Resolve state slots on device and copy only block-boundary checkpoints for subsequent prefix reuse.
