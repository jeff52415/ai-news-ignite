# INTELLECT-4

**Rank:** 4  
**Release date:** 2026-12-18  
**Area:** Agentic AI & Harnesses  
**Primary source:** Prime Intellect technical release  
**Availability:** MIT-licensed weights on Hugging Face; hosted inference through Prime Inference; public harness and training repositories. ([huggingface.co](https://huggingface.co/PrimeIntellect/INTELLECT-4))

## What Changed

INTELLECT-4 post-trains DeepSeek-V4-Flash-Base for an agent harness rather than relying solely on an external tool-calling wrapper. In Prime Agent, the model writes Python in a persistent kernel, calls tools from code, delegates to subagents, and compacts conversation context while retaining the Python workspace. Its training stack separates inference, training, and orchestration to accommodate long asynchronous rollouts. ([primeintellect.ai](https://www.primeintellect.ai/blog/intellect-4))

## Why It Matters

The release gives agent engineers a model-and-harness pair to study together: persistent execution can preserve working state across context compaction, while asynchronous training infrastructure can support long-running trajectories. Harness choice should be tested alongside model weights rather than treated as an interchangeable detail.

## Evidence

**Kind:** Primary release, model card, public implementation, and developer-reported benchmarks  
**Independently validated:** no

Prime Intellect reports that, on a Terminal-Bench subset with identical INTELLECT-4 weights, Prime Agent achieved a **71.6%** pass rate versus **66.7%** in Claude Code and **63.0%** in Pi. These are developer-reported results, not an independent reproduction. Broader model comparisons use different production harnesses and sometimes select previously published scores over the developer’s own evaluations. ([primeintellect.ai](https://www.primeintellect.ai/papers/intellect-4.pdf#page=1))

## Links

- [INTELLECT-4 technical release](https://www.primeintellect.ai/blog/intellect-4) (primary)
- [Model card and weights](https://huggingface.co/PrimeIntellect/INTELLECT-4) (weights)
- [Technical report](https://www.primeintellect.ai/papers/intellect-4.pdf) (technical report)
- [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) (harness)
- [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl) (training infrastructure)

## Assessment

- **Technical novelty:** meaningful — post-training incorporates the persistent, recursive agent interaction loop rather than adding it only at inference time.
- **Practical significance:** high — engineers building long-running agents or agent-training systems should test the model with its native harness and compare it against their own stack.
- **Confidence:** medium — the release, model card, and public repositories were checked; performance claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Preserve Python workspace state while compacting conversation history.
- Delegate subtasks through the recursive agent harness.
- Decouple inference, orchestration, and asynchronous RL for long agent rollouts. ([github.com](https://github.com/PrimeIntellect-ai/prime-agent))
