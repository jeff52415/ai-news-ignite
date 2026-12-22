# TPU inference v0.35.0: speculative decoding with hybrid prefix caching

**Rank:** 2  
**Release date:** 2026-12-15  
**Area:** Inference & Infrastructure  
**Primary source:** vLLM TPU inference project  
**Availability:** Public source release, tag `v0.35.0`. ([github.com](https://github.com/vllm-project/tpu-inference/releases))

## What Changed

Previously, speculative decoding forced Mamba prefix caching off. The new path separates reusable, scheduler-managed recurrent-state checkpoints from contiguous scratch slots used to verify speculative tokens. It resolves state slots on device and copies block-boundary states after the kernel, allowing n-gram speculation and prefix caching to coexist without overwriting neighboring cached states. ([github.com](https://github.com/vllm-project/tpu-inference/pull/4032))

The release also supports multi-token-prediction speculation for native JAX hybrid attention/GDN models using a draft model with its own KV cache, including with prefix caching and data-parallel attention. ([github.com](https://github.com/vllm-project/tpu-inference/pull/4062))

## Why It Matters

TPU serving teams can test prefix reuse and speculative decoding together on multi-turn workloads. The separate scratch and checkpoint regions also provide a pattern for managing rollback states without corrupting shared prefix caches.

## Evidence

**Kind:** Public implementation and developer-reported benchmark  
**Independently validated:** no

The project’s merged implementation PRs describe the state-slot and cache changes. Developer **pv97 reports** 1.48× output throughput versus prefix caching alone on a single-host Qwen3.5-397B-A17B-FP8, TPU7x multi-turn agentic workload. That result has not been independently reproduced here. ([github.com](https://github.com/vllm-project/tpu-inference/pull/4032))

## Links

- [TPU inference releases](https://github.com/vllm-project/tpu-inference/releases) (release notes)
- [N-gram speculation with Mamba prefix caching](https://github.com/vllm-project/tpu-inference/pull/4032) (implementation and developer benchmark)
- [Device-side state slots and boundary copies](https://github.com/vllm-project/tpu-inference/pull/4007) (implementation)
- [MTP speculation for hybrid GDN models](https://github.com/vllm-project/tpu-inference/pull/4062) (implementation)

## Assessment

- **Technical novelty:** meaningful — the implementation reconciles speculative rollback checkpoints with scheduler-managed hybrid prefix caches.
- **Practical significance:** high — TPU serving teams running hybrid models should test it against their own multi-turn workloads.
- **Confidence:** medium — the release and merged implementation were checked; the performance result remains developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Separate contiguous verification scratch states from reusable prefix checkpoints.
- Resolve recurrent-state slots on device and export block-boundary states after the kernel.
- Allocate a separate draft KV cache for native JAX MTP models.
