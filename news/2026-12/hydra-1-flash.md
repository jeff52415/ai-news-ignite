# Hydra 1 Flash

**Rank:** 1  
**Release date:** 2026-12-16  
**Area:** Model Releases  
**Primary source:** Perplexity technical report  
**Availability:** Download the model weights from Hugging Face and the harness from GitHub; the harness can also use Perplexity’s API.

## What Changed

Hydra 1 Flash post-trains GLM-5.3-Flash with asynchronous reinforcement learning for web research. Rather than assigning separately trained models to fixed roles, it runs peers sharing one policy; they search and parse sources through a code-execution sandbox and coordinate over a message board. Training combines task reward with tool-and-token cost shaping and a **modeled critical-path latency** penalty. ([r2cdn.perplexity.ai](https://r2cdn.perplexity.ai/research/perplexity-hydra-1.pdf))

## Why It Matters

Engineers can test a research-trained policy with one agent or a team, then measure whether parallel investigation improves answer quality enough to justify its cost and latency. The released harness also provides a concrete starting point for message-based coordination. ([github.com](https://github.com/perplexityai/hydra))

## Evidence

**Kind:** Public implementation and third-party benchmark measurement  
**Independently validated:** yes

Vals AI independently lists Hydra 1 Flash at **55.77% all-pass** on Legal Research Bench v2 using its evaluation harness. That measurement supports performance on legal research, not the benefit of multi-agent coordination specifically. ([vals.ai](https://www.vals.ai/benchmarks/legal_research))

Perplexity **developer-reports** that increasing a Hydra team from one to four peers at high effort raised WANDR mean reward from 65.5% to 80.6%, while reducing *modeled* latency from 97 to 69.3 minutes. ([huggingface.co](https://huggingface.co/perplexity-ai/hydra-1-flash))

## Links

- [Technical report](https://r2cdn.perplexity.ai/research/perplexity-hydra-1.pdf) (primary)
- [Model weights and card](https://huggingface.co/perplexity-ai/hydra-1-flash) (weights)
- [Hydra harness](https://github.com/perplexityai/hydra) (repository)
- [Legal Research Bench](https://www.vals.ai/benchmarks/legal_research) (independent benchmark)

## Assessment

- **Technical novelty:** meaningful — shared-policy teams are trained with cost shaping and modeled critical-path latency rather than relying solely on inference-time orchestration.
- **Practical significance:** high — engineers building search-intensive research agents should compare the released model and harness against a single-agent baseline on their own tasks.
- **Confidence:** medium — the weights, harness, report, and Vals measurement were checked; the reported multi-agent scaling gains remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Peer coordination through a shared message board and shared files.
- Sandboxed code execution for batched web research.
- Configurable peer counts for comparing single-agent and team runs. ([github.com](https://github.com/perplexityai/hydra))
