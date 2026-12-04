# GLM-5.4

**Rank:** 7  
**Release date:** 2026-11-23  
**Area:** Model Releases  
**Primary source:** Z.ai  
**Availability:** Use `glm-5.4` through Z.ai’s API or Coding Plan. Weights were still pending in the sources reviewed. ([docs.z.ai](https://docs.z.ai/guides/llm/glm-5.4))

## What Changed

GLM-5.4 adapts the pretrained GLM-5 base into a looped transformer: 28 shared layers run twice rather than once. On the second pass, attention reuses the first pass’s selected sparse KV entries and attention indices, while retaining its own 128-token sliding-window KV cache. Per-pass gates control how each pass updates the hidden state. ([docs.z.ai](https://docs.z.ai/guides/llm/glm-5.4))

## Why It Matters

The design adds computational depth without adding another set of layer weights or a second full-context KV cache for the loop. It trades additional computation for potentially better reasoning; engineers should still measure latency, memory and task quality under their own workloads.

## Evidence

**Kind:** Developer-reported architecture and benchmark ablation; public API  
**Independently validated:** no

Z.ai reports an equal-parameter ablation on a **30B test model**, not the released flagship. It reports an AIME25 score of 30.42 with looping versus 19.17 without, with approximately 10% more total training compute for the looped model. The result is developer-reported, not an independent reproduction or an equal-compute comparison. ([senn-tech.com](https://senn-tech.com/en/blog/glm-5-4-loop-transformer-without-open-weights))

## Links

- [GLM-5.4 announcement](https://z.ai/blog/glm-5.4) (primary)
- [Model documentation](https://docs.z.ai/guides/llm/glm-5.4) (docs)
- [GLM-5.4 on Vercel AI Gateway](https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway) (provider availability)

## Assessment

- **Technical novelty:** meaningful — shared recurrent layers combine sparse KV and index reuse with a separate local cache.
- **Practical significance:** high — engineers building coding agents or studying long-context inference should evaluate the API and cache design.
- **Confidence:** medium — the API and deployment availability were checked, but the architecture and ablation remain developer-reported, and the weights were not available for reproduction. ([docs.z.ai](https://docs.z.ai/guides/llm/glm-5.4))
