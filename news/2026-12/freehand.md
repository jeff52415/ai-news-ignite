# Freehand

**Rank:** 1  
**Release date:** 2026-12-01  
**Area:** Agentic AI & Harnesses  
**Primary source:** Microsoft FreeHand repository  
**Availability:** Public source repository; Microsoft Agent Framework integration example.

## What Changed

Freehand gives the model one bash tool, including control over command timeouts, and an editable conversation transcript. Rather than relying on scheduled compaction, the model can prune or reorganize its own history. A meter exposes context size, token usage, cost and elapsed time. ([github.com](https://github.com/microsoft/FreeHand/blob/main/CHANGELOG.md))

Automatic compaction is optional and off by default, but the current implementation has a **last-resort summarization fallback** when history would exceed the context window or the service reports an overflow. The Agent Framework example persists history per service call and disables server-side storage so transcript edits are reflected in subsequent calls. ([github.com](https://github.com/microsoft/FreeHand/blob/main/CHANGELOG.md))

## Why It Matters

This provides a testable alternative to fixed-threshold context management and specialized tool collections. Engineers can compare task success, token cost and recovery across model tiers. Shell access and editable history also make sandboxing, permissions and budget enforcement important deployment considerations.

## Evidence

**Kind:** Public implementation and developer-reported benchmarks  
**Independently validated:** no

The Freehand authors report that, across 11 frontier-model settings, Freehand averaged 5.1 percentage points higher scores and 45% lower cost than the tested first-party harnesses. Their lower-tier model tests favored the first-party harnesses. These are developer-reported comparisons, not independent measurements. ([arxiv.org](https://arxiv.org/abs/2612.02442))

## Links

- [Freehand repository](https://github.com/microsoft/FreeHand) (repository)
- [Freehand changelog](https://github.com/microsoft/FreeHand/blob/main/CHANGELOG.md) (release notes)
- [Freehand with Microsoft Agent Framework](https://devblogs.microsoft.com/agent-framework/freehand-with-maf/) (integration example)
- [Freehand research paper](https://arxiv.org/abs/2612.02442) (research paper)

## Assessment

- **Technical novelty:** meaningful — model-directed transcript editing and command timeouts shift context and execution decisions from fixed harness policies to the agent.
- **Practical significance:** high — engineers building long-running agents should test it against their existing harness, including on lower-tier models.
- **Confidence:** medium — the repository, changelog, integration example and paper were checked; comparative performance remains author-reported.

## GitHub signal

**Ideas worth investigating:**

- Let the agent edit persisted history, while retaining an overflow fallback.
- Reload edited history around model calls and prevent server-side history from bypassing edits.
- Expose command timeouts and usage information to the model.
