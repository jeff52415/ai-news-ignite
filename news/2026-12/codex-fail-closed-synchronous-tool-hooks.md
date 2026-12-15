# Codex fail-closed synchronous tool hooks

**Rank:** 5  
**Release date:** 2026-12-02  
**Area:** Agentic AI & Harnesses  
**Primary source:** OpenAI Codex releases  
**Availability:** Public Codex release and implementation pull request

## What Changed

Command and MCP-tool hook handlers can opt into `onFailure: "block"` for supported synchronous events. Previously, and still by default, a failed hook uses `continue`: the failure is reported but execution can proceed.

With `block`, a failed `PreToolUse` check prevents the tool call. A failed `PostToolUse` check instead withholds the result; it cannot undo a tool call that already ran.

## Why It Matters

Required policy or verification checks can fail closed when the check itself fails, rather than only when it returns an explicit denial. Engineers should test timeouts, malformed responses, unavailable policy services, and hook configuration and trust before relying on this as a security boundary.

## Evidence

**Kind:** Primary release and public implementation  
**Independently validated:** no

OpenAI’s implementation pull request reports tests covering command and MCP failures under both policies, including blocked tool execution and withheld results. No independent reproduction or production adoption was established for this briefing.

## Links

- [Codex 0.173.0 release](https://github.com/openai/codex/releases/tag/rust-v0.173.0) (release notes)
- [Hook implementation pull request](https://github.com/openai/codex/pull/62831) (repository)

## Assessment

- **Technical novelty:** meaningful — per-handler failure policy applies the event’s blocking behavior when a supported synchronous hook fails.
- **Practical significance:** medium — engineers enforcing checks on agent tool paths should test it against their own failure modes.
- **Confidence:** medium — the release notes and implementation were checked; test outcomes remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Apply failure policy separately from an explicit policy denial.
- Test whether pre-tool failures stop execution and post-tool failures only withhold output.
