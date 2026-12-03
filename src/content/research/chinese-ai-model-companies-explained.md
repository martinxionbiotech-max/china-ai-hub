---
title: "China's Six AI Labs Explained: Who Builds What"
author: "SinoAI Hub Research Team"
description: "The six Chinese labs behind frontier models: ownership, funding, model families, open-weight strategy and how they differ commercially. Sourced figures."
published_date: "2026-09-22"
updated_date: "2026-09-22"
research_question: "Who are the organizations behind China's frontier AI models, and how do their founding histories, corporate structures and product strategies explain the shape of the model landscape in 2026?"
related_entities:
  - deepseek-v4-1-flash
  - deepseek-v4-pro
  - qwen3.8-max
  - qwen3.8-flash
  - doubao-seed-2-1-pro
  - kimi-k3
  - minimax-m3
  - glm-5.3
  - glm-5.3-flash
author_view: true
image: "/images/ai/companies-deepseek.webp"
image_credit: "AI-generated illustration (Seedream)"
sources:
  - source_name: "DeepSeek API docs — Models & Pricing"
    source_url: "https://api-docs.deepseek.com/quick_start/pricing"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Alibaba Cloud Model Studio — model pricing"
    source_url: "https://www.alibabacloud.com/help/en/model-studio/model-pricing"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Volcengine Ark — model pricing"
    source_url: "https://docs.volcengine.com/docs/ark/model-pricing?lang=zh"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "MiniMax API platform — pricing docs"
    source_url: "https://platform.minimax.io/docs/guides/pricing-paygo.md"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Kimi API — pricing"
    source_url: "https://platform.kimi.ai/docs/pricing/chat"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai docs — GLM-5.3 model page"
    source_url: "https://docs.z.ai/guides/llm/glm-5.3"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "DeepSeek — Introducing DeepSeek-V4.1-Flash"
    source_url: "https://www.deepseek.com/en/news/deepseek-v4-1-flash/"
    source_type: official
    published_date: "2026-09-10"
    last_verified: "2026-09-20"
    confidence: high
---

The six organisations behind China's frontier model families are usually discussed as one cohort. They are not one business: they differ in ownership, what they sell, how openly they license weights, and the terms a buyer signs. This article maps them against their records as of the 20 September 2026 verification date, separating documented facts from vendor claims.

## Executive Summary

Six labs account for every frontier model tracked in this database: DeepSeek, Alibaba Cloud's Qwen division, ByteDance's Doubao/Seed team, Moonshot AI, MiniMax and Zhipu AI. Three findings organise the comparison.

Ownership is private and largely undisclosed. Five of the six — DeepSeek, ByteDance, Moonshot AI, MiniMax and Zhipu AI — publish no funding detail. Only Alibaba Cloud sits inside a listed group (Alibaba Group; NYSE: BABA, HKEX: 9988). That is a disclosure fact, not a capital fact: unpublished funding does not mean absent funding, and the database records the gap rather than importing press reports.

The cohort splits into three commercial models. DeepSeek sells a price floor and MIT weights. Alibaba Cloud sells integration: closed flagships, one open MoE sibling and six regions. ByteDance sells consumer distribution and a closed, generation-premium API. Moonshot, MiniMax and Zhipu specialise in long output, cost-efficient multimodal breadth, and permissive weights plus agent surfaces.

Operational terms diverge more than headline capability. Flagship list prices span 10x in USD ($0.30 to $3.00 per 1M input), billing currency splits CNY from USD, footprints range from one region to six, and licences run from MIT to custom revenue-triggered terms. Those terms survive the next model release.

## What We Know

**[DeepSeek](/companies/deepseek/)** is the Hangzhou developer of the DeepSeek-V4 family, operating as 杭州深度求索人工智能基础技术研究有限公司. Its official pages disclose no external funding. It sells two API tiers — [DeepSeek-V4.1-Flash](/models/deepseek-v4-1-flash/) and the deprecated-but-still-listed DeepSeek-V4-Pro — and publishes weights under MIT alongside open inference infrastructure (FlashMLA, DeepGEMM, DeepEP, 3FS). Both tiers are 1M-context models with 384K maximum output and OpenAI-, Responses- and Anthropic-compatible endpoints. Frontier context, MIT weights and a $0.15 input price make it the benchmark for the other five.

**[Alibaba Cloud](/companies/alibaba-cloud/)** is the only lab here inside a public company. Its Qwen division distributes through Model Studio (Bailian) in six regions — Beijing, Singapore, Hong Kong, Frankfurt, US Virginia and Tokyo — and pairs closed API flagships ([Qwen3.8-Max](/models/qwen38-max/), Qwen3.8-Flash) with an open-weight MoE release, Qwen3.8-2.4T-A95B. Consumer and developer surfaces (Qwen Chat, Qwen Code, Qoder, QwenWork) sit on top. Model strategy cannot be read separately from the cloud business: the models drive demand for regional compute.

**[ByteDance](/companies/bytedance/)** is privately held and based in Beijing. It owns the Doubao consumer assistant, the Volcengine Ark API platform, and Seedance (video) and Seedream (image) generation. No Doubao LLM weights appear in the database. It does publish training tooling (VeOmni, Triton-distributed) — a deliberate line: sharing infrastructure with researchers while keeping serving economics proprietary.

**[Moonshot AI](/companies/moonshot-ai/)** (月之暗面) was founded in spring 2023 in Beijing. It sells the Kimi assistant and Kimi API platform and publishes [Kimi K3](/models/kimi-k3/) weights under a custom MIT-style licence that becomes conditional at scale. K3 is the output-length outlier: 1M tokens of context and 1M of maximum output, with native vision and video input.

**[MiniMax](/companies/minimax/)** (上海稀宇科技有限公司) was founded in early 2022 in Shanghai. Its portfolio is the broadest relative to its size: M-series text and agent models, H-series video, speech, image, music, and the Talkie/星野 consumer apps. Flagship MiniMax-M3 is open-weight under a Community Licence requiring attribution and, above a revenue threshold, written authorisation.

**[Zhipu AI](/companies/zhipu-ai/)** operates as Beijing Zhipu Huazhang Technology Co., Ltd. (北京智谱华章科技股份有限公司) in China and through a Singapore entity, JINGSHENG HENGXING TECHNOLOGY PTE.LTD, for its international Z.ai business. It publishes GLM weights under Apache-2.0 per GitHub metadata, sells through BigModel and Z.ai, and pairs models with agents including AutoGLM and the GLM Coding Plan.

Two absences matter. None of the five private labs records a valuation or funding history, so no capital ranking is possible from primary sources. And only two of the six company records carry a founding year, so "founded" comparisons are inconsistent.

## What the Data Shows

The flagship comparison shows how differently these companies are positioned. Prices are list prices per 1M tokens in the currency each vendor publishes; no FX conversion is applied. Every price and specification below is an official fact from vendor documentation, not an independent measurement.

| Lab | Flagship recorded | Parameters (total / active) | Context / max output | Price in / out | Weights |
|---|---|---|---|---|---|
| DeepSeek | DeepSeek-V4.1-Flash (V4-Pro deprecated) | 552B / 8B input, 16B output (V4-Pro: 1.6T / 49B) | 1M / 384K | $0.15 / $0.60 (V4-Pro $0.66 / $1.98 off-peak) | MIT |
| Alibaba Cloud | Qwen3.8-Max | 2.4T / 95B | 1M / 131K | $2.00 / $6.00 | Closed |
| ByteDance | Doubao Seed 2.1 Pro | Not disclosed | 1M / 262K | ¥6 / ¥30 | Closed |
| Moonshot AI | Kimi K3 | 2.8T / 104B | 1M / 1M | $3.00 / $15.00 | Custom, MIT-style with thresholds |
| MiniMax | MiniMax-M3 | ~428B / ~23B | 1M / 131K* | $0.30 / $1.20 | Community Licence |
| Zhipu AI | [GLM-5.3](/models/glm-53/) | 744B / 40B | 1M / 131K | $1.40 / $4.40 | Apache-2.0† |

\*MiniMax's 131K output ceiling is derived from its model-card evaluation configuration, not published as a standalone API limit. †Apache-2.0 is taken from GitHub repository metadata; the README carries no separate weights-licence section.

Eight operational points sit behind that table.

1. **Context has converged.** All six list a 1,048,576-token context. A 1M window is no longer a differentiator; it is the entry ticket.
2. **Output length has not.** Kimi K3 lists 1M output tokens, DeepSeek 384K, ByteDance 262K, and Alibaba, MiniMax and Zhipu 131K — an 8x spread on long-form generation.
3. **Flagship price spans 10x.** From MiniMax-M3 at $0.30 input to Kimi K3 at $3.00, before ByteDance's CNY price is converted.
4. **The flash floor is a three-way tie.** DeepSeek-V4.1-Flash, Qwen3.8-Flash and GLM-5.3-Flash all list $0.15 input, with outputs at $0.60, $0.47 and $0.50.
5. **Billing currency partitions the market.** ByteDance prices in CNY; every other lab prices in USD, so comparison is also an FX decision.
6. **Regional footprint is uneven.** Alibaba lists six serving regions, ByteDance lists cn-beijing only, and DeepSeek marks regions as unknown rather than publishing a list.
7. **Parameter disclosure is optional.** Five labs publish total and active parameters; ByteDance publishes neither.
8. **Only one lab is publicly listed.** Alibaba Cloud's parent trades on NYSE and HKEX; the other five disclose no public-market listing.

Three details matter for cost modelling. DeepSeek's prices are peak/off-peak, off-peak at half the peak rate; peak windows are 01:00–04:00 and 06:00–10:00 UTC, Monday to Friday. Qwen3.8-Flash prices vary by region — $0.15/$0.47 in Singapore versus $0.113/$0.382 in Beijing and Global. And Qwen3.8-2.4T-A95B is not the Max product: 262K native context extensible to about 1.01M, text-only input, always-on thinking, no hosted API.

## What Has Changed

Release cadence compressed sharply in the year to September 2026; the compression is itself a finding.

DeepSeek went from V4 Preview (2026-04-24) to V4-Pro GA (2026-08-13) to V4.1-Flash (2026-09-10) in under five months. On the day it shipped V4.1-Flash it announced V4-Pro's deprecation; its change log then said the API would continue with unchanged billing. The database records the conflict, marking V4-Pro "deprecated" while the API remains listed. A flagship can become legacy in a single release cycle — and a single announcement is an unreliable planning input.

Alibaba compressed the gap between open release and flagship snapshot: Qwen3.8-2.4T-A95B shipped 2026-08-12; qwen3.8-max-0902 followed 2026-09-02. Zhipu moved from GLM-5.2 (2026-06-16) to GLM-5.3 (2026-08-18) to GLM-5.3-Flash and FlashX (2026-08-26) — three releases in ten weeks. ByteDance shipped the Seed 2.1 family on 2026-06-23 and a 1M-context Pro (260915) in September; Moonshot released K3 on 2026-07-16; MiniMax released M3 on 2026-06-01.

Three structural changes follow.

First, the flash tier became a product category. A year earlier, cheap and long-context were separate purchases. By September 2026 three labs sold 1M-context flash models at $0.15 input, making long-context processing a volume business.

Second, openness fragmented into a spectrum. "Open versus closed" no longer describes Alibaba (closed flagships plus an open MoE), Moonshot (open flagship under a conditional licence) or MiniMax (open weights under custom community terms). ByteDance is the only lab with no open LLM weights at all.

Third, deprecation became routine operational risk. The V4-Pro conflict, GLM-5.2's deprecation and DeepSeek-V3.2's discontinuation point the same way: a migration plan belongs in the initial purchase, not the post-mortem.

What has not changed is equally instructive: none of the five private labs began publishing funding or ownership detail, ByteDance did not open any LLM weights, and no lab moved off its billing currency.

## Why It Matters

"Which model" has become a downstream question. The upstream question is "which supplier," because the supplier sets the licence, jurisdiction, billing currency, regional footprint and deprecation policy — and those terms outlive any model release.

The table makes this concrete. Selecting Kimi K3 for its 1M output also means a custom licence with a $20M revenue trigger for model-as-a-service operators and a 100M-MAU branding requirement. Selecting Doubao Seed 2.1 Pro means CNY billing, one cn-beijing region and closed weights with no exit. Selecting Qwen3.8-Max means a six-region footprint and a vendor that can also sell the open sibling if the API relationship changes. None are model-quality differences; all are procurement differences.

For analysts, the map shows three revenue logics. Alibaba monetises cloud consumption and integration. ByteDance monetises consumer reach and a premium closed API, with generation as adjacent lines. DeepSeek monetises a low-price API and uses MIT weights to seed adoption, capping pricing power while expanding surface area. Moonshot, MiniMax and Zhipu sit between: differentiated positions without a hyperscaler's distribution.

That is why the cohort should not be ranked by benchmark score. No independent, shared-methodology evaluation covers all six flagships; the database records only isolated third-party references (Artificial Analysis for Kimi K3 and a GLM-5.3-Flash index score), while every headline score is a vendor-reported claim. A ranking built on those numbers would measure marketing, not capability.

## Scenario analysis

Three decision scenarios show how the map changes the answer. Each is a decision context, not a recommendation.

| Scenario | Decision | What the evidence favours | What would change the call |
|---|---|---|---|
| Enterprise document pipeline: 1M-token contracts, data-residency requirement | Primary API vendor for 5M pages/month | Alibaba Cloud: six regions, Qwen3.8-Flash at $0.15/$0.47 in Singapore and $0.113/$0.382 in Beijing, Qwen3.8-Max for hard cases | A residency requirement in a region Alibaba does not serve, or a requirement for downloadable weights |
| On-prem product team: 8-GPU cluster, no third-party data transfer | Self-hosted open-weight model | DeepSeek-V4.1-Flash (MIT, 552B total, 8B–16B active) or GLM-5.3 (Apache-2.0, 744B/40B) | Legal review rejects Zhipu's repo-metadata licence trail, or hardware cannot fit 552B even quantised |
| Investor or analyst assessing lab durability | Which lab's revenue capture is most defensible | Alibaba (cloud bundling) and ByteDance (consumer plus closed API) have the clearest capture; DeepSeek's MIT stance limits pricing power but maximises adoption | A funding disclosure, listing filing or enterprise contract that changes the revenue picture |

**Scenario one: the enterprise pipeline.** Residency and predictable unit cost bind before benchmark rank. Alibaba is the only lab publishing six regions and a $0.15-floor flash model, with a cheaper Beijing rate, making it the lowest-friction default when residency is hard. DeepSeek remains relevant if the buyer wants MIT weights as an exit option or Anthropic-compatible endpoints; its flash output ($0.60) exceeds Qwen's Singapore rate ($0.47), so the case rests on licence and protocol, not cost.

**Scenario two: self-hosting.** Licence clarity and hardware fit point different ways. DeepSeek-V4.1-Flash is MIT with a clean trail and 552B total parameters, lighter than GLM-5.3's 744B and far lighter than Qwen's 2.4T. GLM-5.3's Apache status rests on repository metadata, not a dedicated weights-licence section — legal review may not accept it. Qwen3.8-2.4T-A95B is heaviest and carries a custom licence with revenue and MAU triggers. The decision turns on whether counsel accepts the licence before engineering tests throughput.

**Scenario three: the analyst's view.** No revenue figures are disclosed, so this is structural, not financial. Alibaba and ByteDance own distribution, giving them demand capture independent of model leadership. DeepSeek's MIT and price-floor strategy maximises adoption while capping pricing power. Moonshot, MiniMax and Zhipu have differentiated positions — output length, cost efficiency, open-plus-agent — but depend on API and subscription revenue without a cloud or consumer platform.

## Limitations and Uncertainty

Six limits bound what this article can claim.

First, funding and ownership are largely undisclosed. Five of six labs publish no funding history; the database records the absence rather than importing media reports, which prevents any ranking by size or staying power.

Second, the figures are a snapshot at the 2026-09-20 verification date. Vendor pricing pages are living documents; list prices exclude batch discounts, cache pricing, committed-use deals and regional promotions. DeepSeek's peak rate is double its off-peak rate, so effective cost depends on when requests complete.

Third, currencies are not normalised. ByteDance publishes in CNY and the rest in USD; no FX conversion is performed, so the 10x spread applies only to the five USD-priced flagships.

Fourth, benchmark evidence is vendor-reported. No independent, shared-methodology evaluation covers all six flagships, and benchmark versions differ (Terminal-Bench 2.1 versus 3.0, DeepSWE versus v1.1), so cross-lab comparison is not valid.

Fifth, several fields are structurally incomplete. ByteDance discloses no parameter counts for Seed 2.1; DeepSeek's regional footprint is unknown; MiniMax's output ceiling is derived rather than published; Zhipu's Apache-2.0 status rests on repository metadata.

Sixth, corporate structure is only partly visible. Zhipu's China and Singapore entities are documented; other private labs' internal ownership, including holding structures, is not. The V4-Pro deprecation conflict also remains unresolved, so availability should be confirmed contractually rather than inferred from an announcement.

## China AI Hub Interpretation

China AI Hub analysis indicates that the six-lab map is better understood as three supply models than as six competitors: rented API access, downloadable weights, and vertically integrated consumer distribution. Most run two of the three; none runs all three at frontier scale.

China AI Hub analysis indicates that funding opacity is itself a market fact with procurement consequences. When five of six disclose no funding or ownership detail, a buyer cannot underwrite continuity from primary sources and should treat contract terms — termination, data export, model-version pinning — as the real risk controls rather than vendor size.

China AI Hub analysis indicates that the $0.15 flash floor plus the 1M-context default has shifted competition from capability to contract. The three-way tie is unlikely to hold, but it already made long-context processing a commodity input, so vendors must differentiate on licence, region, tooling or output length.

China AI Hub analysis indicates that ByteDance's closed-weights position is the most internally consistent strategy in the set and the least flexible for buyers. It protects margin and consumer differentiation but gives an enterprise no exit if pricing or regional access changes — the mirror image of DeepSeek's MIT stance, which gives buyers an exit while capping its own pricing power.

China AI Hub analysis indicates that the most underpriced risk in the dataset is jurisdictional, not technical. The labs that publish least about ownership also publish least about regional data handling, a gap that matters more to a regulated buyer than a few benchmark points.

## Conclusion

China's frontier model market in September 2026 is a six-lab field with three commercial models and one shared baseline: every flagship lists a 1M-token context, every lab sells through an API, and every lab except ByteDance offers some path to downloadable weights. The remaining differences are commercial — price floor versus integration versus consumer premium, MIT versus Apache versus custom licences, six regions versus one, USD versus CNY.

For a buyer, the implication is procedural: map the lab before the model — confirm the legal entity, current licence text, serving region and billing currency, then test. For an analyst, consolidation should be read through distribution and licence strategy, not benchmark tables, because those are vendor-reported and the licence and distribution facts are not.

The next release will change the model names. It is unlikely to change the corporate map, which is why the map is the more durable planning document.

*Labels used above: **Official fact** (vendor documentation and pricing pages) / **Vendor-reported claim** (benchmark scores published by the vendor) / **Third-party evidence** (Artificial Analysis references, where cited) / **China AI Hub analysis** (interpretation).*
