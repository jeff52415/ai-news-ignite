# Olmicro

**Rank:** 1  
**Release date:** 2026-11-30  
**Area:** Model Releases  
**Primary source:** Allen Institute for AI  
**Availability:** Apache-2.0 model weights and code are available through Hugging Face and GitHub. Olmo-core checkpoint buckets contain full training state; public training data has a separate ODC-BY license. ([github.com](https://github.com/allenai/olmicro))

## What Changed

Olmicro applies a shared recipe to five base models from 275M to 2.7B parameters. Compared with Olmo Hybrid’s 3:1 ratio, it repeats four recurrent Gated DeltaNet layers for each full-attention layer. The recurrent layers have fixed-size state; the attention layers retain a context-length-dependent KV cache. Full-attention layers use no positional encoding, and a separate long-context training stage extends the context to 64K tokens. ([allenai.org](https://allenai.org/papers/olmicro#page=1))

The release includes intermediate Hugging Face weights and separate Olmo-core checkpoints containing optimizer and data-loader state, enabling same-stage training resumption rather than weight-only fine-tuning. ([huggingface.co](https://huggingface.co/allenai/olmicro-275m-base))

## Why It Matters

Researchers can compare training dynamics and post-training interventions across model sizes and checkpoint stages without reconstructing each run. The hybrid architecture also offers a way to study long-context models with less growing attention-cache state than an all-attention design.

Reproduction has a data caveat: the exact long-context training sample is not public, and the public mid-training data differs slightly for two model sizes. These are untuned base models, not deployment-ready assistants. ([github.com](https://github.com/allenai/olmicro))

## Evidence

**Kind:** Open-source implementation and developer-reported evaluation  
**Independently validated:** no

Ai2’s repository provides training, resumption, conversion and evaluation code alongside the checkpoints. Ai2 estimates that the 2.7B model requires 1.55 GiB of context memory at 65,536 tokens, versus 7.50 GiB for a hypothetical equivalent all-attention model. This is a **developer-reported estimate**, not an independent measurement. ([github.com](https://github.com/allenai/olmicro))

## Links

- [Olmicro release](https://huggingface.co/blog/allenai/olmicro) (primary)
- [Olmicro code repository](https://github.com/allenai/olmicro) (implementation)
- [Olmicro model collection](https://huggingface.co/collections/allenai/olmicro) (weights and checkpoints)
- [Olmicro technical report](https://allenai.org/papers/olmicro) (research)

## Assessment

- **Technical novelty:** meaningful — the contribution combines a higher recurrent-to-attention ratio with a shared, inspectable training trajectory across scales.
- **Practical significance:** high — researchers studying training dynamics, long context or post-training should try the checkpoints, while accounting for the data reproducibility limits.
- **Confidence:** medium — the release post, model card and public implementation were checked; performance and resumption results remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Compare four-to-one Gated DeltaNet/full-attention interleaving with denser attention layouts.
- Resume from Olmo-core checkpoints with optimizer and data-loader state, then measure divergence under changed training methods.
