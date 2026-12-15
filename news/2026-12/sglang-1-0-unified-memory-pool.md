# SGLang 1.0 unified memory pool

**Rank:** 2  
**Release date:** 2026-12-04  
**Area:** Inference & Infrastructure  
**Primary source:** SGLang v1.0.0 release notes  
**Availability:** Public source and release images; opt in with `--enable-unified-memory` for supported models. The feature is experimental.

## What Changed

For supported hybrid Mamba, Gated DeltaNet and sliding-window-attention models, the experimental option uses one byte arena for full-attention KV, sliding-window KV and recurrent state, rather than a fixed split between pools. An allocator manages the shared sub-pools.

This is **not wholly new in 1.0**: the v0.5.23 release notes already describe unified-memory features and fixes. Version 1.0 also rejects certain unsupported settings that 0.5 adjusted or ignored.

## Why It Matters

Sharing capacity may reduce stranded memory when request lengths and concurrency change. Serving teams should compare it with fixed pools using representative traffic, measuring admission, eviction, latency and out-of-memory behavior rather than assuming a throughput gain.

## Evidence

**Kind:** Public implementation and release notes  
**Independently validated:** no

The SGLang team published the release and implementation documentation. No independent performance reproduction of the unified pool was established; the capacity benefit remains workload-dependent.

## Links

- [SGLang v1.0.0 release notes](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) (release notes)
- [Memory-cache implementation overview](https://github.com/sgl-project/sglang/blob/v1.0.0/python/sglang/srt/mem_cache/README.md) (implementation documentation)
- [SGLang v0.5.23 release notes](https://github.com/sgl-project/sglang/releases/tag/v0.5.23) (prior release)

## Assessment

- **Technical novelty:** meaningful — a shared arena allocates capacity across KV and recurrent-state sub-pools instead of fixing their split in advance.
- **Practical significance:** medium — operators of supported hybrid models should test it in staging against their own traffic.
- **Confidence:** medium — release notes and implementation documentation were checked, but performance and production behavior were not independently validated.

## GitHub signal

**Ideas worth investigating:**

- Delay physical reuse of logically freed pages until in-flight forward passes can no longer touch them.
- Make capacity decisions against concrete sub-pool demand rather than relying on a single free-capacity estimate.
