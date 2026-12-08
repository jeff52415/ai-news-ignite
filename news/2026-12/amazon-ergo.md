# Amazon Ergo

**Rank:** 3  
**Release date:** 2026-12-01  
**Area:** Model Releases  
**Primary source:** Amazon model card  
**Availability:** Downloadable weights under the Amazon Ergo Open-Weights License and acceptable-use policy; also available through Amazon Bedrock.

## What Changed

Ergo is a text-only, 1.1T-parameter mixture-of-experts model that activates 55B parameters per token. Its attention alternates three 512-token local-window layers with one global-attention layer. The default checkpoint uses MXFP4 for routed experts—not for every weight—and Amazon also publishes MXFP8 and BF16 variants. The stated context window is 1,048,576 tokens, with up to 131,072 output tokens. ([huggingface.co](https://huggingface.co/Amazon-FMR/Ergo))

## Why It Matters

Ergo gives teams a self-hostable long-context coding-agent option, but its scale requires substantial serving infrastructure: the default checkpoint download is 626 GB. Reasoning effort is fixed, so teams should measure output-token consumption and latency on simple tasks as well as agentic workloads. ([huggingface.co](https://huggingface.co/Amazon-FMR/Ergo))

## Evidence

**Kind:** Public weights, developer benchmarks, and third-party measurement  
**Independently validated:** yes

Amazon developer-reports 74.2% pass@1 on DeepSWE. Separately, Artificial Analysis measured Ergo on its own Intelligence Index and reported output-token use and task timing. That measurement does not reproduce Amazon’s DeepSWE result. ([huggingface.co](https://huggingface.co/Amazon-FMR/Ergo))

## Links

- [Ergo model card and weights](https://huggingface.co/Amazon-FMR/Ergo) (primary artifact)
- [vLLM serving recipe](https://recipes.vllm.ai/Amazon-FMR/Ergo) (implementation)
- [Artificial Analysis evaluation](https://artificialanalysis.ai/models/amazon-ergo) (third-party measurement)

## Assessment

- **Technical novelty:** meaningful — sparse expert routing and alternating local/global attention combine established techniques for long-context inference.
- **Practical significance:** high — teams with sufficient accelerator capacity should evaluate it against their own coding-agent workloads.
- **Confidence:** high — the model card, serving recipe, and independent measurements were checked; Amazon’s specific coding scores remain developer-reported.
