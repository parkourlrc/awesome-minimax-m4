# Awesome MiniMax M4

[中文版](README.zh-CN.md) | English

A curated list of resources about **MiniMax-M4**, the 2.74-trillion-parameter open-weight multimodal Mixture-of-Experts model released by MiniMax on 3 December 2026, plus the serving stack shipped with it (MSA2 sparse attention, MFlashKV SSD-backed KV cache).

Last checked: 11 December 2026. M4 is two weeks old and its weights are still unreleased, so this list grows quickly. Every entry below was reachable on the check date.

## Contents

- [What M4 is](#what-m4-is)
- [Model facts](#model-facts)
- [Official resources](#official-resources)
- [Architecture and serving](#architecture-and-serving)
- [API, SDK and tooling](#api-sdk-and-tooling)
- [Benchmarks and evaluations](#benchmarks-and-evaluations)
- [Guides and hands-on notes](#guides-and-hands-on-notes)
- [Analysis and reviews](#analysis-and-reviews)
- [Predecessor models](#predecessor-models)
- [Known caveats](#known-caveats)
- [Contributing](#contributing)
- [License](#license)

## What M4 is

M4 is MiniMax's flagship model: a sparse MoE with 2.74 trillion total parameters and 66 billion active per token, a one-million-token context window, and native text plus image input. Its technical report is built around a single constraint — not enough HBM bandwidth and capacity — and the answers are architectural: a rewritten sparse attention (MSA2) that cuts per-token KV cache to roughly a quarter, and MFlashKV, which keeps most of the KV cache on NVMe SSDs and only hot blocks in HBM.

Two things make it worth tracking beyond the parameter count. First, it was trained and served on a heterogeneous cluster that includes Huawei Ascend 950DT and T-Head Zhenwu M890, and the report publishes per-chip throughput numbers against NVIDIA baselines. Second, MFlashKV was open-sourced under MIT on 5 December, five days after launch, so the serving path can be inspected and reproduced even before the weights land.

## Model facts

| Item | Value |
|---|---|
| Release | 3 December 2026 (API, M Plan subscription, MiniMax Code on the same day) |
| Total / active parameters | 2.74T / 66B per token |
| Architecture | 68 layers; first 4 dense, remaining MoE; 384 routed experts + 1 shared expert, top-4 routing |
| Context | 1M input tokens; up to 512K completion tokens through some gateways |
| Modality | Natively multimodal: text and image input, text output |
| Reasoning | Always on; five effort levels (low, medium, high, xhigh, max), max by default |
| Attention | MSA2 in all 68 attention layers |
| KV offload | MFlashKV: KV cache blocks on NVMe SSD, hot blocks and indices in HBM |
| Training hardware | Heterogeneous: Huawei Ascend 950DT, T-Head Zhenwu M890 |
| RL recipe | Scale-out then scale-in, consolidated with multi-teacher on-policy distillation (MOPD); RL compute equal to 20% of pretraining |
| Price (international) | $0.80 / M input, $3.10 / M output, $0.05 / M cached input |
| Price (China) | ¥5 / M input, ¥20 / M output, ¥0.3 / M cached input |
| Weights | Announced as open-weight; not yet published as of 11 December 2026 |

## Official resources

- [MiniMax M4 release post (English)](https://www.minimax.io/blog/m4) - the launch essay: positioning, benchmark charts, pricing, and the statement that open weights follow after safety evaluation.
- [MiniMax M4 发布文（中文）](https://www.minimax.cn/blog/m4) - the Chinese original, with the same charts and a longer section on domestic-accelerator adaptation.
- [MiniMax-M4 technical report](https://arxiv.org/abs/2612.11484) - the 78-page report: MSA2, MFlashKV, the RL scale-out/scale-in recipe, and per-chip throughput on Ascend 950DT versus GB300.
- [MiniMax-AI/MiniMax-M4 on GitHub](https://github.com/MiniMax-AI/MiniMax-M4) - official repository; today it holds the report and benchmark figure, not weights.
- [MiniMax API documentation](https://platform.minimax.io/docs) - entry point for the hosted API, including the OpenAI- and Anthropic-compatible endpoints.
- [Chat completions API reference](https://platform.minimax.io/docs/api-reference/text-chat) - request shape, the `reasoning_effort` style controls, and streaming behaviour.
- [MiniMax pricing page](https://www.minimax.io/price) - current list prices, including the cached-input rate that carries most of the long-context economics.
- [MiniMax Code](https://code.minimax.io) - the agent product that shipped alongside M4 and is the vendor's own reference client.
- [OpenRouter: minimax/minimax-m4](https://openrouter.ai/minimax/minimax-m4) - third-party gateway listing with live price, context limits, and provider routing.

## Architecture and serving

- [MFlashKV paper](https://arxiv.org/abs/2612.09588) - model–storage co-design for serving sparse attention from an HBM–SSD hierarchy, evaluated on the 3T-class production model.
- [MiniMax-AI/MFlashKV on GitHub](https://github.com/MiniMax-AI/MFlashKV) - MIT-licensed NVMe I/O engine with CUDA and Ascend paths; needs Hopper-or-newer with RoCEv2, or Ascend 950, plus dedicated SSDs.
- [StorageReview: MFlashKV serves KV cache from SSDs at all-HBM latency](https://www.storagereview.com/news/minimax-mflashkv-open-source-kv-cache-nvme-ssd) - independent write-up of the 14.2 ms median per-output-token result and the per-GB cost comparison.
- [Pandaily: MFlashKV open-sourced with Ascend 950DT support](https://pandaily.com/minimax-mflashkv-opensource-ssd-kv-cache) - notes that this is inference infrastructure, not a new model, and lists the hot/cold block split.
- [Habr (Selectel): how MFlashKV moves KV cache to SSD](https://habr.com/ru/companies/selectel/articles/1117970/) - the most detailed third-party explanation of the 4 KiB block protocol and the kernel module.
- [Sohu: a close reading of the M4 technical report](https://m.sohu.com/a/1110459183_115128/) - walks through MSA2, MOPD, and the Ascend-versus-GB300 hardware comparison with the report's own numbers.
- [Huanqiu: 3T-class inference on domestic accelerators](https://quality.huanqiu.com/article/4UHv4qSy43H) - states the 4.48x prefill and 8x decode claims and the 20%-of-pretraining RL budget.

## API, SDK and tooling

- [OpenRouter model page](https://openrouter.ai/minimax/minimax-m4) - M4-native; useful for A/B testing against other providers without a MiniMax account.
- [SandBase MiniMax M4 card](https://blog.sandbase.ai/minimax-m4-official-launch/) - M4-native; separates what the launch actually confirmed from what was still missing on 4 December.
- [MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - pre-M4 tooling: an MCP server for MiniMax speech and video APIs, not for M4 text.
- [MiniMax platform console](https://www.minimax.io/platform) - pre-M4 account surface for keys and usage; unchanged by the M4 launch.

## Benchmarks and evaluations

- [Terminal-Bench leaderboard](https://www.tbench.ai/leaderboard) - the public board behind the 56.6 Terminal Bench 4.1 claim; check whether M4 is listed as self-reported.
- [AI Tools Review: is M4 the best open model?](https://aitoolsreview.co.uk/insights/minimax-m4) - puts the 46.7 Artificial Analysis Intelligence Index next to cost per task and flags that weights were still "coming soon".
- [VEGA: M4 benchmark cross-check](https://vega.chat/blog/minimax-m4) - lays out FrontierCode, Terminal Bench, SWE-Marathon, SWE-bench Multimodal and OSWorld side by side with the closed-model numbers MiniMax chose to show.
- [东方财富: M4 27 项开源评测登顶](https://pdf.dfcfw.com/pdf/H3_AP202612101832582115_1.pdf) - sell-side note summarising the 30-benchmark table, the five effort levels, and the withheld Cyber edition.
- [CLAW journal: M4 technical summary](https://da-claw-journal.sea-lion.ai/research/minimax-m4-2-74t-moe-msa2-mflashkv-open-weight-1m-context-scale-out-scale-in-rl-2026-12-04) - concise engineering summary of MSA2's four changes and the 4x KV footprint reduction.

## Guides and hands-on notes

- [DEV: how to run M4 locally when there are no weights](https://dev.to/alanwest/how-to-run-minimax-m4-locally-no-weights-yet-and-4-bit-needs-14-tb-1e5c) - memory arithmetic for a 2.74T model (about 1.4 TB at 4-bit) and what to run instead this week.
- [Authon: M4 local-run and memory notes](https://blog.authon.dev/minimax-m4-run-locally-memory-benchmarks) - vLLM and SGLang commands that work today against M3, plus the caveats before pointing anything sensitive at the hosted API.
- [DEV: Qwen 4 is downloadable, M4 is a promise](https://dev.to/ibrahim_moustafa_0b93eaa8/qwen-4-is-downloadable-minimax-m4-is-a-promise-hc0) - a five-question checklist for telling an open release from an announcement, applied to the M4 repository on 4 December.

## Analysis and reviews

- [Hacker News discussion digest](https://hn-tldr.com/posts/50747624) - the thread that shaped reception: benchmark-overfitting scepticism from M2/M3 users, price enthusiasm, and the prompt-privacy question.
- [AFeng: M4 saves memory with SSDs, but does it reduce NVIDIA dependence?](https://afengblog.com/blog/minimax-m4-mflashkv-ascend-inference-inflection) - argues the SSD tier is the real story and that unreleased weights cap the impact for now.
- [Core i10: 2.74T on Huawei chips at $0.80](https://corei10.com/2026/12/05/minimax-m4-price-huawei-chips-open-weights/) - compact architecture and pricing breakdown, including the five effort levels.
- [GIGAZINE: a 2.74T model from China](https://gigazine.net/gsc_news/en/20261204-minimax-m4/) - Japanese coverage with the vendor's cost-per-token comparison against Claude tiers.
- [OSCHINA: M4 发布](https://www.oschina.net/news/504057) - Chinese developer-community summary, including the security-capability disclosure and the Cyber edition.
- [财新 GPT 周报](https://www.caixin.com/2026-12-04/102511890.html) - places M4's launch in the same week as DeepSeek's Ascend inference release and Anthropic's training pause.

## Predecessor models

These are not M4-native. They matter because M4's weights are not out yet and the lineage explains the architecture.

- [MiniMax-M3 model card](https://huggingface.co/MiniMaxAI/MiniMax-M3) - the 428B model you can actually download and serve with vLLM or SGLang today.
- [MiniMax-AI/MiniMax-M2](https://github.com/MiniMax-AI/MiniMax-M2) - previous generation with deployment guides in the repository.
- [MiniMax-AI/MiniMax-M1](https://github.com/MiniMax-AI/MiniMax-M1) - the first open-weight hybrid-attention reasoning model in the line.
- [MiniMax-AI/MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) - speech and video tooling from the pre-M4 era; do not expect M4 text endpoints here.

## Known caveats

- **Weights are not published yet.** As of 11 December 2026 the GitHub repository contains the report and benchmark figure only. MiniMax says release follows internal and third-party safety evaluation, "within weeks".
- **Benchmark numbers are vendor-reported.** The 27-of-30 first-place claim comes from MiniMax's own 30-benchmark table. Community reaction on Hacker News notes that M2 and M3 were widely described as benchmark-overfit, so wait for independent runs.
- **Capability was deliberately reduced.** MiniMax says internal testing found strong offensive-security behaviour and weakened part of the public model's cyber capability, keeping a separate Cyber edition for vetted organisations.
- **Data-handling question is open.** A November 2026 OpenRouter notice, discussed in the launch thread, said test URLs embedded in prompts to MiniMax endpoints were accessed by a third party 40 to 130 hours later. MiniMax says zero data retention has been in place since 22 October 2026.
- **MFlashKV needs specific hardware.** Hopper-or-newer with RoCEv2, or Ascend 950, plus dedicated NVMe drives. It does not run on a workstation.

## Contributing

Open a pull request with one entry per line: `- [Title](URL) - one sentence on what it is and why it belongs.` Requirements: the link resolves, the resource is about M4 or its serving stack (or is clearly marked as predecessor material), and the description says something the title does not. Vendor marketing pages, reposted press releases and link farms are rejected. Please say which section the entry belongs to and whether it is M4-native.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The list itself is public domain; linked resources keep their own licenses.

## Promotional section

bestapi.fugue.pro is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

Promotional content. It does not affect the list's inclusion criteria.

Third-party service. Check availability, key handling, and billing terms before use.
