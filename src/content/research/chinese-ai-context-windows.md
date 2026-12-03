---
title: "Context Windows in China: 1M Tokens as Table Stakes"
author: "SinoAI Hub Research Team"
description: "Context window sizes across Chinese models, what vendors count, and why a 1M-token window says little about retrieval accuracy at depth. Sourced figures."
published_date: "2026-09-22"
updated_date: "2026-09-22"
research_question: "How do context windows and maximum output tokens distribute across Chinese frontier models in 2026, and what does the tiering reveal about the market's long-context economics?"
related_entities:
  - deepseek-v4-1-flash
  - deepseek-v4-pro
  - doubao-seed-2-1-pro
  - glm-5.3
  - glm-5.3-flash
  - kimi-k3
  - minimax-m3
  - qwen3.8-max
  - kimi-k2.7-code
author_view: true
image: "/images/ai/models-doubao-seed-2-1-pro.webp"
image_credit: "AI-generated illustration (Seedream)"
sources:
  - source_name: "DeepSeek API docs — Models & Pricing"
    source_url: "https://api-docs.deepseek.com/quick_start/pricing"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai docs — GLM-5.3 model page"
    source_url: "https://docs.z.ai/guides/llm/glm-5.3"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai docs — GLM-5.3-Flash model page"
    source_url: "https://docs.z.ai/guides/vlm/glm-5.3-flash"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Kimi — Kimi K3 release announcement"
    source_url: "https://platform.kimi.ai/docs/release-notes/kimi-k3"
    source_type: official
    published_date: "2026-07-16"
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "QwenCloud — Qwen3.8-Max-0902 model page"
    source_url: "https://www.qwencloud.com/models/qwen3.8-max-0902"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Volcengine Ark — Seed 2.1 model docs"
    source_url: "https://docs.volcengine.com/docs/ark/seed-2-1-pro"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "MiniMax API — model documentation"
    source_url: "https://platform.minimax.io/docs/guides/models.md"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
---

## Executive Summary

A 1,048,576-token context window is now the entry ticket to China's frontier tier rather than a differentiator. Fourteen of the twenty-four model records in the China AI Hub database list at least 1,000,000 tokens of context — thirteen at 1,048,576 and one at 1,000,000 — across seven vendors and both price tiers. The cheapest of those models list $0.15 per million input tokens, one-twentieth of Kimi K3's $3.00 input price.

The headline conceals four different ceilings. Advertised context is not maximum input: Qwen3.8-Max carries a 1M window while its model page caps input at 991K tokens, output at 128K and reasoning at 256K. ByteDance publishes a 1024K window for Doubao Seed 2.1 Pro, a 256K maximum answer and a 4K default answer. DeepSeek pairs 1M input with 384K output; Kimi K3 pairs 1M input with 1M output. Reading only the first number compares incomparable things.

What separates the field is the cost of re-reading a large context and the ability to write a long deliverable. Cache-hit input on DeepSeek-V4.1-Flash is $0.003 per million tokens against a $0.15 cache-miss rate — a 50x gap that decides the economics of agent loops. Output ceilings span 131,072 to 1,048,576 tokens, an eightfold spread that decides whether a model can draft a long document or only summarize one. China AI Hub analysis indicates the output ceiling and the cache price, not the window, are the parameters a professional should put in a procurement matrix.

## What We Know

"1M" is not a single quantity. Most vendors publish 1,048,576 tokens, which is 2^20 and the natural boundary of a power-of-two index; Tencent's Hunyuan Hy4 preview publishes 1,000,000, a decimal million about 4.6% smaller. Vendors also mix units inside one document: ByteDance writes 1024K where other labs write 1M, and both describe 1,048,576 tokens. The figure is a configuration choice, not a physical constant.

Vendors publish different ceilings under the same headline. Z.ai's GLM-5.3 documentation states a 1M-token context and a 128K maximum output, text input only; GLM-5.3-Flash repeats the pair with video, image, text and file input. DeepSeek's models and pricing page lists a 1M context and a 384K maximum output for both DeepSeek-V4-Pro and DeepSeek-V4.1-Flash. Qwen's Qwen3.8-Max page is the most granular: 1M context, 991K maximum input (983K in thinking mode), 128K output and a 256K reasoning budget. Volcengine's Ark model list gives Doubao Seed 2.1 Pro a 1024K context and maximum input, a 256K maximum answer, 256K maximum chain of thought and a 4K default answer. Kimi K3 is the outlier: the database records 1,048,576 tokens of context and the same figure for maximum output.

The tiers below 1M are deliberate products, not failures. Doubao Seed 2.1 Turbo holds 262,144 tokens and a 256K answer; Kimi K2.7 Code holds 262,144 and publishes no output ceiling; MiniMax-M2.7 holds 204,800; the open-weight Qwen3.8-2.4T-A95B holds 262,144. These are the low-latency, low-cost or open-weight lanes.

Disclosure is asymmetric. MiniMax-M3's 131,072 output figure is derived from its published evaluation configuration, not from a standalone API limit; the database marks the derivation. Kimi K2.7 Code's output ceiling is not stated in the fetched documentation. Hunyuan Hy4 preview has no published output ceiling.

## What the Data Shows

The nine tracked models show the shape of the market.

| Model | Context (tokens) | Max output (tokens) | List price per 1M (input / output) | Open weights |
|---|---|---|---|---|
| [DeepSeek-V4.1-Flash](/models/deepseek-v4-1-flash/) | 1,048,576 | 393,216 | $0.15 / $0.60 | Yes (MIT) |
| DeepSeek-V4-Pro | 1,048,576 | 393,216 | $0.66 / $1.98 (off-peak) | Yes (MIT) |
| [Doubao Seed 2.1 Pro](/models/doubao-seed-2-1-pro/) | 1,048,576 | 262,144 | ¥6 / ¥30 | No |
| GLM-5.3 | 1,048,576 | 131,072 | $1.40 / $4.40 | Yes (Apache-2.0) |
| [GLM-5.3-Flash](/models/glm-53-flash/) | 1,048,576 | 131,072 | $0.15 / $0.50 | Yes (Apache-2.0) |
| [Kimi K3](/models/kimi-k3/) | 1,048,576 | 1,048,576 | $3.00 / $15.00 | Yes (custom) |
| [MiniMax-M3](/models/minimax-m3/) | 1,048,576 | 131,072* | $0.30 / $1.20 | Yes (custom) |
| [Qwen3.8-Max](/models/qwen38-max/) | 1,048,576 | 131,072 | $2.00 / $6.00 | No |
| Kimi K2.7 Code | 262,144 | Not published | $0.95 / $4.00 | Not confirmed |

*Derived from the published evaluation configuration; the standalone API ceiling is not published.

Four patterns follow. First, 1M is table stakes across price bands: $0.15 flash models, $0.66–$3.00 flagships and a $0.30 open-weight model all clear it. Second, output ceilings diverge eightfold, from 131,072 to 1,048,576. Third, the cheapest long-context models are not the smallest: GLM-5.3-Flash is a 320B-parameter model with 18B active, DeepSeek-V4.1-Flash is 552B with 8B active on input and 16B on output, while the flagships activate 49B to 104B. Serving cost at long context tracks active parameters and KV cache, not total parameters.

| Model | Advertised context | Max input | Max output | Other stated limit |
|---|---|---|---|---|
| Qwen3.8-Max | 1M | 991K (983K thinking) | 128K | 256K max reasoning |
| Doubao Seed 2.1 Pro | 1024K | 1024K | 256K | 4K default answer; 256K max CoT |
| DeepSeek-V4.1-Flash | 1M | Not separated | 384K | — |
| GLM-5.3 | 1M | Not separated | 128K | Text-only input |
| Kimi K3 | 1M | Not separated | 1M | Fixed temperature and top_p |

Re-reading cost is the least visible number. DeepSeek prices a cache-hit input token at $0.003 per million against $0.15 for a cache miss — the 50x gap rewards workloads that resend a stable prefix. Qwen3.8-Max prices implicit cache input at $0.25 against a $2.00 standard rate (8x cheaper) and explicit cache reads at $0.17. MiniMax-M3 documents at least 512K guaranteed usable context and splits its price at the 512K input boundary, so the headline rate does not describe a full-window request. Kimi K3 prices output at five times its input; DeepSeek-V4.1-Flash at four times; GLM-5.3-Flash at 3.3 times.

Long-context quality is almost undocumented. The database records exactly one retrieval result at depth: Qwen3.8-Max at 92.9 on MRCR v2 at 256K, vendor-reported. No model in the set has a published retrieval score at 1M tokens. Architectural responses are visible even where quality evidence is not: GLM-5.3-Flash combines sparse and linear attention and claims 3.01x lower attention computation and 4.44x smaller KV cache than GLM-5.3; MiniMax-M3's sparse attention claims 9x faster prefill and 15x faster decode at 1M context. Both are vendor claims about serving economics, not retrieval accuracy.

## What Has Changed

The window moved down-market. A capability that was flagship-only a generation ago is now the default of the cheapest tier: DeepSeek-V4.1-Flash, Qwen3.8-Flash and GLM-5.3-Flash all pair a 1M window with $0.15 input pricing. Long context is no longer sold at a premium; it is the baseline feature of the volume segment.

The output ceiling moved up at two labs and stayed put at the others. DeepSeek extended the output ceiling to 384K on both V4-Pro and V4.1-Flash; Kimi K3 offers 1M output. GLM-5.3, GLM-5.3-Flash, Qwen3.8-Max, Qwen3.8-Flash and MiniMax-M3 remain at 131,072. The input window converged while the output ceiling diverged, which is the opposite of the previous generation's pattern.

Open weights reached 1M. DeepSeek ships MIT-licensed weights, Zhipu Apache-2.0, Moonshot a custom K3 license and MiniMax a community license with revenue and attribution conditions. A self-hosted 1M-context deployment is now a documented option rather than a research project, although the memory bill falls on the operator.

Pricing became structural rather than linear. Peak and off-peak rates (DeepSeek charges double during 01:00–04:00 and 06:00–10:00 UTC on weekdays), cache-write and cache-read tiers, regional price differences and long-context boundaries all mean that one list price no longer describes one workload. The invoice depends on when and how the context is sent.

Product identity churned under a stable window. GLM-5.2 is marked deprecated and GLM-5.3 is the same base model with post-training gains — the same window, better capability. DeepSeek-V4-Pro is marked deprecated while its API remains documented and billed; the database records the official conflict rather than resolving it. The Kimi K2 series is scheduled for retirement by end-December 2026. A stable spec sheet sits on an unstable product line.

## Why It Matters

Long context is now a pricing problem more than a capability problem. Loading a 1M-token corpus costs $0.15 on a flash model and $3.00 on Kimi K3 — a 20x difference for the same nominal read. Add 10,000 output tokens and the gap holds: about $0.156 versus $3.15. For synthesis over large document sets, the cheap tier is the rational default; the flagship premium buys output headroom, not window size.

KV cache is the hidden bill. Attention memory grows with tokens, and every efficiency claim is really a claim about serving cost: GLM-5.3-Flash's 3.01x attention and 4.44x KV reduction, MiniMax-M3's 9x prefill and 15x decode at 1M. These are vendor figures, not independent measurements, but they identify the real constraint for anyone who self-hosts. A 1M window that fits in memory at 18B active parameters is a different product from one that fits at 104B.

The output ceiling defines the deliverable class. A 128K ceiling supports long reports and multi-file summaries; a 393K ceiling supports book-length drafts; a 1M ceiling supports a whole-codebase rewrite in one response. Procurement that specifies "1M context" without an output ceiling has specified the cheap half of the product.

Defaults are part of the price. Doubao's 4K default answer, GLM's always-on reasoning at max effort by default and DeepSeek's thinking-by-default mode all change the tokens billed per request. The list price is not the invoice. For a buyer with data-residency obligations, Doubao's cn-beijing-only endpoint also turns a context decision into a jurisdictional one.

The [long-context technology page](/technology/long-context/) records the mechanism and the [long-context selection guide](/guides/long-context-model-selection/) records the workload routing; this page adds the cross-model distribution and the cost arithmetic. The broader model landscape is in [China's AI models in 2026](/research/state-of-chinas-ai-models-2026/).

## Scenario analysis

**Scenario one: a legal-tech buyer processing discovery sets.** A twelve-person team receives document sets large enough to fill several hundred thousand tokens and needs a chronology with citations, roughly 20,000 output tokens per matter. The binding constraints are input cost and an output ceiling above 131K. DeepSeek-V4.1-Flash at $0.15/$0.60 with 393K output fits; GLM-5.3-Flash at $0.15/$0.50 fits the read but caps output at 131K. Kimi K3 would cost 20x more per read for output headroom the team does not need. The team should test retrieval at 300K–600K tokens: the only published anchor is a 256K score.

**Scenario two: a coding-agent developer running long trajectories.** A forty-step task re-sends a 300K-token repository context on every step, for 12M input tokens per task. At DeepSeek's cache-miss rate of $0.15 per million, that is $1.80 per task; at the $0.003 cache-hit rate it is $0.036, a 50x difference that depends entirely on keeping the prefix byte-stable. Kimi K3 at $3.00 per million would cost $36 per task. The documented fit is DeepSeek-V4.1-Flash or GLM-5.3-Flash, with GLM-5.3-FlashX's claimed 200 tokens per second relevant only if latency, not cost, is the constraint. The developer should verify cache TTL, prefix invalidation behaviour and whether the harness preserves message ordering; the Kimi K2 series should be excluded from new builds given its end-2026 retirement notice.

**Scenario three: a university lab self-hosting a long-context model.** The lab needs open weights, a reproducible checkpoint and a 1M window for retrieval research. The binding constraints are license, checkpoint stability and KV-cache memory. GLM-5.3-Flash is the cleanest documented fit: Apache-2.0, 320B total with 18B active, and an explicit 4.44x KV-cache reduction claim against GLM-5.3. MiniMax-M3 is a viable alternative at ~428B total and ~23B active, but its community license adds attribution and revenue conditions. Hunyuan Hy4 is Apache-2.0 but preview-only with no published output ceiling. The lab should size memory at its target length and check whether the published checkpoint matches the API snapshot — DeepSeek's record flags that ambiguity.

| Scenario | Binding constraint | Documented fit | Why | Verify first |
|---|---|---|---|---|
| Legal discovery | Read cost plus output above 131K | DeepSeek-V4.1-Flash | $0.15 input, 393K output, MIT weights | Recall at 300K–600K tokens |
| Coding agent | Cache-hit rate and prefix stability | DeepSeek-V4.1-Flash or GLM-5.3-Flash | $0.003 cache hit; 1M window at $0.15 | Cache TTL and prefix invalidation |
| Self-hosting lab | License, checkpoint, KV memory | GLM-5.3-Flash | Apache-2.0, 18B active, 4.44x KV claim | Memory at target length; checkpoint match |

The three scenarios point at different models for the same nominal capability: the decision moves to the second and third numbers on the spec sheet. The [Kimi K3 vs Qwen3.8-Max comparison](/comparisons/kimi-k3-vs-qwen38-max/) shows the same split at the flagship end.

## Limitations and Uncertainty

The largest gap is retrieval quality at depth. The database records exactly one long-context retrieval result — Qwen3.8-Max at 92.9 on MRCR v2 at 256K, vendor-reported — and no score at 1M tokens for any model. Advertised length is not usable length; middle-context degradation is not measured here, and a buyer who needs 800K-token recall has no public evidence to rely on.

Benchmark comparisons are not apples-to-apples. DeepSeek reports Harness results in minimal mode at max effort; GLM reports Terminal-Bench 3.0 while DeepSeek and Kimi report Terminal-Bench 2.1; Qwen's MRCR figure comes from a different evaluation setup. Scores should not be ranked across vendors, and vendor scores on vendor harnesses are upper bounds until reproduced.

Tokens are not comparable units. Tokenizers differ, so a token of Chinese text, code or English prose occupies different amounts of text, and per-token prices do not translate into per-document costs without measurement.

Prices are conditional. ByteDance bills in CNY, most others in USD; Qwen's regional prices differ; DeepSeek's peak rate is double off-peak between 01:00–04:00 and 06:00–10:00 UTC on weekdays; cache writes and TTLs are billed separately on several platforms. MiniMax-M3 splits its price at the 512K input boundary. Any total cost estimate that ignores these conditions is wrong by a factor, not a rounding error.

Undisclosed ceilings remain: MiniMax-M3's standalone output limit, Kimi K2.7 Code's output and Hunyuan Hy4 preview's output. Lifecycle risk is real: deprecations, dated snapshots and rolling models such as Doubao Seed Evolving make reproducibility a separate procurement question.

## China AI Hub Interpretation

The market has commoditized the window and is now competing on the cost of using it. China AI Hub analysis indicates that the 1M-token window has become a qualifying threshold rather than a differentiator, because every flagship and most flash models in the tracked set now clear it. China AI Hub analysis indicates that the output ceiling is the parameter that should anchor procurement, because it determines whether a model can produce a deliverable or only read one. China AI Hub analysis indicates that serving economics — active parameters, attention design and cache pricing — now matter more than the advertised window, because the window is cheap to match and expensive to serve.

Three postures are visible. The closed flagships, Qwen3.8-Max and Doubao Seed 2.1 Pro, compete on integration, multimodality and agent features while keeping 128K–256K output ceilings. The output specialist, Kimi K3, sells the only 1M-output pairing in the set at a 5x output-to-input price ratio. The efficiency engineers — GLM-5.3-Flash, MiniMax-M3 and DeepSeek-V4.1-Flash — sell 1M windows at flash prices and compete on KV-cache and active-parameter design. China AI Hub analysis indicates that open weights at 1M are a hedge against vendor churn rather than a cost-saving measure, because self-hosting shifts spend from tokens to memory and operations.

The next differentiator is unlikely to be a larger window. China AI Hub analysis indicates that the absence of published 1M-scale retrieval evidence is the largest single gap in the public record, and that the first vendor to publish reproducible needle-in-a-haystack and multi-hop results at 1M will have a more defensible claim than any spec-sheet increase. Until then, buyers should treat the window as a necessary condition and test retrieval at their own depth.

## Conclusion

The 1M-token window is now the baseline, not the advantage. The differences that matter are the output ceiling, the cache-hit price and the serving efficiency behind them: 131K versus 1M output, $0.003 versus $0.15 per cached million, 18B versus 104B active parameters. A buyer should record four numbers for every candidate — maximum input, maximum output, maximum reasoning budget and default answer length — then price a realistic request with cache and peak multipliers, then test retrieval at the depth the workload actually uses. The window starts the evaluation; it does not end it.

*Labels used above: **Official fact** (vendor documentation and the China AI Hub database), **Vendor-reported claim** (published benchmark scores, speed and efficiency figures), and **China AI Hub analysis** (our synthesis, always introduced as such).*
