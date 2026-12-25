# NVIDIA Nemotron 3.5 Decision 8B

**Rank:** 1  
**Release date:** 2026-12-15  
**Area:** Model Releases  
**Primary source:** NVIDIA model card  
**Availability:** BF16 and NVFP4 weights on Hugging Face; NVIDIA API Catalog. Check the OpenMDW 1.1 license. ([huggingface.co](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16))

## What Changed

This dense Ministral 3–based model scores supplied answers at a readout position rather than generating an autoregressive response. In the default layout, it processes the evidence and each question separately with bidirectional attention.

An optional throughput layout shares one evidence read across multiple questions. The evidence does not attend to the questions in that layout, so predictions can differ from the default. ([huggingface.co](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16))

## Why It Matters

The structured interface is a candidate for tool routing, classification and escalation gates without generating answer text. Engineers should compare both attention layouts on their own workloads and calibrate decision thresholds: the model card cautions that its confidence values are not calibrated probabilities of correctness. ([huggingface.co](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16))

## Evidence

**Kind:** Third-party benchmark  
**Independently validated:** yes

Local.ai reports measurements for the NVFP4 model, including 47.2 ms single-shot latency on an RTX PRO 6000. This is a third-party measurement, not a guarantee for a particular serving configuration or routing workload. ([local.ai](https://local.ai/decision))

## Links

- [BF16 model card and weights](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16) (model card and weights)
- [NVFP4 model card and weights](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) (model card and weights)
- [Local.ai Decision Model Frontier](https://local.ai/decision) (third-party benchmark)

## Assessment

- **Technical novelty:** meaningful — a bidirectional decision interface scores bounded options directly, with an optional shared-evidence attention layout.
- **Practical significance:** high — agent engineers should test it for repeated routing and evaluation decisions.
- **Confidence:** high — the model card and a third-party measurement were checked; accuracy, latency and calibration remain workload-dependent.
