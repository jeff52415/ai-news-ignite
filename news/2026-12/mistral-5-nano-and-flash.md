# Mistral 5 Nano and Flash

**Rank:** 1  
**Release date:** 2026-12-17  
**Area:** Model Releases  
**Primary source:** Mistral AI Nano model card  
**Availability:** Preview weights on Hugging Face and preview API access. The open-weight license requires a separate agreement for model-as-a-service businesses and organizations with annual revenue above $1 billion. ([huggingface.co](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview))

## What Changed

These jointly pretrained models combine Gated DeltaProduct linear attention with sparse attention, sparse mixture-of-experts routing, and multi-token prediction. Rather than activating all parameters for each token, they route to a subset of experts: Nano has 95.2B total and 6.7B active parameters; Flash has 422.1B total and 24.1B active. Both accept text and images, produce text, and advertise a 1M-token context. ([recipes.vllm.ai](https://recipes.vllm.ai/mistralai/NemoChonk-Nano-95B-A7B-Preview))

## Why It Matters

The two sizes let engineers evaluate a shared architectural family against different serving budgets. Context capacity and speculative-decoding gains depend on hardware and implementation; measure memory, throughput, retrieval, and coding-agent performance on the intended workload.

## Evidence

**Kind:** Third-party functional tests and developer-reported benchmark  
**Independently validated:** yes, for Nano serving behavior

The vLLM project reports testing Nano on B300 and H200 GPUs, including image input, tool calls, and fact retrieval in prompts from 95K to 880K tokens. Its DGX Spark recipe limits context to 262,144 tokens because of memory constraints. These tests do not establish Flash’s performance or independently validate coding-agent quality. ([recipes.vllm.ai](https://recipes.vllm.ai/mistralai/NemoChonk-Nano-95B-A7B-Preview))

**Developer-reported:** Mistral reports that Flash solved 77% of 200 held-out tasks derived from its own merged pull requests. ([mistral.ai](https://mistral.ai/news/mistral-5/))

## Links

- [Nano model card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (primary)
- [Flash model card](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) (primary)
- [Mistral release and internal evaluation](https://mistral.ai/news/mistral-5/) (developer report)
- [vLLM Nano serving recipe](https://recipes.vllm.ai/mistralai/NemoChonk-Nano-95B-A7B-Preview) (third-party tests)
- [Mistral reference implementation](https://github.com/mistral/Mistral5-NemoChonk-Preview) (repository)

## Assessment

- **Technical novelty:** meaningful — the models combine hybrid attention, sparse expert routing, and multi-token speculative decoding.
- **Practical significance:** high — engineers serving long-context or coding workloads should test both sizes against their own hardware and tasks.
- **Confidence:** medium — the model cards and Nano’s third-party serving tests were checked; Flash’s deployment behavior and Mistral’s internal coding result remain unverified here.

## GitHub signal

**Ideas worth investigating:**

- Compare sparse-attention kernel paths and three-token MTP speculative decoding in the reference vLLM fork. ([huggingface.co](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview))
