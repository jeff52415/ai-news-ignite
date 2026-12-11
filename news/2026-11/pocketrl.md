# PocketRL

**Rank:** 2  
**Release date:** 2026-11-27 (paper submission; code-release date not verified)  
**Area:** Algorithms & Architectures  
**Primary source:** DualverseAI  
**Availability:** Public source repository and technical paper.

## What Changed

PocketRL targets memory use in reinforcement learning with verifiable rewards. Instead of keeping dense Adam state, ActGRA fits a low-rank basis to layer input activations using QR factorization, projects gradients into that basis, and lifts the resulting update back to the full weight matrix.

Generation and training share 16-bit weights rather than maintaining separate inference and full-precision master copies. A quantized rounding remainder preserves small updates that would otherwise be lost. ([dualverse-ai.github.io](https://dualverse-ai.github.io/pocketrl/))

## Why It Matters

The implementation gives engineers a testable approach to RL post-training when accelerator memory is the limiting resource. Its practical value depends on whether the memory savings and training quality hold for their models and workloads.

## Evidence

**Kind:** Open-source implementation and developer-reported benchmarks  
**Independently validated:** no

DualverseAI reports training a 7B model on one RTX 5090 without CPU offloading. The repository supplies training recipes, but no independent reproduction was established in this check. ([github.com](https://github.com/dualverse-ai/pocketrl))

## Links

- [PocketRL project page](https://dualverse-ai.github.io/pocketrl/) (primary)
- [PocketRL repository](https://github.com/dualverse-ai/pocketrl) (source code)
- [Technical paper](https://arxiv.org/abs/2611.37942) (primary)

## Assessment

- **Technical novelty:** meaningful — activation-fitted gradient projection and rounding remainders reduce persistent training state.
- **Practical significance:** high — engineers constrained by GPU memory should try the provided RLVR recipes.
- **Confidence:** medium — the project page, paper, and public implementation were checked; performance remains developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Fit the gradient projection basis to layer activations and periodically refit it.
- Store optimizer state in the projected space.
- Share training and inference weights while retaining quantized rounding remainders.
