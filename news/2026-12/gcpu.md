# GCPU

**Rank:** 4  
**Release date:** 2026-12-12  
**Area:** Agentic AI & Harnesses  
**Primary source:** Generated Computers  
**Availability:** Apache-licensed source repository; the sandbox demo requires Linux, an NVIDIA GPU, CUDA and a C++ compiler. ([yuxiaoba.github.io](https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/?utm_source=openai))

## What Changed

GCPU replaces the conventional CPU-hosted agent loop with a persistent CUDA graph that schedules agents, runs inference and dispatches supported tools on the GPU. A VRAM filesystem and copy-on-write workspaces let branches share state until they modify it. Unsupported operations can use an optional host jail; GPU-only mode instead declines them. ([github.com](https://github.com/Generated-Computers/GCPU))

## Why It Matters

Keeping tool turns and workspace state resident can reduce orchestration and sandbox-startup overhead for agents that make many small calls or explore parallel patches. Engineers should measure their own workloads: heavy native builds and network-dependent tools remain poor fits, and visible tests can select an incorrect patch. ([github.com](https://github.com/Generated-Computers/GCPU))

## Evidence

**Kind:** Open-source implementation, developer benchmarks and independent inference measurement  
**Independently validated:** yes, limited to inference tests

Generated Computers’ **developer-reported** coding benchmark selected the first of four branches to pass visible tests: the selected answers passed hidden tests on 74 of 100 tasks, while 14 tasks passed visible tests but failed hidden tests. The report corrected an earlier comparison that had used the hidden grader to select branches. ([github.com](https://github.com/Generated-Computers/GCPU/blob/main/bench/agentic/REPORT.md))

GitHub user **Lady-Qingyu** independently measured inference on H100 GPUs but did not test the agent, sandbox or copy-on-write benchmarks. Results varied by workload; one single-batch speculative-decoding test was slower than its vLLM baseline. ([github.com](https://github.com/Generated-Computers/GCPU/issues/2))

## Links

- [GCPU repository](https://github.com/Generated-Computers/GCPU) (source)
- [Coding benchmark report](https://github.com/Generated-Computers/GCPU/blob/main/bench/agentic/REPORT.md) (developer benchmark)
- [H100 supplementary results](https://github.com/Generated-Computers/GCPU/issues/2) (independent measurement)
- [Tom’s Hardware analysis](https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu) (reporting)

## Assessment

- **Technical novelty:** meaningful — a persistent GPU execution loop combines scheduling, tool dispatch and copy-on-write workspaces.
- **Practical significance:** medium — engineers building tool-heavy or branching coding agents should test it against their actual workflows.
- **Confidence:** medium — source and independent inference measurements were checked, but agent and sandbox benchmark claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Persistent GPU scheduling and agent tool dispatch.
- VRAM filesystem snapshots for copy-on-write branches.
- Visible-test selection with cancellation of losing branches.
