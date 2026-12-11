# MolmoWeb 2

**Rank:** 4  
**Release date:** 2026-12-02  
**Area:** Model Releases  
**Primary source:** Ai2  
**Availability:** Public model checkpoints and datasets on Hugging Face; agent, training and evaluation code on GitHub.

## What Changed

MolmoWeb 2 replaces the original demonstration-only training approach with two stages of supervised fine-tuning followed by online reinforcement learning on live websites. An asynchronous loop learns from completed browser attempts while other sessions continue; a model judge scores each entire attempt in one call. At inference, the agent receives the task, the current screenshot and recent action history, then emits its next browser action. ([allenai.org](https://allenai.org/blog/molmoweb2))

The Qwen-derived family includes 4B, 9B and 27B models, with supervised-stage and final RL checkpoints available for comparison. ([huggingface.co](https://huggingface.co/allenai/molmoweb2_27B))

## Why It Matters

Engineers can isolate the effect of RL from supervised training, adapt the browser harness to their workflows and evaluate task completion separately from refusal behavior. Asynchronous rollouts also offer a practical pattern for training against websites with variable response times.

## Evidence

**Kind:** Primary release and public implementation  
**Independently validated:** no

Ai2’s **developer-reported** evaluation found that the 27B model’s Online-Mind2Web task success rose from 64.8% after supervised fine-tuning to 75.3% after RL. Ai2 also reports that its asynchronous setup made each training step approximately three times faster than its synchronous approach. These results have not been independently reproduced here. ([allenai.org](https://allenai.org/blog/molmoweb2))

## Links

- [MolmoWeb 2 release](https://allenai.org/blog/molmoweb2) (primary)
- [Technical report](https://allenai.org/papers/molmoweb2) (paper)
- [Code and evaluation harness](https://github.com/allenai/molmoweb) (repository)
- [27B model card](https://huggingface.co/allenai/molmoweb2_27B) (weights)

## Assessment

- **Technical novelty:** meaningful — asynchronous live-browser RL and whole-attempt judging extend the prior supervised recipe.
- **Practical significance:** high — browser-agent researchers should try the stage checkpoints and harness on their own tasks and safety tests.
- **Confidence:** medium — the release, model card and repository were checked; performance remains developer-reported. The repository and model card disagree on the 27B base-model version. ([github.com](https://github.com/allenai/molmoweb))

## GitHub signal

**Ideas worth investigating:**

- Asynchronous live-web rollouts with whole-attempt judging.
- Screenshot-and-action-history browser control.
- Supervised versus RL checkpoint comparisons.
