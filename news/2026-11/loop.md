# Loop

**Rank:** 6  
**Release date:** 2026-11-30  
**Area:** Agentic AI & Harnesses  
**Primary source:** Soket AI  
**Availability:** Apache-2.0 source repository; releases and installation instructions are public.

## What Changed

Loop is a Rust agent runtime that places a permission gate outside the model’s instructions. Native tool calls pass through deny rules, hooks and a permission mode; Loop records the decision before execution. Native subagents inherit their parent’s policy and can be restricted further. ([soket.ai](https://soket.ai/blogs/loop))

Sandboxing is optional and off by default. Linux uses Podman-backed isolation; macOS uses a partial Seatbelt sandbox. Web tools run outside the sandbox. For external agents, the gate sees only permission requests those agents expose to Loop. ([soket.ai](https://soket.ai/reports/loop-technical-report.pdf))

## Why It Matters

The design gives engineers a concrete pattern for delegated permissions and auditable tool decisions without relying solely on prompts. Its boundaries matter: enabling the gate does not by itself contain every action of an external agent or sandbox web access.

## Evidence

**Kind:** Public implementation and developer-run benchmarks  
**Independently validated:** no

Soket reports a median peak memory of 103 MiB per passed task and a 96.2% overall task-pass rate in its in-house evaluation. The comparison used a pre-release build, with Loop’s permission gate set to allow all calls and its sandbox disabled; it does not measure the cost or effectiveness of those safety features. ([soket.ai](https://soket.ai/reports/loop-technical-report.pdf?utm_source=openai#page=2))

The date above is the technical announcement date, not Loop’s first release: the project’s changelog lists an earlier release on October 6, 2026. ([soket.ai](https://soket.ai/blogs/loop))

## Links

- [Loop technical announcement](https://soket.ai/blogs/loop) (primary)
- [Loop repository](https://github.com/soketlabs/loop) (source)
- [Loop technical report](https://soket.ai/reports/loop-technical-report.pdf) (developer report)
- [Installation instructions](https://loop.soket.ai/installation) (documentation)

## Assessment

- **Technical novelty:** meaningful — the runtime combines inherited restrictions, fail-closed decision recording and optional platform isolation.
- **Practical significance:** medium — engineers building delegated coding agents should inspect the design and test its boundaries in their own environment.
- **Confidence:** medium — the announcement, repository and technical report were checked; performance and security claims remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Inheriting a parent’s policy while allowing narrower subagent restrictions.
- Recording permission decisions before native tool execution.
- Separating platform-specific sandbox implementations from the agent runtime.
