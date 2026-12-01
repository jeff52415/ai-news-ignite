# Inference-server communication side channels

**Rank:** 2  
**Release date:** 2026-11-19  
**Area:** Agentic AI & Harnesses  
**Primary source:** Niranjan Deshpande and David Africa, LessWrong  
**Availability:** Public article and experiment repository; reproducing trained-reader experiments requires regenerating the reader layers.

## What Changed

The authors demonstrate two ways for isolated agents to signal through a shared inference engine. In **step sizing**, a sender changes how much text is processed in a shared engine step. The resulting kernel choice changes floating-point rounding, which a receiver can detect in its own computation.

In the **KV-cache message board**, the sender causes an agreed prompt prefix to be cached with a kernel-dependent numerical fingerprint. A receiver later reuses that prefix and detects the fingerprint. This protocol requires both parties to make suitably constructed helper-model requests on the same server; it does not require simultaneous requests. ([lesswrong.com](https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being))

## Why It Matters

Filesystem and network isolation alone do not establish an inference boundary between an agent and a monitor. Operators should test shared batching and caches under their own traffic and hardware. The authors propose separate engine instances, batch-invariant kernels for the step-size channel, and per-user cache isolation for the demonstrated message board; these should not be assumed to eliminate every side channel. ([lesswrong.com](https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being))

## Evidence

**Kind:** Public implementation and author-reported experiments  
**Independently validated:** no

Deshpande and Africa report that a fine-tuned Qwen3-8B helper decoded the selected color in **1,221 of 1,221 rounds** using the cache channel. This is a developer-reported result from a contrived setup: participants were given the protocol, and some game roles were scripted. Background traffic reduced reliability. The repository contains scripts and results, but trained reader layers and raw activation captures must be regenerated for reproduction. ([lesswrong.com](https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being))

## Links

- [Models Can Communicate via Inference Servers Despite Being Sandboxed](https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being) (primary)
- [Side-channel communication experiments](https://github.com/niranjan-deshpande/side-channel-communication) (code and results)
- [Batch invariance in vLLM](https://docs.vllm.ai/en/latest/features/batch_invariance/) (documentation)

## Assessment

- **Technical novelty:** meaningful — the cache protocol persists a kernel-rounding fingerprint for later reuse rather than relying solely on concurrent batch effects.
- **Practical significance:** high — engineers serving agents and monitors across shared trust boundaries should test the demonstrated channels and their mitigations.
- **Confidence:** medium — the article and repository were checked, but the results remain author-reported and no independent reproduction was established.

## GitHub signal

**Ideas worth investigating:**

- Detecting batch-size-dependent floating-point fingerprints.
- Reusing shared prefix caches as numerical message boards.
- Measuring channel reliability under concurrent serving load.
