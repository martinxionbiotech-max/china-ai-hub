---
title: "How Chinese Models Use Mixture of Experts"
author: "SinoAI Hub Research Team"
description: "Mixture-of-experts design in Chinese frontier models: activation ratios from 1.4% to 5.6%, hybrid linear attention, and the inference economics behind the trade-offs."
published_date: "2026-09-22"
updated_date: "2026-09-22"
research_question: "How do Chinese frontier labs design Mixture-of-Experts architectures in 2026, and what do activation ratios and linear-attention hybrids reveal about the economics of serving these models?"
related_entities:
  - deepseek-v4-1-flash
  - deepseek-v4-pro
  - kimi-k3
  - glm-5.3
  - glm-5.3-flash
  - minimax-m3
  - qwen3.8-max
  - qwen3.8-2.4t-a95b
author_view: true
image: "/images/ai/models-deepseek-v4-pro.webp"
image_credit: "AI-generated illustration (Seedream)"
sources:
  - source_name: "DeepSeek API docs — Models & Pricing"
    source_url: "https://api-docs.deepseek.com/quick_start/pricing"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai docs — GLM-5.3-Flash model page"
    source_url: "https://docs.z.ai/guides/vlm/glm-5.3-flash"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai docs — GLM-5.3 model page"
    source_url: "https://docs.z.ai/guides/llm/glm-5.3"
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
  - source_name: "MiniMax API — model documentation"
    source_url: "https://platform.minimax.io/docs/guides/models.md"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "GitHub — zai-org/GLM-5"
    source_url: "https://github.com/zai-org/GLM-5"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
---

## Executive Summary

Mixture-of-experts is the default architecture for Chinese frontier models, so the architecture itself is no longer the differentiator. Five labs publish sparse-MoE cards covering six flagship designs: DeepSeek-V4-Pro at 1.6T total / 49B active, Kimi K3 at 2.8T/104B, Qwen3.8-Max at 2.4T/95B, GLM-5.3 at 744B/40B, GLM-5.3-Flash at 320B/18B, and MiniMax-M3 at roughly 428B/23B. What separates them is activation ratio, attention design and disclosure.

Recorded activation ratios run from 1.4% to 5.6%. Active parameters drive per-token compute; total parameters drive memory. DeepSeek-V4.1-Flash is the clearest case, activating 8B parameters on input and 16B on output out of 552B total — an asymmetry no other model here publishes.

Attention is the second shift. Kimi K3 uses 69 KDA plus 24 Gated MLA layers, Qwen3.8 interleaves Gated DeltaNet with Gated Attention, MiniMax M3 uses MSA, and GLM-5.3-Flash combines sparse and linear attention. MoE cuts the feed-forward cost; these designs cut the attention cost that dominates at 1M tokens.

Disclosure is the third. Open-weight labs publish detailed cards because the card sells the weights; closed API providers publish almost nothing. Buyers should read that gradient as strategy, not as an engineering accident.

## What We Know

A sparse MoE replaces each layer's feed-forward network with many experts plus a router that selects a few per token. Total parameters count every expert; active parameters count those that run. The ratio is active divided by total. Shared experts always run. Attention and KV-cache bandwidth set the other half of inference cost.

**DeepSeek.** [V4-Pro](/models/deepseek-v4-pro/) is 1.6T total / 49B active (3.1%). [V4.1-Flash](/models/deepseek-v4-1-flash/) is 552B total with 8B active on input and 16B on output, described as a Causal Encoder-Decoder MoE. DeepSeek claims one-quarter the HBM and one-eighth the SSD KV-cache storage of the prior generation.

**Moonshot.** [Kimi K3](/models/kimi-k3/) publishes 2.8T total / 104B active, 93 layers (one dense), 896 experts with 16 selected plus 2 shared, 69 KDA and 24 Gated MLA layers, hidden dimension 7168, SiTU-GLU, a 401M MoonViT-V2 encoder, and MXFP4 weights with MXFP8 activations. Moonshot claims a 2.5x scaling-efficiency gain over K2.

**Alibaba.** [Qwen3.8-Max](/models/qwen38-max/) and the open [Qwen3.8-2.4T-A95B](/models/qwen38-24t-a95b/) share a 2.4T/95B MoE with 512 experts (10 routed plus 1 shared), 92 layers, hidden 8192, and 23 blocks of three Gated DeltaNet layers followed by one Gated Attention layer. The open card lists 262,144 native context, extensible to 1,010,000; the API model lists 1M by default and adds vision, video and non-thinking modes.

**Zhipu.** [GLM-5.3](/models/glm-53/) is 744B/40B and reuses the GLM-5.2 base with gains from post-training. [GLM-5.3-Flash](/models/glm-53-flash/) is a new 320B/18B base that Zhipu describes as the first open-source frontier model combining sparse and linear attention, with manifold-constrained hyper-connections and a 30T-token multimodal corpus; it claims 3.01x less attention compute and a 4.44x smaller KV cache than GLM-5.3.

**MiniMax.** [M3](/models/minimax-m3/) is roughly 428B/23B on MiniMax Sparse Attention, with vendor claims of 9x prefill and 15x decode speedup versus M2 at 1M, and one-twentieth the per-token compute.

**ByteDance.** No architecture or parameter counts are disclosed for Doubao Seed 2.1. The absence is recorded, not estimated. The [Mixture-of-Experts](/technology/mixture-of-experts/) explainer covers the mechanism.

## What the Data Shows

Prices are USD per 1M tokens; DeepSeek prices are off-peak and double at peak.

| Model | Total / active | Activation | Attention / long-context design | Context | List price (in / out) |
|---|---|---|---|---|---|
| DeepSeek-V4-Pro | 1.6T / 49B | 3.1% | Not stated in the card | 1M | $0.66 / $1.98 |
| DeepSeek-V4.1-Flash | 552B / 8B in, 16B out | 1.4% / 2.9% | Causal encoder-decoder | 1M | $0.15 / $0.60 |
| Kimi K3 | 2.8T / 104B | 3.7% | 69 KDA + 24 Gated MLA | 1M | $3.00 / $15.00 |
| Qwen3.8-Max | 2.4T / 95B | 4.0% | Gated DeltaNet + Gated Attention | 1M | $2.00 / $6.00 |
| Qwen3.8-2.4T-A95B | 2.4T / 95B | 4.0% | Gated DeltaNet + Gated Attention | 262K native; 1.01M extensible | No API price |
| GLM-5.3 | 744B / 40B | 5.4% | GLM-5.2 base (not itemised) | 1M | $1.40 / $4.40 |
| GLM-5.3-Flash | 320B / 18B | 5.6% | Sparse + linear hybrid | 1M | $0.15 / $0.50 |
| MiniMax-M3 | ~428B / ~23B | 5.4% | MSA sparse attention | 1M | $0.30 / $1.20 |

Eight operational points follow from the records:

1. **Activation band.** Seven of eight records sit between 3.1% and 5.6%; the outlier is V4.1-Flash's 1.4% input path.
2. **Asymmetry.** Only V4.1-Flash separates input and output active sets (8B versus 16B).
3. **Routing.** Kimi selects 16 of 896 experts plus 2 shared; Qwen selects 10 of 512 plus 1 shared.
4. **Context and output.** Seven records list 1M context; the Qwen open sibling is 262K native. Output ceilings include 128K (Qwen Max and both GLM models), 131K (MiniMax), 262K (Doubao), 384K (V4.1-Flash) and 1M (Kimi K3).
5. **Price spread.** Input spans $0.15–$3.00 (20x); output spans $0.50–$15.00 (30x).
6. **Cache pricing.** V4-Pro cache-hit input is $0.022 versus $0.66 (30x); V4.1-Flash is $0.003 versus $0.15 (50x).
7. **Limits and regions.** DeepSeek lists 2,500 concurrent requests for Flash and 500 for Pro. Qwen3.8-Max costs $1.65/$4.951 in Beijing and Global versus $2.00/$6.00 in Singapore.
8. **Vendor savings.** GLM-5.3-Flash claims 3.01x attention and 4.44x KV-cache reduction; MiniMax claims 1/20 per-token compute at 1M, with pricing split at 512K input.

## What Has Changed

The 2024–25 MoE story was replacing dense feed-forward blocks. The 2026 story is what happens around the experts.

DeepSeek's lineage shows the direction. V3.2 documented 61 layers, 256 routed experts with 8 selected plus 1 shared, and DeepSeek Sparse Attention. V4-Pro scaled to 1.6T/49B. V4.1-Flash then cut total parameters by about two-thirds to 552B and listed off-peak input at $0.15, 77% below V4-Pro's $0.66, while introducing the 8B/16B input-output split. That is a tier change as much as a price cut. The trend is cheaper tokens, not more experts for their own sake.

Moonshot's lineage shows a different trade. K2.6 documented 1T total, 32B active, 384 routed experts with 8 plus 1 shared, 61 layers and MLA. K3 raised total parameters 2.8x, active parameters 3.25x and experts 2.33x, while the activation ratio moved only from 3.2% to 3.7%. Capacity and absolute active compute scaled together; attention moved from MLA to KDA plus Gated MLA.

Zhipu's lineage shows where architecture work migrated. GLM-5.3 reuses the GLM-5.2 base and attributes gains to post-training, including a 50% improvement on Zhipu's in-house code benchmark. The new architecture appears one tier down, in GLM-5.3-Flash. Qwen's own table shows Qwen3.8-Max at 86.6 on Terminal-Bench 2.1 versus 74.5 for Qwen3.7-Max, a 12.1-point vendor-reported gain that architecture labels alone do not explain.

Disclosure changed too. ByteDance publishes no architecture or parameter counts for Doubao; Moonshot publishes K3 in full but not the K2.7 coding line; Alibaba documents the open Qwen3.8 sibling but not the closed Max internals.

## Why It Matters

Parameter count is a poor proxy for serving cost. Active parameters set per-token arithmetic; total parameters and precision set the memory floor.

At one byte per parameter, GLM-5.3-Flash is about 320 GB of weights, GLM-5.3 about 744 GB and V4-Pro about 1.6 TB; Kimi K3's MXFP4 format gives about 1.4 TB. Excluding KV cache and runtime overhead, China AI Hub analysis indicates a 320 GB checkpoint leaves realistic headroom on an 8×80 GB node, while a 1.4–1.6 TB checkpoint does not. That difference separates a private deployment from a multi-node project.

At 1M context, KV-cache bandwidth and attention FLOPs dominate. The vendor claims converge: 4.44x KV reduction at Zhipu, 1/20 per-token compute at MiniMax, 1/8 SSD KV cache at DeepSeek. None is independently verified, but the direction is consistent.

Cache pricing creates a second cost class. DeepSeek's cache-hit input is 30–50x below miss, so agent loops with stable prompts and tool schemas can collapse input cost while one-shot document analysis cannot. A buyer comparing headline input prices without modelling cache-hit rates will misprice the deployment.

The checklist follows: active parameters and any input/output split; weight precision; attention design and KV strategy; cache-hit price; concurrency and TPM; regions; licence. The [self-hosting guide](/guides/self-hosting-chinese-open-weights/) covers licence and hardware trade-offs.

## Scenario analysis

Two deployments illustrate the choice. Both use list prices and published limits; neither assumes a negotiated discount or an unpublished SLA.

### Scenario 1: API-served long-document agent pipeline

The workload is a 600K–900K-token document set per task, a stable system prompt and tool schema, 20K–50K tokens of output, chart and scanned-page understanding, and several teams sharing concurrency. Prefix reuse is high.

| Criterion | DeepSeek-V4.1-Flash | Qwen3.8-Max | GLM-5.3-Flash |
|---|---|---|---|
| Active parameters | 8B input / 16B output | 95B | 18B |
| Context | 1M | 1M | 1M |
| Max output | 384K | 128K | 128K |
| Input list price | $0.15 | $2.00 | $0.15 |
| Output list price | $0.60 | $6.00 | $0.50 |
| Cache-hit input | $0.003 | $0.25 (implicit cache) | Not published in reviewed card |
| Vision | Yes | Image and video | Image, video and file |
| Throughput limit | 2,500 concurrent | 1.5M TPM | Not published |

China AI Hub analysis indicates that V4.1-Flash is the strongest fit when prefix reuse is high and outputs are long: it has the lowest input price, the highest published output ceiling and the highest published concurrency. Qwen3.8-Max is more relevant when video input, six-region residency or a 1.5M TPM ceiling matters more than a 13x input-price premium. GLM-5.3-Flash is the output-cost option, with the lowest output price and native computer use, but its cache pricing and concurrency are unpublished, so a cache-heavy loop cannot be costed from the card alone.

### Scenario 2: Self-hosted open weights on a fixed fleet

The workload is a private deployment with residency constraints, a 262K–1M context requirement, text and image input, and a fixed fleet of eight-GPU nodes. There is no per-token bill; memory, licences and operations bind.

| Criterion | GLM-5.3-Flash | Qwen3.8-2.4T-A95B | Kimi K3 | DeepSeek-V4-Pro |
|---|---|---|---|---|
| Total / active | 320B / 18B | 2.4T / 95B | 2.8T / 104B | 1.6T / 49B |
| Weights-only estimate | ~320 GB at 8-bit | Precision not published | ~1.4 TB at MXFP4 | ~1.6 TB at 8-bit |
| Native context | 1M | 262K; 1.01M extensible | 1M | 1M |
| Modality | Text, image, video, file | Text only | Text, image, video | Text only |
| Licence | Apache-2.0 metadata | Custom Qwen3.8-Max licence | Kimi K3 licence | MIT |
| Status | Active | Active | Active | Deprecated |

China AI Hub analysis indicates that GLM-5.3-Flash is the only record here that plausibly fits a single eight-GPU node once KV cache and runtime overhead are added, making it the default candidate for a private multimodal deployment on a fixed budget. Qwen3.8-2.4T-A95B has a 2.4T footprint and does not publish weight precision, so its memory requirement cannot be derived from the card; its custom licence adds revenue-threshold obligations. Kimi K3 has the heaviest documented weights figure and a licence requiring a separate agreement for model-as-a-service operators above $20M in aggregate annual revenue. V4-Pro is MIT-licensed, the simplest licence, but it is deprecated and its 1.6T footprint still requires multiple nodes.

The trade-off is which constraint binds first: memory for GLM-5.3-Flash, licence and precision disclosure for Qwen3.8-2.4T-A95B, scale and licence for Kimi K3, and lifecycle for V4-Pro.

## Limitations and Uncertainty

Architecture figures are vendor-reported. None of the activation ratios, expert counts or speedup multiples has been independently verified, and the labs do not publish enough detail to reproduce the measurements.

Activation ratios are not defined uniformly. A single ratio can hide whether shared experts are counted, whether router overhead is included, and whether attention FLOPs are excluded. V4.1-Flash makes the problem explicit: 1.4% on input and 2.9% on output describe different inference phases, so a single headline understates decode cost.

Parameter counts are rounded in several cards, and precision varies or is unstated. The weights-only estimates assume one byte per parameter unless the card specifies otherwise; they exclude KV cache, activations, framework overhead and redundancy. They are planning arithmetic, not deployment guarantees.

Several records are incomplete. ByteDance discloses no architecture for Doubao. Alibaba does not publish the closed Qwen3.8-Max architecture; the shape is inferred from the open sibling it says the model is based on. MiniMax does not state weight precision on the reviewed card. GLM-5.3's attention design is described as inheriting the GLM-5.2 base, not as a standalone section. Kimi K3's modality documentation differs across its card, README and launch blog.

Prices carry their own caveats. DeepSeek prices are off-peak and double at peak. Qwen3.8-Max prices differ by region. Doubao prices are in CNY and excluded from the USD ranges. No reviewed vendor page publishes a latency SLA tied to these list prices, and concurrency limits are account-level rather than per-GPU. Benchmark scores are vendor-reported and use different harness versions: Terminal-Bench 2.1 and 3.0 are not directly comparable. Architecture can explain cost; it cannot establish quality.

## China AI Hub Interpretation

China AI Hub analysis indicates that activation ratio has become the primary cost lever in Chinese frontier design, and that the documented 1.4%–5.6% spread explains more of the list-price variation than any public quality ranking does. The cheapest models per token are not the ones with the most experts; they are the ones that activate the fewest parameters and pair that sparsity with cache-friendly serving.

China AI Hub analysis indicates that the more consequential 2026 shift is attention hybridisation, not expert count. KDA, Gated DeltaNet, MSA and Zhipu's sparse-plus-linear design all target the KV cache and quadratic attention cost that MoE alone does not solve. A lab that ships a conventional MoE with full attention at 1M context buys capability with a serving bill; a lab that ships a hybrid buys the same context with a smaller bill.

China AI Hub analysis indicates that DeepSeek's asymmetric 8B-input/16B-output activation is the most important single design idea in the dataset. It is the clearest admission that prefill and decode have different economics: prefill is compute-bound and benefits from extreme sparsity, while decode is memory-bandwidth-bound and needs more active capacity to sustain throughput. If other labs copy the pattern, single-number activation ratios will become even less useful.

China AI Hub analysis indicates that the disclosure gradient is a positioning strategy, not an engineering accident. Open-weight labs publish architecture because the card sells the weights; closed API providers withhold it because the card invites cost comparisons they do not want. A missing architecture card is a data gap, not evidence of a weaker model.

China AI Hub analysis indicates that Chinese frontier architecture is converging on a template: 1M context, sparse feed-forward experts, hybrid linear or sparse attention, cache-aware pricing, and a licence that gates large-scale commercial use. As the template spreads, architecture stops being the differentiator and post-training, tooling, price and distribution take over.

## Conclusion

MoE is the common foundation of Chinese frontier models, but the useful comparison is no longer "MoE versus dense". It is activation ratio, attention design, weight precision, cache economics and licence terms. The seven API-priced records here span a 20x input-price range and a 30x output-price range while sharing the same basic architecture family. That spread is the story.

For API buyers, model cache-hit rates and output length before comparing headline prices. For self-hosting teams, derive the memory floor from total parameters and precision, then check the licence before the benchmark table. For analysts, stop treating parameter counts as a capability ranking. The architecture explains the bill; it does not explain the score.

The next signals to watch are asymmetric activation outside DeepSeek, independently checkable KV-cache and attention-reduction figures, cache-hit pricing in more vendor cards, and whether closed providers begin disclosing architecture under competitive pressure. Until then, the conclusion is conditional: the designs are documented, the economics are directional, and the quality claims remain vendor-reported.

## Sources

- DeepSeek API docs, Models & Pricing — https://api-docs.deepseek.com/quick_start/pricing (official; verified 2026-09-20)
- Z.ai docs, GLM-5.3 — https://docs.z.ai/guides/llm/glm-5.3 (official; verified 2026-09-20)
- Z.ai docs, GLM-5.3-Flash — https://docs.z.ai/guides/vlm/glm-5.3-flash (official; verified 2026-09-20)
- Kimi, K3 release announcement — https://platform.kimi.ai/docs/release-notes/kimi-k3 (official; published 2026-07-16)
- QwenCloud, Qwen3.8-Max-0902 — https://www.qwencloud.com/models/qwen3.8-max-0902 (official; verified 2026-09-20)
- MiniMax API, model documentation — https://platform.minimax.io/docs/guides/models.md (official; verified 2026-09-20)
- GitHub, zai-org/GLM-5 — https://github.com/zai-org/GLM-5 (official; verified 2026-09-20)

*Labels used above: **Official fact** (prices, context limits and licence terms as published), **Vendor-reported claim** (parameter counts, activation ratios, speedup multiples and benchmark scores published by the labs), and **China AI Hub analysis** (our synthesis, introduced as such). No independent third-party benchmark evidence was used for the architecture comparison.*
