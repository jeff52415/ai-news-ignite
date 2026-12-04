# Alder-1.6B

**Rank:** 8  
**Release date:** 2026-11-28  
**Area:** Model Releases  
**Primary source:** Udgam Labs technical report  
**Availability:** Apache-2.0 weights, intermediate checkpoints, GGUF variants and training code are available through Hugging Face and GitHub. ([udgamlabs.com](https://udgamlabs.com/research/alder))

## What Changed

Alder’s export converts its custom training architecture into stock `Qwen3ForCausalLM` weights without retraining. It folds embedding normalization into the embedding table, absorbs positive residual multipliers into projection weights, changes query and key projections to account for the trainer’s opposite RoPE sign convention, and maps query/key normalization scaling to standard weights. ([udgamlabs.com](https://udgamlabs.com/research/alder))

The training recipe also uses verifiable reinforcement learning on paired answerable and unanswerable tasks, including tool use, passage questions and arithmetic. ([udgamlabs.com](https://udgamlabs.com/research/alder))

## Why It Matters

The checkpoint trajectory and export code let engineers inspect a small model’s training and deployment path without requiring custom inference code. The model is better suited to pipeline experiments than as a general-purpose reasoning baseline: its reported tool-free arithmetic performance is weak. ([github.com](https://github.com/udgamlabs/alder))

## Evidence

**Kind:** Primary release and public implementation  
**Independently validated:** no

Udgam Labs published the implementation and artifacts. In developer-reported tests, the exported model differed from the training model by at most `1.43e-4` in FP32 logits; the final model scored 3.34% on zero-shot GSM8K without a calculator. These results and the reported training costs have not been independently reproduced here. ([udgamlabs.com](https://udgamlabs.com/research/alder))

## Links

- [Technical report](https://udgamlabs.com/research/alder) (primary)
- [Model weights](https://huggingface.co/udgamlabs/alder-1.6b) (artifact)
- [Intermediate checkpoints](https://huggingface.co/udgamlabs/alder-1.6b-checkpoints) (artifact)
- [GGUF variants](https://huggingface.co/udgamlabs/alder-1.6b-GGUF) (artifact)
- [Training and export repository](https://github.com/udgamlabs/alder) (code)

## Assessment

- **Technical novelty:** meaningful — analytical weight conversion bridges training-specific conventions and standard inference.
- **Practical significance:** medium — engineers studying checkpoint trajectories, export parity or abstention training should try it.
- **Confidence:** medium — the report, model listings and repository were checked; parity, cost and benchmark results remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Fold residual scaling and RoPE sign conventions into a standard inference export.
- Pair answerable tasks with missing-information variants in verifiable RL. ([github.com](https://github.com/udgamlabs/alder))
