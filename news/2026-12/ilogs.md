# ilogs

**Rank:** 5  
**Release date:** 2026-12-15  
**Area:** Algorithms & Architectures  
**Primary source:** Voyage AI  
**Availability:** Public repository and Python package; install with `pip install ilogs`. Models download on first use. ([github.com](https://github.com/voyage-ai/ilogs))

## What Changed

ilogs combines language-model probability estimates with arithmetic coding, but reduces the work around that loop. Its default model is a pruned, fine-tuned Qwen3 model; long exact repeats become references, structured fields move to conventional-compression side streams, and frames can fall back to LZMA. ([blog.voyageai.com](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/?utm_source=openai))

During decompression, repeated commands supply candidate output tokens for the model to check together, while independent segments decode in parallel. Integer inference and fixed computation layouts aim to reproduce the same probabilities across supported hardware. ([blog.voyageai.com](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/))

## Why It Matters

Teams retaining agent traces can test whether better compression justifies additional compute and slower retrieval. The approach is less compelling for latency-sensitive workflows: Voyage reports that ilogs remains much slower than gzip, and that specialized tools beat it on numerical system logs. The model weights are also a fixed cost excluded from its reported compression ratios. ([blog.voyageai.com](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/?utm_source=openai))

## Evidence

**Kind:** Public implementation and developer benchmarks  
**Independently validated:** no

Voyage AI reports that, at a 10× compression ratio, ilogs was 138× faster than the fastest tested baseline reaching that ratio. The per-gigabyte comparison uses estimates from smaller samples; it is not a speedup over gzip. Voyage also reports byte-identical archives and exact decompression across H100 and M5 Max hardware in seven test cases. These results are **developer-reported**, not independently reproduced. ([blog.voyageai.com](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/))

## Links

- [Technical explanation](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) (primary)
- [ilogs repository](https://github.com/voyage-ai/ilogs) (repository)
- [Independent coverage of the mechanism and evaluation](https://www.learn.telusko.com/newsletter/how-voyage-ai-sped-up-lossless-compression-for-coding-agent-logs) (secondary; based on Voyage’s report)

## Assessment

- **Technical novelty:** meaningful — combines repeat-based speculative decompression, structured preprocessing and deterministic integer inference with LM compression.
- **Practical significance:** medium — engineers managing large, infrequently read agent-log archives should benchmark it against their existing compressors.
- **Confidence:** medium — the explanation and public implementation were checked, but performance and portability results remain developer-reported.

## GitHub signal

**Ideas worth investigating:**

- Draft decompression tokens from earlier command outputs and verify them in parallel.
- Move structured fields and long repeats out of the LM coding path.
- Use integer inference and fixed layouts to make archive decoding portable.
