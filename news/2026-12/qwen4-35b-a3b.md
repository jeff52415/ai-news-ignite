# Qwen4-35B-A3B

**Rank:** 6  
**Release date:** 2026-12-04  
**Area:** Model Releases  
**Primary source:** Qwen  
**Availability:** Apache-2.0 weights on Hugging Face; the model card documents serving with vLLM and SGLang.

## What Changed

This multimodal mixture-of-experts model brings the hybrid architecture previewed in Qwen3.8-Flash-Next to a smaller open-weight checkpoint. Its decoder repeats a four-layer pattern: three Gated DeltaNet layers maintain fixed-size recurrent state, while a sparse-attention layer selects context blocks for token-level retrieval. Each is followed by an MoE layer. Four gated residual streams regulate information flow, and a layer-2 embedding table looks up hashed bigrams and trigrams. 2606source7([huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B))

The model card lists 35B main parameters with 3B activated, plus 20B n-gram embedding parameters and 2B multi-token-prediction parameters. Its stated native context is 1,048,576 tokens. 2606source7([huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B))

## Why It Matters

Engineers can test a long-context serving design that combines fixed-size recurrent state with a sparse-attention KV cache. The large embedding table is an additional memory-planning consideration; vLLM describes offloading it to host memory. Actual latency and memory depend on the runtime and hardware. 2606source7([vllm.ai](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b))

## Evidence

**Kind:** Public weights and third-party serving measurement  
**Independently validated:** yes

Qwen published the weights and architecture description. The vLLM team and Inferact report their own serving measurements: on one B300, an FP8 checkpoint generated **514 tokens/s** for a single request on SPEED-Bench prompts. This is a **runtime-developer-reported** result for that configuration, not an independent reproduction of Qwen’s model-quality benchmarks. 2606source7([huggingface.co](https://huggingface.co/Qwen/Qwen4-35B-A3B))

## Links

- [Model card and weights](https://huggingface.co/Qwen/Qwen4-35B-A3B) (primary artifact)
- [vLLM serving report](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) (third-party implementation and measurement)
- [Qwen4 repository](https://github.com/QwenLM/Qwen4) (architecture and documentation)

## Assessment

- **Technical novelty:** meaningful — the checkpoint combines recurrent state, indexed sparse attention, gated residual streams, and n-gram embeddings, but follows an architecture already previewed in Qwen3.8-Flash-Next.
- **Practical significance:** high — engineers building long-context or multimodal serving systems should test its memory and throughput on their own workloads.
- **Confidence:** high — the public model card and a third-party serving measurement were checked; Qwen’s model-quality claims and the runtime team’s measurements remain publisher-reported.

## GitHub signal

**Ideas worth investigating:**

- Offload the n-gram table to host memory and overlap retrieval with computation.
- Use a lightweight indexer to select sparse-attention blocks while retaining recurrent state in the other layers. 2606source7([github.com](https://github.com/QwenLM/Qwen4))
