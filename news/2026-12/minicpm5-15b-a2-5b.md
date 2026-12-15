# MiniCPM5-15B-A2.5B

**Rank:** 3  
**Release date:** 2026-12-03  
**Area:** Model Releases  
**Primary source:** OpenBMB  
**Availability:** Apache 2.0 weights on Hugging Face, including BF16, GGUF and GPTQ variants, intermediate checkpoints, and a DSpark draft model. ([github.com](https://github.com/OpenBMB/MiniCPM/))

## What Changed

MiniCPM5-15B-A2.5B is a sparse MoE model with gated grouped-query attention and a 524,288-token context. OpenBMB reports 15B total and 2.5B activated parameters. Its prefetch-routing training targets earlier prediction of needed experts, complementing expert offloading. A separate DSpark model proposes tokens for target-model verification during speculative decoding. ([github.com](https://github.com/OpenBMB/MiniCPM/))

## Why It Matters

The base, mid-training, SFT and final checkpoints let engineers compare stages of training and post-training. The draft model and deployment recipes provide a basis for testing latency and throughput, although speculative decoding’s benefit depends on acceptance rate, quantization and workload. ([github.com](https://github.com/OpenBMB/MiniCPM/?utm_source=openai))

## Evidence

**Kind:** Public artifacts, developer-reported results and independent measurement  
**Independently validated:** yes

Artificial Analysis independently evaluated the model through OpenBMB’s API; this does not independently establish the claimed benefits of prefetch routing or DSpark. OpenBMB’s expert-prefetch accuracy and device-speed claims remain developer-reported. ([artificialanalysis.ai](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b/))

## Links

- [MiniCPM repository](https://github.com/openbmb/MiniCPM) (primary source)
- [Model weights and model card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) (artifact)
- [llama.cpp deployment guide](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/llama_cpp.md) (deployment)
- [Artificial Analysis evaluation](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b/) (independent measurement)

## Assessment

- **Technical novelty:** meaningful — combines sparse expert routing, prefetch-oriented training and a separately deployed speculative drafter.
- **Practical significance:** high — engineers working on local agents or post-training comparisons should try the checkpoints and benchmark their own workloads.
- **Confidence:** medium — artifacts and independent model evaluation were checked, but the specific prefetch and device-speed gains remain self-reported.

## GitHub signal

**Ideas worth investigating:**

- Prefetch-oriented routing for expert offloading.
- DSpark draft-token limits and acceptance rates with quantized targets.
- Differences between SFT-only and final post-trained checkpoints.
