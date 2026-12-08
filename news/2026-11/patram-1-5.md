# Patram 1.5

**Rank:** 5  
**Release date:** 2026-11-26  
**Area:** Model Releases  
**Primary source:** BharatGen  
**Availability:** Apache 2.0 weights on Hugging Face; sign in and accept the access conditions to download. The page provides Hugging Face and vLLM examples. ([huggingface.co](https://huggingface.co/bharatgenai/Patram1.5-7B))

## What Changed

Patram 1.5 processes document pages as images rather than requiring a separate OCR stage. Its 7.8B-parameter model combines a SigLIP 2 vision encoder with an OLMo 3 language decoder. The release adds prompt-directed control over what to extract and how to format it, plus the ability to abstain when evidence is missing, unreadable, ambiguous, or conflicting. ([huggingface.co](https://huggingface.co/bharatgenai/Patram1.5-7B))

## Why It Matters

Document-agent engineers can test a single image-input model for schema-based extraction and mixed-language pages, while routing uncertain results to review. Abstention and extraction accuracy still need validation on the intended documents.

## Evidence

**Kind:** Primary release and developer-reported benchmarks  
**Independently validated:** no

BharatGen reports a score of 87 on its PatramBench abstention task. Its comparative evaluations were run by BharatGen, not an independent evaluator; the public-benchmark results use English test items only. No independent reproduction was established in this review. ([huggingface.co](https://huggingface.co/bharatgenai/Patram1.5-7B))

## Links

- [Patram 1.5 model card and weights](https://huggingface.co/bharatgenai/Patram1.5-7B) (model artifact)
- [Introducing Patram 1.5](https://bharatgen.com/blogs/introducing-patram-1-5/) (developer evaluation)

## Assessment

- **Technical novelty:** meaningful — prompt-controlled document reading and abstention extend an image-to-text document workflow.
- **Practical significance:** medium — engineers building extraction pipelines should test it against their own schemas and difficult pages.
- **Confidence:** medium — the model card and developer evaluation were checked; performance and abstention claims remain self-reported.
