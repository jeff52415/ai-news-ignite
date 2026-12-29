# Oppi

**Rank:** 4  
**Release date:** 2026-12-17  
**Area:** Agentic AI & Harnesses  
**Primary source:** Hugging Face  
**Availability:** Public source repository; load the extension into Pi with `pi -e git:github.com/huggingface/oppi`. ([huggingface.co](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har))

## What Changed

Oppi replaces Pi 1.2.0’s bash, read, edit, and write tools and its system prompt while retaining Pi’s model, session, compaction, and reasoning-replay behavior. Long shell output preserves the beginning and end while saving the complete output to a file; edit results show a diff. The shell timeout also preserves background processes, and tool arguments accept aliases used by other harnesses. ([github.com](https://github.com/huggingface/oppi))

## Why It Matters

The extension gives agent engineers concrete tool-return and process-lifecycle conventions to test when context is limited or development tasks involve long-running services.

## Evidence

**Kind:** Public implementation and developer-reported benchmark  
**Independently validated:** no

Hugging Face’s Harness Leaderboard team evaluated Oppi across models and tasks. The developers reported an aggregate resolve rate of 53.6%, versus 50.4% for Pi. This is **not a held-out comparison**: Oppi was designed using the leaderboard’s own failure trajectories. The leaderboard also notes that much of Pi’s baseline ran under older settings, so the reported gap cannot be attributed to the extension alone. ([huggingface.co](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har))

## Links

- [Oppi repository](https://github.com/huggingface/oppi) (source)
- [Introducing Oppi](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har) (developer report)
- [Harness Leaderboard changelog](https://huggingface.co/spaces/harness-hub/harness-leaderboard/blob/main/CHANGELOG.md) (evaluation details)

## Assessment

- **Technical novelty:** meaningful — it packages tool-output, process, and prompt changes as a Pi extension rather than changing the model.
- **Practical significance:** medium — agent-harness engineers should test the conventions against their own workloads and context budgets.
- **Confidence:** medium — the implementation and leaderboard notes were checked, but the benchmark is developer-reported, not held out, and has a baseline-setting confound.

## GitHub signal

**Ideas worth investigating:**

- Preserve the beginning and end of truncated output while persisting the full output.
- Return edit diffs instead of bare success messages.
- Preserve background services when shell commands time out.
