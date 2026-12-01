# Dynamo v1.7.0

**Rank:** 1  
**Release date:** 2026-11-24  
**Area:** Inference & Infrastructure  
**Primary source:** NVIDIA Dynamo GitHub release  
**Availability:** Public source release, version-pinned packages and container images. 800000002  ([github.com](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0))

## What Changed

Dynamo adds deadline-ordered policy queues to request admission; rejecting requests that expire before admission is opt-in. For KV reuse, worker selection and fetch-source selection become a joint decision, and `kv.fetch` hints are restricted to sources in the target worker’s transfer island. 800000002  ([docs.nvidia.com](https://docs.nvidia.com/dynamo/reference/releases/v1-7-0))

Across pools, Global Router tracks load and can retain session affinity. An experimental Planner retuning loop replays traces, evaluates runtime-changeable settings against an objective, and can apply qualifying improvements; its simulation-based search also integrates with live Kubernetes planners. 800000002  ([github.com](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0))

## Why It Matters

Serving teams can test whether deadline ordering reduces missed latency objectives and whether topology-aware KV reuse reduces redundant prefill or transfer costs. Trace replay offers a way to compare tuning choices before applying them, though workload-specific gains remain to be measured.

## Evidence

**Kind:** Open-source implementation and developer release notes  
**Independently validated:** no

NVIDIA documents the mechanisms in its release notes, and the public pull requests describe the queue and joint KV-source selection implementations. No independent latency or throughput measurement was identified in this check. 800000002  ([github.com](https://github.com/ai-dynamo/dynamo/pull/17725))

The GitHub release is dated November 24; NVIDIA’s documentation lists general availability on November 23. 800000002  ([github.com](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0))

## Links

- [Dynamo v1.7.0 release notes](https://github.com/ai-dynamo/dynamo/releases/tag/v1.7.0) (release notes)
- [NVIDIA v1.7.0 documentation](https://docs.nvidia.com/dynamo/reference/releases/v1-7-0) (documentation)
- [Joint worker and KV-source selection](https://github.com/ai-dynamo/dynamo/pull/16701) (implementation)

## Assessment

- **Technical novelty:** Meaningful — admission deadlines and joint topology-aware cache selection combine established scheduling ideas within a distributed inference router.
- **Practical significance:** High — operators of latency-sensitive or cache-heavy Dynamo deployments should test these controls against their own traces.
- **Confidence:** Medium — the release notes and implementation pull requests were checked; performance and production benefits remain unverified independently.

## GitHub signal

**Ideas worth investigating:**

- Earliest-due-first policy queues with optional expiry enforcement.
- Joint worker and transfer-island-compatible KV-source selection.
- Trace-replay search over runtime-adjustable routing and planning parameters.
