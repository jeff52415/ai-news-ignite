# MobiInfer: elastic expert caching and adaptive DMA

**Rank:** 6  
**Release date:** 2026-12-10  
**Area:** Inference & Infrastructure  
**Primary source:** MobiInfer Android v0.4.9 release notes  
**Availability:** Public repository and Android APK; model weights are downloaded separately.

## What Changed

MobiInfer streams MoE expert weights from flash to the Snapdragon Hexagon backend, using cross-layer prediction to prefetch experts. Version 0.4.9 adds a dynamic-window cache with per-layer slabs: it responds to Android’s `onTrimMemory` and system memory pressure by shrinking expert pools, then regrows them when resources permit. Adaptive DMA pacing throttles expert transfers during heavy inference to reduce UI frame drops. ([github.com](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.4.9))

## Why It Matters

The implementation offers mobile inference engineers techniques for trading cache capacity and transfer activity against memory pressure and UI responsiveness. Results will depend on the device, model, and memory budget.

## Evidence

**Kind:** Public implementation and developer-reported benchmarks  
**Independently validated:** no

The developers report reclaiming 1.85–5.60 GiB of expert cache in approximately 10 ms, with bit-exact output. They also report 34.1 tokens/s decode for Qwen4-35B-A3B Q2_K on Snapdragon 8 Elite Gen 5. These are developer-reported results, not independent measurements of the individual features. ([github.com](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.4.9))

A third-party repository summary describes the same design but draws on project materials rather than an independent reproduction. ([hotrepo.ai](https://hotrepo.ai/IPADS-SAI/Mobiinfer-Android))

## Links

- [MobiInfer Android repository](https://github.com/IPADS-SAI/Mobiinfer-Android) (repository)
- [v0.4.9 release](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.4.9) (release notes and APK)
- [HotRepo project summary](https://hotrepo.ai/IPADS-SAI/Mobiinfer-Android) (third-party summary)

## Assessment

- **Technical novelty:** meaningful — per-layer elastic slabs and DMA pacing adapt flash-backed expert streaming to mobile resource contention.
- **Practical significance:** medium — Android inference engineers targeting Snapdragon devices should test the approach under their own memory and UI workloads.
- **Confidence:** medium — the repository and release notes were checked; performance and feature effects remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Predicting and prefetching the next layer’s experts.
- Resizing per-layer expert slabs in response to Android memory pressure.
- Pacing expert DMA transfers to limit interference with the UI.
