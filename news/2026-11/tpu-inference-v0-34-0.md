# TPU inference v0.34.0

**Rank:** 4  
**Release date:** 2026-11-24  
**Area:** Inference & Infrastructure  
**Primary source:** vLLM TPU inference project  
**Availability:** Public source and release notes at the `v0.34.0` tag.

## What Changed

With `enable_sp`, attention data parallelism active, and attention tensor parallelism greater than one, supported MoE backends keep the residual stream token-sharded across layers instead of resharding at each layer. The supported backends are GMM_EP, ROUTING_MOE, and FUSED_EP_MOE_V2. ([github.com](https://github.com/vllm-project/tpu-inference/releases/tag/v0.34.0))

The existing `batched_rpa` attention kernel gains wide-block sizing and a manually triple-buffered pipeline with KV writeback during the step. Hybrid GDN/Mamba speculative decoding gains request-state and attention-metadata plumbing, but not the complete feature. ([github.com](https://github.com/vllm-project/tpu-inference/releases/tag/v0.34.0))

## Why It Matters

Keeping residuals sharded can reduce repeated data movement in supported TPU MoE deployments. The attention path is worth profiling for latency, throughput, and memory effects; the release does not establish a general performance gain.

## Evidence

**Kind:** Public implementation and developer-described tests  
**Independently validated:** no

The vLLM TPU inference project published the release and implementation changes. The attention pull request lists correctness tests, but no independent performance reproduction was established. ([github.com](https://github.com/vllm-project/tpu-inference/releases/tag/v0.34.0))

## Links

- [TPU inference v0.34.0 release](https://github.com/vllm-project/tpu-inference/releases/tag/v0.34.0) (release notes)
- [Batched RPA changes](https://github.com/vllm-project/tpu-inference/pull/3941) (implementation)
- [Hybrid speculative-decoding plumbing](https://github.com/vllm-project/tpu-inference/pull/3971) (implementation)

## Assessment

- **Technical novelty:** meaningful — persistent token sharding removes layer-by-layer resharding in supported MoE configurations.
- **Practical significance:** high — TPU MoE serving engineers should profile the applicable configurations against their existing setup.
- **Confidence:** medium — release notes and implementation pull requests were checked; performance effects remain unverified independently.

## GitHub signal

**Ideas worth investigating:**

- Keep MoE residual streams token-sharded across layers under attention data parallelism.
- Triple-buffer batched attention with in-step KV writeback.
