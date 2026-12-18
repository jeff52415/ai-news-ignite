# Sico-GUI

**Rank:** 3  
**Release date:** 2026-12-04  
**Area:** Agentic AI & Harnesses  
**Primary source:** Microsoft  
**Availability:** Public weights on Hugging Face and an Android harness on GitHub.

## What Changed

Sico-GUI-9B fine-tunes Qwen3.5-9B over seven rounds that couple model training with data generation. In each round, emulator trajectories update an app state-machine graph; that graph supports new correction and coverage tasks and capability-training examples. The model is then fine-tuned on accumulated data. ([huggingface.co](https://huggingface.co/microsoft/Sico-GUI-9B))

This is **assisted**, rather than purely autonomous, self-training: a rollout assistant reviews proposed actions and intervenes, and a trajectory evaluator selects successful attempts for training. ([huggingface.co](https://huggingface.co/microsoft/Sico-GUI-9B))

## Why It Matters

The loop offers agent engineers a concrete way to turn execution traces and errors into subsequent training tasks. It is worth testing whether that process improves performance on apps and tasks outside the training environment.

## Evidence

**Kind:** Primary release and developer-reported benchmark  
**Independently validated:** no

Microsoft reports **61.5%** AndroidWorld task success for Sico-GUI-9B, versus **45.4%** for its Qwen3.5-9B base, each averaged over three runs. These are developer-reported results, not an independent reproduction. The model card says evaluation covered AndroidWorld only; the report describes training tasks derived from interactions with the benchmark’s apps. Broader generalization remains unestablished. ([huggingface.co](https://huggingface.co/microsoft/Sico-GUI-9B))

## Links

- [Sico-GUI-9B model card](https://huggingface.co/microsoft/Sico-GUI-9B) (weights and evaluation)
- [Sico-GUI technical report](https://github.com/microsoft/Sico/blob/main/docs/papers/sico-gui.pdf) (paper)
- [Sico-GUI harness](https://github.com/microsoft/Sico/tree/main/evolution/model-evolver/sico-gui) (implementation)

## Assessment

- **Technical novelty:** meaningful — the method feeds trajectory-derived app graphs back into task and training-data generation.
- **Practical significance:** medium — Android agent researchers should try it in emulators with independent completion checks.
- **Confidence:** medium — the model card and public implementation were checked, but the benchmark and generalization claims remain self-reported.

## GitHub signal

**Ideas worth investigating:**

- Updating app state-machine graphs from execution trajectories.
- Generating correction and coverage tasks from those graphs for later training rounds.
