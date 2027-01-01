# Agent-Venus

**Rank:** 6  
**Release date:** 2026-12-23  
**Area:** Agentic AI & Harnesses  
**Primary source:** InclusionAI  
**Availability:** Download the weights from Hugging Face. The 35B weights and tool repository use Apache-2.0; the 125B weights use Qwen Community License 1.0. ([huggingface.co](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B))

## What Changed

Agent-Venus post-trains two multimodal mixture-of-experts models from Qwen backbones for tool, browser, terminal and computer use. The variants have 125B total/6B active and 35B total/3B active parameters. ([huggingface.co](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B))

The training pipeline creates matched task variants that change user intent, available evidence or permission scope. A harness records observations, attempted actions and effects; a curation stage selects turns for supervision while retaining errors and tool feedback as context. Three-stage post-training combines early safety exposure, turn-level loss masking and safety annealing. ([github.com](https://github.com/inclusionAI/Agent-Venus))

## Why It Matters

Engineers can test open weights alongside a concrete approach to teaching agents to complete authorized work while recognizing when a consequential action exceeds permission. The repository also provides computer-use setup and tool-interface guidance; the safety behavior still needs evaluation in each deployment environment. ([github.com](https://github.com/inclusionAI/Agent-Venus/blob/main/skills/agent-venus-cua/SKILL.md?utm_source=openai))

## Evidence

**Kind:** Primary release and technical report  
**Independently validated:** no

InclusionAI provides weights, computer-use materials and a technical report. In developer-reported matched-harness tests, the 125B model generated fewer tokens than its backbone on 12 of 16 benchmarks. Capability, efficiency and safety comparisons remain developer-reported; the checked third-party coverage did not reproduce them. ([arxiv.org](https://arxiv.org/abs/2612.39625?utm_source=openai))

## Links

- [Agent-Venus repository](https://github.com/inclusionAI/Agent-Venus) (repository)
- [125B model card](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) (weights)
- [35B model card](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) (weights)
- [Technical report](https://arxiv.org/abs/2612.39625) (paper)

## Assessment

- **Technical novelty:** meaningful — matched counterfactual tasks connect authorization-sensitive supervision to executable agent environments.
- **Practical significance:** medium — engineers building self-hosted browser or desktop agents should test the models and tool interfaces against their own tasks.
- **Confidence:** medium — the repository, model cards and paper were checked; performance and safety comparisons remain self-reported.

## GitHub signal

**Ideas worth investigating:**

- Computer-use tool definitions and setup checks.
- Matched task variants that alter permission, intent or evidence.
- Turn-level curation that preserves errors and tool feedback as context.
