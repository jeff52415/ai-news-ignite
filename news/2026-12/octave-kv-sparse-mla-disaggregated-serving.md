# Octave KV extends 3-bit caching to sparse MLA and disaggregated serving

**Rank:** 3  
**Release date:** 2026-12-30  
**Area:** Inference & Infrastructure  
**Primary source:** AMD ROCm Blog  
**Availability:** Public vLLM pull requests and a ROCm/MAD recipe; the checked integration PRs remain open. ([github.com](https://github.com/vllm-project/vllm/pull/74174))

## What Changed

Previously, Octave KV targeted dense grouped-query attention on a single node. The extension adds MI355X kernels and `octave3_mla` for sparse multi-head latent attention: it rotates and quantizes MLA latents to 3-bit codes, retains RoPE dimensions in FP8, and folds the rotation into model weights to avoid an inverse rotation during decode.

For disaggregated serving, MoRI-IO transfers packed rows to their owning decode ranks. Each rank attends over its shard directly from packed storage; partial attention results are combined using log-sum-exp. Prefill instead expands required cached pages and uses existing sparse-attention kernels. The integration also supports a separate compressed format for MiniMax-M3’s block-sparse GQA layers. ([rocm.blogs.amd.com](https://rocm.blogs.amd.com/software-tools-optimization/di-octavekv-mi355x/README.html?utm_source=openai))

## Why It Matters

The implementation connects compression to cache layout, GPU kernels, distributed attention and KV transfer. That makes it useful for evaluating whether lower cache capacity pressure translates into serving throughput, rather than assuming quantization alone delivers a gain.

## Evidence

**Kind:** Primary release, public implementation and developer-reported benchmarks  
**Independently validated:** no

AMD measured the system on two eight-GPU MI355X nodes. In its tests, developer-reported AgentX throughput improved when the stock decode cache became capacity-bound; at lower load, MiniMax-M3 throughput was up to 10% lower with Octave. AMD also reported GSM8K scores within one percentage point of stock on its tested models. The public recipe includes vendored patches; no independent reproduction was found. ([rocm.blogs.amd.com](https://rocm.blogs.amd.com/software-tools-optimization/di-octavekv-mi355x/README.html?utm_source=openai))

## Links

- [AMD engineering explanation](https://rocm.blogs.amd.com/software-tools-optimization/di-octavekv-mi355x/README.html) (primary)
- [Sparse MLA implementation](https://github.com/vllm-project/vllm/pull/74174) (repository)
- [MI355X kernel implementation](https://github.com/vllm-project/vllm/pull/74175) (repository)
- [ROCm/MAD reproduction recipe](https://github.com/ROCm/MAD/pull/352) (repository)

## Assessment

- **Technical novelty:** meaningful — the contribution combines rotated low-bit MLA storage with packed-row transfer and distributed sparse decode.
- **Practical significance:** high — engineers serving long-context workloads on MI355X should test it where decode KV capacity is a bottleneck.
- **Confidence:** medium — the implementation and recipe are public, but performance and accuracy results remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Fold the MLA cache rotation into projection weights.
- Route packed KV rows to their decode-context-parallel owners.
- Merge shard-local sparse attention using log-sum-exp.
