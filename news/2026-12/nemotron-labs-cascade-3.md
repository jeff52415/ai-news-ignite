# Nemotron-Labs Cascade-3

**Rank:** 2  
**Release date:** 2026-12-18  
**Area:** Model Releases  
**Primary source:** NVIDIA Research  
**Availability:** Public weights on Hugging Face under OpenMDW 1.1; the model card documents vLLM and SGLang serving paths. ([research.nvidia.com](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/))

## What Changed

Cascade-3 post-trains the **same Nemotron-3-Nano base model used by Cascade-2**, rather than continuing from the Cascade-2 checkpoint. It combines Cascade reinforcement learning with multi-domain on-policy distillation; NVIDIA reports building nearly one million environments and tasks across domains including software engineering and terminal use. Its hybrid architecture combines Mamba, mixture-of-experts and attention layers, with approximately 3B of 30B parameters active per token. The detailed training report was still forthcoming on the release page. ([research.nvidia.com](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/))

## Why It Matters

The weights let engineering teams test agentic coding and tool use locally or in their own serving infrastructure. The active-parameter count may reduce per-token computation, but the full checkpoint and serving caches still determine memory needs.

## Evidence

**Kind:** Developer-reported benchmarks and independent community measurement  
**Independently validated:** yes, for a limited quantized-model evaluation

NVIDIA’s model card reports a **developer-reported 75.7** on SWE-bench Verified using mini-swe-agent. Separately, community maintainer spacecatjp evaluated quantized GGUF variants on coding and simulated-tool tasks and reported live OpenCode tests. Those measurements do not reproduce NVIDIA’s benchmark result or establish that the post-training caused an improvement over Cascade-2. ([huggingface.co](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B))

## Links

- [NVIDIA research release](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/) (primary)
- [NVIDIA model card and weights](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) (weights)
- [spacecatjp GGUF conversion and evaluation](https://huggingface.co/spacecatjp/Nemotron-Labs-Cascade-3-30B-A3B-GGUF) (independent measurement)

## Assessment

- **Technical novelty:** meaningful — the contribution is the combination of staged RL and multi-domain on-policy distillation applied to a shared base model, rather than a new base architecture.
- **Practical significance:** medium — teams building self-hosted coding agents should evaluate it against their own tasks and memory budget.
- **Confidence:** medium — the release, model card and a community evaluation were checked; training details and NVIDIA’s claimed benchmark performance remain unreplicated by that evaluation.
