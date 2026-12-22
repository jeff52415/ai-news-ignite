# jina-decision-v1

**Rank:** 7  
**Release date:** 2026-12-15  
**Area:** Model Releases  
**Primary source:** Jina AI  
**Availability:** Public weights and loading code on Hugging Face under CC BY-NC 4.0; also available through hosted APIs. ([jina.ai](https://jina.ai/models/jina-decision-v1/))

## What Changed

Instead of generating answer text, jina-decision-v1 scores dedicated answer markers from the final prompt state. A separate embedding table represents markers in the input, and a separate head scores the offered markers; temperature scaling and softmax produce probabilities for choice, binary, or ordered-score questions. The Gemma 4 mixture-of-experts backbone has 25.2B total parameters and 3.8B active per token. ([jina.ai](https://jina.ai/models/jina-decision-v1/))

## Why It Matters

The interface can make routing and evaluation decisions without parsing generated prose. Probabilities are conditional on the offered answers, so engineers should test calibration, thresholds, and option-order sensitivity on local data. The product page lists a 32K input limit, while the model card lists a 256K context; verify the limit for the chosen serving path. ([jina.ai](https://jina.ai/models/jina-decision-v1/))

## Evidence

**Kind:** Public implementation and developer-reported benchmarks  
**Independently validated:** no

Jina publishes the weights and custom loading code. Jina’s developer-reported results are 69.81 on Decision Index 0.3 and 82.3 on its Security Index. Elastic also documents hosted availability, but this is not an independent benchmark reproduction. ([huggingface.co](https://huggingface.co/jinaai/jina-decision-v1?library=transformers&utm_source=openai))

## Links

- [Jina model page](https://jina.ai/models/jina-decision-v1/) (primary)
- [Hugging Face model and code](https://huggingface.co/jinaai/jina-decision-v1) (artifact)
- [Technical paper](https://arxiv.org/abs/2612.23866) (developer research)
- [Elastic integration](https://www.elastic.co/search-labs/blog/jina-decision-v1-elasticsearch) (integration)

## Assessment

- **Technical novelty:** meaningful — a dedicated marker embedding table and decision head turn a language-model backbone into a closed-choice scorer.
- **Practical significance:** medium — engineers building routing or evaluation pipelines should test it against their own data and licensing requirements.
- **Confidence:** medium — the model page, code repository, paper, and integration were checked; benchmark performance remains developer-reported.
