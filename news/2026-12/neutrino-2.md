# Neutrino-2

**Rank:** 5  
**Release date:** 2026-12-23  
**Area:** Model Releases  
**Primary source:** Fermion Research  
**Availability:** Downloadable weights and optional draft head on Hugging Face; install the runtime with `pip install -U fermion-research`. The weights use the Fermion Community License 1.1: qualifying smaller organizations must register, and larger organizations need a commercial license. ([fermionresearch.com](https://fermionresearch.com/changelog/))

## What Changed

Neutrino-2 is a compressed, re-encoded version of the 26.4B-parameter looped Inkling-2-Mini reasoning model. Its weights occupy 4.80 GB, compared with 19.53 GB for the official release. An optional draft head proposes tokens for the main model to verify during speculative decoding. The runtime also offers Fermion-KV, a compressed alternative to an FP16 KV cache. ([fermionresearch.com](https://fermionresearch.com/changelog/))

## Why It Matters

The smaller checkpoint and cache make the model a candidate for local reasoning agents with limited memory. Engineers should compare tool calls, long reasoning runs, repetition and memory use against the original model before deployment. Early users have reported repeated tool calls and loops, despite Fermion reporting none in its benchmark prompts. ([tomshardware.com](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops))

## Evidence

**Kind:** Public weights and developer-reported benchmarks  
**Independently validated:** no

Fermion reports an average score of 86.97% across nine benchmarks, versus 88.01% for the official release. On a fanless 16 GB M5 MacBook Air, Fermion reports 102.1 tokens per second for structured decoding with the draft head and 44.4 without it. These are developer measurements, not independently reproduced results. ([fermionresearch.com](https://fermionresearch.com/changelog/))

Independent users have reported running the model and encountering loops, but those anecdotes do not validate Fermion’s aggregate benchmark or speed claims. ([tomshardware.com](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops))

## Links

- [Fermion release changelog](https://fermionresearch.com/changelog/) (release notes)
- [Neutrino-2 weights](https://huggingface.co/FermionResearch/Neutrino-2) (weights)
- [Neutrino-2 draft head](https://huggingface.co/FermionResearch/Neutrino-2-Draft) (weights)
- [Fermion technical release](https://www.fermionresearch.com/research/neutrino-2/) (technical report)
- [Tom’s Hardware coverage](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops) (third-party reporting)

## Assessment

- **Technical novelty:** meaningful — combines aggressive compression of a looped model with an optional speculative draft head and runtime KV-cache compression.
- **Practical significance:** medium — engineers building memory-constrained local agents should test it against the original on their own workloads.
- **Confidence:** medium — the release date, artifacts and reported measurements were checked; benchmark and speed claims remain developer-reported.
