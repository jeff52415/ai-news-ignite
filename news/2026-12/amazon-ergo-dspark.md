# Amazon Ergo

**Rank:** 6  
**Release date:** 2026-12-01  
**Area:** Model Releases  
**Primary source:** Amazon FMR model card  
**Availability:** Downloadable MXFP4 weights under the Amazon Ergo Open-Weights License; also available through Amazon Bedrock.

## What Changed

Ergo is a downloadable mixture-of-experts model with a 1M-token context. Its 64 layers combine three 512-token sliding-window attention layers with one global-attention layer, rather than retaining full-history attention in every layer. A separate 3.24B-parameter DSpark checkpoint drafts tokens for speculative decoding; the serving runtime must implement `DSparkDraftModel`. ([huggingface.co](https://huggingface.co/Amazon-FMR/Ergo))

## Why It Matters

Ergo gives teams a self-hostable coding-agent candidate and a way to examine the memory–quality tradeoff of hybrid attention. Engineers can also compare target-only serving with DSpark, although the benefit will depend on workload and runtime.

## Evidence

**Kind:** Public weights, developer benchmarks, and third-party measurement  
**Independently validated:** yes

Amazon’s model card **developer-reports** 74.2% pass@1 on DeepSWE. Separately, Plotly measured Ergo on its DataAnalyticsBench through OpenRouter: it passed 40 of 43 questions in one run. Plotly also measured approximately 370 output tokens per second while the model was generating. These measurements do not independently establish the coding benchmark result or DSpark’s self-hosted speedup. ([huggingface.co](https://huggingface.co/Amazon-FMR/Ergo))

## Links

- [Amazon Ergo model card and weights](https://huggingface.co/Amazon-FMR/Ergo) (model card and weights)
- [Ergo DSpark model card and weights](https://huggingface.co/Amazon-FMR/Ergo-dspark) (drafter)
- [Plotly’s Ergo evaluation](https://plotly.com/blog/ergo-plotly-data-analytics-bench/) (third-party benchmark)

## Assessment

- **Technical novelty:** meaningful — the release combines hybrid local/global attention with a separately distributed speculative drafter.
- **Practical significance:** medium — teams with sufficient serving hardware should test it on their own coding-agent workloads and latency budgets.
- **Confidence:** high — the artifacts and a third-party measurement were checked; Amazon’s coding results and any DSpark speedup remain unverified here.
