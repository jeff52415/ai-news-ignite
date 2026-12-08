# inferd shared KV budget

**Rank:** 4  
**Release date:** 2026-12-01  
**Area:** Inference & Infrastructure  
**Primary source:** inferd 0.5.6 release notes  
**Availability:** Apache-2.0 source and release archive; opt in on supported Macs.

## What Changed

inferd 0.5.6 replaces fixed-at-start KV allocations with an **optional elastic budget** shared by supported engines on one Mac. Each engine retains a fixed virtual block space but maps memory in extents as needed; a ledger coordinates holdings across engines. An engine grows before evicting its own cache. When another needs room, it returns free extents first, then cold extents containing cached prefixes. Those prefixes go to SSD **only if the SSD tier is enabled**. ([github.com](https://github.com/Incept5-AI/inferd/releases/tag/v0.5.6))

Reclaim excludes running sequences, pinned contexts and waiting requests’ resume points, and respects each engine’s minimum. `GET /v1/memory` exposes leases and grow/reclaim events; `/metrics` exposes budget and reclaim counters. In this release, elastic KV applies to the Qwen3.8, 3.5 and 3.6 engine on macOS 26.4 or later—not all inferd engines or the DGX Spark frontend. ([github.com](https://github.com/Incept5-AI/inferd/releases/tag/v0.5.6))

## Why It Matters

Bursty colocated models can use KV capacity that fixed partitions would strand. Engineers can compare shared versus fixed budgets while measuring first-token latency, reclaim frequency and prefix recomputation. Faster handoffs may come at the cost of evicting another model’s useful cache. ([github.com](https://github.com/Incept5-AI/inferd/blob/v0.5.6/docs/SERVING.md))

## Evidence

**Kind:** Public implementation and developer-reported benchmark  
**Independently validated:** no

Incept5 reports that, on a Mac Studio running Flash-Next and the 27B model, an 8 GiB shared budget reduced the 27B’s median follow-up time to first token from 4.7 s to 0.3 s versus two fixed 4 GiB allocations. This is a **developer-reported** workload-specific result. ([github.com](https://github.com/Incept5-AI/inferd/releases/tag/v0.5.6))

A user reported deploying elastic KV and observing memory pressure and system hangs; they did not establish that elastic KV caused them. The maintainer subsequently investigated frontend memory use. This is a field report, not an independent reproduction of the benchmark. ([github.com](https://github.com/Incept5-AI/inferd/issues/24))

## Links

- [inferd repository](https://github.com/Incept5-AI/inferd) (repository)
- [inferd 0.5.6 release notes](https://github.com/Incept5-AI/inferd/releases/tag/v0.5.6) (release notes)
- [Serving guide at v0.5.6](https://github.com/Incept5-AI/inferd/blob/v0.5.6/docs/SERVING.md) (documentation)
- [Elastic KV feature request and field report](https://github.com/Incept5-AI/inferd/issues/24) (issue)

## Assessment

- **Technical novelty:** meaningful — extent-level mapping and a shared ledger let separate engines relinquish KV capacity without changing kernel indexing.
- **Practical significance:** medium — operators serving multiple supported models on one Mac should test it against fixed partitions under their own traffic.
- **Confidence:** medium — the release notes, serving guide and field report were checked; the latency improvement remains developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Ledger-coordinated cross-engine KV leases and extent reclamation.
- Cold-prefix eviction with optional SSD restoration.
- Lease, reclaim and prefix-recomputation observability.
