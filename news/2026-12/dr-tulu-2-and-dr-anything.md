# DR Tulu 2 and DR-Anything

**Rank:** 5  
**Release date:** 2026-12-01  
**Area:** Model Releases  
**Primary source:** Ai2  
**Availability:** Public Apache-2.0 model weights, training code, datasets and search environments. ([huggingface.co](https://huggingface.co/allenai/DR-Tulu2-4B))

## What Changed

DR-Tulu2-4B applies reinforcement learning directly to Qwen3.5-4B, without additional supervised fine-tuning or teacher distillation. Training uses a 128K-token context and up to 150 tool calls per rollout. ([huggingface.co](https://huggingface.co/allenai/DR-Tulu2-4B))

DR-Anything builds training tasks from a document collection and seeds such as facts or names. A research agent generates questions and answer criteria; the framework then adds pages retrieved for likely queries and serves the corpus through a local BM25 search engine. Unlike live-search training, repeated rollout searches run against this local environment, although corpus construction can use web search. ([allenai.org](https://allenai.org/blog/dr-tulu2))

## Why It Matters

Teams can construct domain-specific research tasks and train long tool-use trajectories without paying for or waiting on a live search API for every training query. The resulting agent still needs search and document-reading tools at inference, and its performance on a new domain or live web setup should be evaluated separately. ([allenai.org](https://allenai.org/blog/dr-tulu2))

## Evidence

**Kind:** Primary release, technical report and public implementation  
**Independently validated:** no

Ai2 reports that, in its experiments, agents trained in simulation matched live-search-trained agents when evaluated on the live web across three domains. It also reports lower search wait times and API costs for the simulated setup. These are **developer-reported results**, not an independent reproduction. The public repository includes training launchers, a local search service and an evaluation client. ([arxiv.org](https://arxiv.org/abs/2612.02821))

## Links

- [DR Tulu 2 release](https://allenai.org/blog/dr-tulu2) (primary)
- [Model card and weights](https://huggingface.co/allenai/DR-Tulu2-4B) (weights)
- [Training infrastructure](https://github.com/allenai/dr-tulu2) (repository)
- [Technical report](https://arxiv.org/abs/2612.02821) (paper)

## Assessment

- **Technical novelty: meaningful** — The framework co-designs grounded research tasks and a searchable local corpus for long-horizon RL.
- **Practical significance: high** — Teams training specialized research agents should test it where live-search cost or rate limits constrain rollouts.
- **Confidence: medium** — The release, model card, report and repository were checked; benchmark and simulation-to-live-web claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Build local BM25 indexes over domain corpora and expose them as search tools.
- Use the Prime-RL training setup and tool-server orchestration for long agent rollouts. ([github.com](https://github.com/allenai/dr-tulu2))
