# LLaDA3.0-Air-Preview

**Rank:** 4  
**Release date:** 2026-12; exact day unverified  
**Area:** Model Releases  
**Primary source:** InclusionAI model card  
**Availability:** MIT-licensed weights and a documented SGLang configuration

## What Changed

LLaDA3.0-Air-Preview is a **text-only**, 124B-total-parameter mixture-of-experts model with 5.5B active parameters. It combines masked-block diffusion drafting with autoregressive verification in one model, rather than using a separate draft model. Training combines next-token prediction and masked-block reconstruction; a correction head rescores later draft candidates using earlier draft tokens.

## Why It Matters

Engineers can test self-speculative generation without deploying a separate draft model, and measure the latency–quality tradeoff against autoregressive decoding of the same model. The release is not a vision-language model.

## Evidence

**Kind:** Primary release and developer-reported benchmarks  
**Independently validated:** no

InclusionAI provides the model card, weights, and serving configuration. The developer reports a **2.49× speedup on general tasks** against autoregressive decoding of the same model. Third-party coverage corroborates the release but does not independently reproduce the benchmark.

## Links

- [Model card and weights](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) (weights and documentation)
- [SGLang implementation branch](https://github.com/AsaHIXx/sglang/tree/asahi/llada3_moe) (serving code)
- [Third-party release coverage](https://tsnmedia.org/inclusionai-llada3-air-preview/) (coverage)

## Assessment

- **Technical novelty:** meaningful — diffusion drafts and autoregressive verification are combined within a jointly trained model.
- **Practical significance:** high — inference engineers should try the published configuration to measure workload-specific speed and quality.
- **Confidence:** medium — the artifact and release coverage were checked, but performance remains developer-reported and the exact release day was not established.

## GitHub signal

**Ideas worth investigating:**

- Block-diffusion drafting and autoregressive verification in one serving path.
- Correction-head rescoring of later draft candidates.
