# Qwen Code v0.29.0: agent-turn recovery

**Rank:** 2  
**Release date:** 2026-11-28  
**Area:** Agentic AI & Harnesses  
**Primary source:** Qwen Code  
**Availability:** Public source repository and tagged release.

## What Changed

Hosted Harness can recover an interrupted managed turn after a Broker failover. The surviving harness journals the tool result and verifies the original prompt before clearing the recovery block. For an interrupted Broker status poll, it verifies the result and checkpoint before resuming the original turn. Previously, these interruptions could block recovery. ([github.com](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0))

## Why It Matters

This provides a recovery pattern for preserving turn continuity across infrastructure failures. It does not by itself guarantee exactly-once external side effects; those still require idempotency or receipt reconciliation.

## Evidence

**Kind:** Open-source release and implementation changes  
**Independently validated:** no

Qwen’s release notes describe the behavior and link the associated changes. A third-party release summary corroborates the description but does not report an independent reproduction. The individual pull requests were not accessible for code inspection during this check. ([github.com](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0))

## Links

- [Qwen Code v0.29.0 release](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) (release notes)
- [Managed-turn recovery change](https://github.com/QwenLM/qwen-code/pull/18455) (repository)
- [Interrupted-poll recovery change](https://github.com/QwenLM/qwen-code/pull/18463) (repository)

## Assessment

- **Technical novelty:** meaningful — recovery combines tool-result journaling with checks on the original turn and checkpoint.
- **Practical significance:** high — engineers operating hosted agent harnesses should examine the pattern for failover recovery.
- **Confidence:** medium — the release notes and a secondary summary agree, but the mechanism remains developer-reported and was not independently reproduced.

## GitHub signal

**Ideas worth investigating:**

- Journal tool results before clearing a managed-turn recovery block.
- Verify the original prompt, result, and checkpoint before resuming after failover.
