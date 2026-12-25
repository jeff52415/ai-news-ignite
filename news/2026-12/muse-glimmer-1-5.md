# Muse Glimmer 1.5

**Rank:** 2  
**Release date:** 2026-12-18  
**Area:** Model Releases  
**Primary source:** Meta AI Research  
**Availability:** Public weights on Hugging Face, including quantized variants and DFlash-2 drafters; local serving through `muse-inference` and other runtimes.

## What Changed

Muse Glimmer 1.5 replaces the 1.0 model’s weights and vision encoder while retaining its text-decoder architecture: three sliding-window attention layers followed by one global-attention layer. Only the global layers need a full-length KV cache. ([dev.meta.ai](https://dev.meta.ai/docs/muse-glimmer?project_id=3419049911588389&team_id=2431753403985778&utm_source=openai))

The release includes INT4 and NVFP4 checkpoints produced with quantization-aware training, plus DFlash-2 draft models. During speculative decoding, a drafter proposes tokens for the target model to verify. The accompanying local inference engine exposes a serving interface and coding-agent integrations. ([dev.meta.ai](https://dev.meta.ai/docs/muse-glimmer/quantization?team_id=9489284844486759&utm_source=openai))

## Why It Matters

Engineers can test local multimodal agents with lower-precision weights and measure long-context KV-cache costs. Speculative decoding should be benchmarked against ordinary decoding on the intended workload: draft acceptance and runtime overhead determine whether it helps.

## Evidence

**Kind:** Independent local benchmark  
**Independently validated:** yes

Hugging Face user **pratikgx** published scripts, logs and measurements from an M5 Pro Mac mini. The tester reported that DFlash-2 improved generation speed at the shortest tested synthetic context but slowed it at longer contexts; a separate short vision response ran faster. The synthetic prompts used random-word filler, and the longest speed measurement was a single run, so the results should not be generalized to all workloads. ([huggingface.co](https://huggingface.co/datasets/pratikgx/muse-glimmer-15-30b-m5-pro-mac-mini-bench))

## Links

- [Meta technical release](https://research.meta.ai/blog/muse-glimmer-1-5) (primary)
- [Model getting-started guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) (documentation)
- [Mac mini measurements](https://huggingface.co/datasets/pratikgx/muse-glimmer-15-30b-m5-pro-mac-mini-bench) (independent benchmark)
- [muse-inference](https://github.com/meta-models/muse-inference) (implementation)

## Assessment

- **Technical novelty:** meaningful — quantization-aware-trained checkpoints and speculative drafters make an existing hybrid-attention architecture more practical to deploy locally.
- **Practical significance:** medium — engineers building local agents should test the checkpoints and decoding settings against their own memory and latency constraints.
- **Confidence:** high — the release and an independent local measurement were checked; broad quality and performance claims remain workload-dependent.

## GitHub signal

**Ideas worth investigating:**

- Use device-optimized prefill kernels for attention and INT4-by-INT8 matrix multiplication.
- Compare DFlash-enabled and ordinary decoding through the local serving interface. ([github.com](https://github.com/meta-models/muse-inference))
