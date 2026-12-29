# QVAC Grid

**Rank:** 6  
**Release date:** 2026-12-18  
**Area:** Inference & Infrastructure  
**Primary source:** QVAC  
**Availability:** Apache-2.0 source repository and OpenAI-compatible server.

## What Changed

Grid began as a port of SGLang, rebuilding its scheduler, memory pools, prefix cache and model-serving machinery as a C++20/LibTorch server. Scheduling, batching and GPU launches run without Python in the serving process. It also supports speculative decoding, in which a draft proposes tokens that the target model verifies together. ([github.com](https://github.com/tetherto/qvac-grid))

## Why It Matters

The implementation gives inference teams another serving architecture to evaluate for CPU-side overhead and GPU utilization. Its performance should be tested against existing engines using representative models, hardware and traffic—not inferred from the language change alone. ([yuxiaoba.github.io](https://yuxiaoba.github.io/tech/en/qvac-grid/))

## Evidence

**Kind:** Public implementation and developer-reported benchmarks  
**Independently validated:** no

QVAC reports that Grid delivered 24% higher aggregate output throughput than vLLM in a DeepSeek V4.1 Flash test with 64 concurrent users on eight H100s. All three engines used speculative decoding, and prefix caching was disabled; the result therefore does not establish performance for multi-turn workloads with shared prefixes. Guangba Yu independently analyzed the published method but did not report a reproduction. ([qvac.tether.io](https://qvac.tether.io/blog/introducing-qvac-grid))

## Links

- [Introducing QVAC Grid](https://qvac.tether.io/blog/introducing-qvac-grid) (primary)
- [QVAC Grid Under the Hood](https://qvac.tether.io/blog/qvac-grid-under-the-hood) (benchmark method)
- [QVAC Grid repository](https://github.com/tetherto/qvac-grid) (repository)

## Assessment

- **Technical novelty:** meaningful — the C++ serving loop ports and extends an existing inference architecture rather than introducing a fundamental decoding algorithm.
- **Practical significance:** medium — teams serving supported models on dedicated NVIDIA GPUs should benchmark it against their existing stack.
- **Confidence:** medium — the release, repository and benchmark method were checked; performance remains developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Per-model and per-GPU defaults for memory pools and CUDA graph buckets.
- Sharing draft and target model components to leave more memory for the KV cache.
- Prebuilt GPU kernel packages and out-of-process runtime compilation. ([github.com](https://github.com/tetherto/qvac-grid))
