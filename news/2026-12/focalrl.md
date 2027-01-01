# FocalRL

**Rank:** 5  
**Release date:** 2026-12-08  
**Area:** Algorithms & Architectures  
**Primary source:** Microsoft FocalRL model card  
**Availability:** Apache-2.0 4B and 9B checkpoints on Hugging Face; Microsoft training and evaluation code on GitHub under MIT, with third-party components retaining their upstream licenses. ([huggingface.co](https://huggingface.co/XingYing-stack/FocalRL-9B/blob/main/MODEL_CARD.md))

## What Changed

FocalRL supplements whole-trajectory outcome rewards with localized repair rewards. For a failed trajectory, an LLM-based locator uses a successful reference to identify a consequential error and produce a correction rubric. Training then restores the pre-error state, samples short continuations, scores them against the rubric, and combines those local groups with outcome-scored full trajectories for policy optimization. This differs from outcome-only GRPO, which applies a trajectory-level advantage across its actions. ([github.com](https://github.com/microsoft/FocalRL))

## Why It Matters

The method gives agent-training teams a way to investigate more targeted credit assignment without rolling every repair attempt out to task completion. It also introduces costs and dependencies: error localization and rubric scoring require additional model evaluations, and local rewards are only useful insofar as they align with the task outcome. ([arxiv.org](https://arxiv.org/abs/2612.37570))

## Evidence

**Kind:** Primary release and author-reported benchmarks  
**Independently validated:** no

The authors report **57.9% BrowseComp accuracy** for the FocalRL-9B research agent. The model card and repository provide checkpoints and an implementation; the reported capability gains have not been independently reproduced in the sources checked. ([arxiv.org](https://arxiv.org/abs/2612.37570))

## Links

- [FocalRL-9B model card](https://huggingface.co/XingYing-stack/FocalRL-9B/blob/main/MODEL_CARD.md) (model card)
- [FocalRL-4B checkpoint](https://huggingface.co/XingYing-stack/FocalRL-4B) (weights)
- [FocalRL repository](https://github.com/microsoft/FocalRL) (code)
- [FocalRL paper](https://arxiv.org/abs/2612.37570) (research paper)

## Assessment

- **Technical novelty:** meaningful — task-specific repair rubrics turn diagnosed trajectory errors into localized RL supervision.
- **Practical significance:** high — teams training long-horizon tool-using agents should consider testing it against an outcome-only baseline.
- **Confidence:** medium — the model card, repository, and paper were checked; performance claims remain author-reported.

## GitHub signal

**Ideas worth investigating:**

- Restore pre-error interaction state and sample bounded repair continuations.
- Generate task-specific rubrics from failed trajectories and successful references.
- Combine locally scored repair groups with outcome-scored full-trajectory groups.
