# Managed Harbor evaluation for sandbox agents

**Rank:** 2  
**Release date:** 2026-12-16  
**Area:** Agentic AI & Harnesses  
**Primary source:** Google Developers Blog  
**Availability:** Public preview through the Google Cloud console and `v1beta1` REST API; managed custom-agent support is rolling out. ([docs.cloud.google.com](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor))

## What Changed

The Gemini platform runs open-source Harbor tasks in managed gVisor sandboxes on ephemeral VMs in the user’s Google Cloud project. Each task supplies an environment, instructions, and a verifier; the service evaluates the resulting state with `tests/test.sh` and can separately score the agent’s trajectory. Immutable dataset revisions identify which tasks a run used. Previously, teams had to operate Harbor themselves. ([developers.googleblog.com](https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/))

## Why It Matters

Teams can turn production failures into repeatable environment-and-verifier tests, then compare changes to prompts, skills, models, or harnesses. The verifier checks outcomes that a plausible trajectory alone cannot establish. Creating faithful starting state and reliable checks remains engineering work. ([developers.googleblog.com](https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/))

Preview isolation needs particular care: per-task Harbor network modes do not enforce outbound restrictions. Google documents a REST configuration to run VMs without external IP access. ([docs.cloud.google.com](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor))

## Evidence

**Kind:** Primary release and product documentation  
**Independently validated:** no

In a developer-reported skill ablation, Google measured six expense-policy tasks across three runs each for two models. All runs scored 0/6 without the policy skill and 6/6 with it. The baseline lacked the private policy rules, so the result illustrates the workflow rather than a general model comparison. ([developers.googleblog.com](https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/?utm_source=openai))

## Links

- [Evaluating sandbox agents with Harbor](https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/) (primary)
- [Evaluate agents in Harbor sandboxes](https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor) (documentation)

## Assessment

- **Technical novelty:** meaningful — managed execution combines Harbor’s task verifiers with versioned datasets and separate trajectory evaluation.
- **Practical significance:** medium — teams already maintaining stateful agent evaluations should try it, subject to preview harness and network limitations.
- **Confidence:** medium — the release and documentation were checked, but the experiment is developer-reported and no independent reproduction was found.
