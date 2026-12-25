# 3FS: Direct KV-Cache Client and Erasure Coding

**Rank:** 3  
**Release date:** 2026-12-18  
**Area:** Inference & Infrastructure  
**Primary source:** DeepSeek 3FS repository  
**Availability:** Public source repository, including the `vnext` branch and a KV-cache demo.

## What Changed

Compared with `main`, 3FS `vnext` adds erasure coding and a dedicated KV-cache client. Previously, KV-cache entries were stored as ordinary files; the new client accesses the storage service directly through its chunk API. ([github.com](https://github.com/deepseek-ai/3FS?ref=ssp.sh&utm_source=openai))

## Why It Matters

A shared storage tier can retain inference state independently of serving-instance memory, potentially enabling reuse across instances. Engineers should evaluate the capacity benefit against storage and network latency, cache compatibility, and operational complexity.

## Evidence

**Kind:** Open-source implementation and developer-reported production use  
**Independently validated:** no

DeepSeek publishes the client implementation and a demo covering reads and writes with replication and erasure coding. DeepSeek also reports using 3FS for inference KV-cache storage; its production results have not been independently reproduced here. ([github.com](https://github.com/deepseek-ai/3FS/?utm_source=openai))

## Links

- [3FS repository](https://github.com/deepseek-ai/3FS) (repository)
- [vnext branch history](https://github.com/deepseek-ai/3FS/commits/vnext/) (primary)
- [KV-cache client documentation](https://github.com/deepseek-ai/3FS/blob/vnext/src/client/kvcache/lib/README.md) (primary)
- [KV-cache demo](https://github.com/deepseek-ai/3FS/blob/vnext/deploy/demo/kvcache/README.md) (primary)
- [Independent release report](https://www.tokenpost.com/news/technology/78110) (reporting)

## Assessment

- **Technical novelty:** meaningful — Direct chunk access replaces file-based KV-cache storage, alongside an erasure-coded storage option.
- **Practical significance:** high — Engineers building large-scale inference platforms should evaluate the client and demo for shared-cache deployments.
- **Confidence:** medium — The public implementation and release reporting were checked; production performance and adoption remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Direct chunk-API access for inference KV-cache entries.
- Erasure-coded storage as an alternative to replicated cache data.
