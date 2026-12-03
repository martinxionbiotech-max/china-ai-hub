---
title: "How Chinese AI Model Pricing Changed: Flash Tiers"
author: "SinoAI Hub Research Team"
description: "The shift in Chinese model pricing since 2024: flash tiers, cache discounts, the $0.15 input floor and what the trajectory implies for buyers."
published_date: "2026-09-22"
updated_date: "2026-09-22"
research_question: "What has actually changed in Chinese AI model API pricing during 2026, and what does the current price structure across six providers reveal about the economics of the market?"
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
image: "/images/ai/pricing-deepseek.webp"
image_credit: "AI-generated illustration (Seedream)"
sources:
  - source_name: "DeepSeek API docs — Models & Pricing"
    source_url: "https://api-docs.deepseek.com/quick_start/pricing"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "DeepSeek API Change Log"
    source_url: "https://api-docs.deepseek.com/updates"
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
  - source_name: "MiniMax API platform — pay-as-you-go pricing"
    source_url: "https://platform.minimax.io/docs/guides/pricing-paygo.md"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Kimi API — pricing"
    source_url: "https://platform.kimi.ai/docs/pricing/chat"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
  - source_name: "Z.ai pricing"
    source_url: "https://docs.z.ai/guides/overview/pricing"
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

## Executive Summary

The headline number in Chinese AI pricing barely moved in 2026. What moved was everything behind it. By 20 September 2026, the cheapest general-purpose text tier at DeepSeek, Alibaba and Zhipu had converged on **$0.15 per 1M input tokens**, all paired with a 1M-token context window.

The floor is a reference price, not a bill. At a 10:1 input-to-output ratio, output accounts for 43–56% of monthly cost at those three models, because output is priced 3.1–4.0x higher. Cache-hit prices differ by 10x. DeepSeek doubles its rates in windows covering seven of the nine hours of the Chinese business day. Alibaba charges 33% more for Qwen3.8-Flash in Singapore than in Beijing.

The documented changes were mostly *mechanism* changes, not cuts below the floor: DeepSeek's peak/off-peak billing on 16 August, MiniMax's halving converted into a standing discount, and Alibaba's Qwen3.8-Max snapshot at an unchanged price. Only the 10 September V4.1-Flash release is a conventional headline cut.

For cache-heavy, input-dominated, off-peak batch work, the $0.15 floor is real and DeepSeek's 2%-of-input cache is the cheapest instrument. For synchronous, output-heavy products, the same floor can produce the most expensive bill.

## What We Know

"Flash" is not a vendor-standard label. This article uses it to mean the cheapest general-purpose text model each provider sells on its public API at the verification date: DeepSeek-V4.1-Flash, Qwen3.8-Flash, GLM-5.3-Flash, Doubao Seed 2.1 Turbo, MiniMax-M3 and Kimi K2.7-Code.

Three evidence layers are kept separate: **Official fact** (a price, date or rule from a vendor pricing page, change log or release note), **Vendor-reported claim** (a capability or benchmark statement the vendor publishes about itself), and **China AI Hub analysis** (our interpretation, always labelled). The dataset records five documented before-and-after price events across six providers. Absence of a record is not evidence of stability; it is evidence that no change was recorded in a citable form.

Prices were re-read from the cited official pages on 2026-09-20 and cross-checked against China AI Hub [pricing records](/pricing/deepseek/). Figures are USD per 1M tokens unless marked CNY; CNY is left unconverted because conversion embeds an exchange-rate assumption the vendor does not make. This is a snapshot, not a time series. The complementary [pricing-evolution analysis](/research/how-chinese-ai-api-pricing-has-changed/) asks where competition moved; this article asks what the cheapest tier costs to use.

## What the Data Shows

All rows are official list prices at the verification date.

| Provider | Cheapest general text model | Input | Output | Cache hit | Context | Pricing condition |
|---|---|---:|---:|---:|---:|---|
| DeepSeek | V4.1-Flash | $0.15 | $0.60 | $0.003 | 1,048,576 | Off-peak; peak is 2x |
| Alibaba | Qwen3.8-Flash | $0.15 | $0.47 | $0.016 | 1,048,576 | Singapore; Beijing/Global $0.113/$0.382 |
| Zhipu | [GLM-5.3-Flash](/models/glm-53-flash/) | $0.15 | $0.50 | $0.03 | 1,048,576 | Cache storage limited-time free |
| MiniMax | M3 | $0.30 | $1.20 | $0.06 | 1,048,576 | ≤512K input; 2x above; permanent 50% off list |
| ByteDance | Doubao Seed 2.1 Turbo | ¥3.00 | ¥15.00 | ¥0.60 | 262,144 | CNY only; low-priority ~50% |
| Moonshot | Kimi K2.7-Code | $0.95 | $4.00 | $0.19 | 262,144 | No flash tier; thinking always on |

Three of six providers list $0.15, and all three pair it with 1,048,576 tokens. Two publish open weights — DeepSeek under MIT, GLM-5.3-Flash under Apache-2.0 per repository metadata — so the floor is also an open-weight price point.

The most important number is not in the input column. At a 10:1 ratio — a reasonable shape for retrieval-augmented chat and document extraction — output is 43% of the bill at GLM-5.3-Flash, 46% at Qwen3.8-Flash and 56% at DeepSeek V4.1-Flash at peak. The input price is identical; the bill is not.

### Eight operational data points

1. **$0.15 is the modal floor, not a universal one.** The other three are 2x, about 2.8x and 6.3x higher on input.
2. **1M context is now a floor feature.** DeepSeek, Qwen, GLM and MiniMax list 1,048,576 tokens at their cheapest tier; Kimi K2.7-Code and Doubao Turbo cap at 262,144. See [context-window research](/research/chinese-ai-context-windows/).
3. **Output price is the first tiebreaker.** $0.47, $0.50 and $0.60 per 1M output is a 28% spread on an identical input price.
4. **Cache price is the second, larger tiebreaker.** $0.003, $0.016 and $0.03 is a 10x spread; at 90% hit, effective input is $0.0177, $0.0294 and $0.042.
5. **Output dominates at realistic ratios.** At 10:1 it is 43–56% of spend; at 20:1, 27–39%; at 1:1, 88–93%.
6. **DeepSeek's peak is the Chinese business day.** 01:00–04:00 and 06:00–10:00 UTC weekdays, excluding Chinese holidays — seven of nine Beijing business hours, at 2x.
7. **Region is a price variable at Alibaba.** Qwen3.8-Flash is $0.15/$0.47 in Singapore and $0.113/$0.382 in Beijing and Global — a 32.7% premium; Qwen3.8-Max carries a 21.2% premium.
8. **Cliffs and speed tiers are separate products.** MiniMax doubles above 512K and charges 1.5x for priority; Zhipu's FlashX is 2.47x Flash; ByteDance's low-priority is about 50%.

The crossover can be calculated: with identical input prices, the break-even cache-hit rate is the output premium divided by the cache saving times the input-to-output ratio. DeepSeek versus Qwen at 10:1 is 0.13 / (0.013 × 10) = 100%; at 20:1, 50%. DeepSeek versus GLM at 10:1 is 37%.

## What Has Changed

DeepSeek opened V4-Pro and V4-Flash on 24 April and scheduled the legacy chat names to retire on 24 July. V4-Flash-0731 entered public beta on 31 July. V4-Pro reached GA on 13 August, alongside peak/off-peak pricing effective 16:00 UTC on 16 August, off-peak at 50% of peak. Zhipu released GLM-5.3-Flash on 26 August. Alibaba's Qwen3.8-Max-0902 snapshot, dated 2 September, carries the same $2/$6 Singapore list. DeepSeek released V4.1-Flash on 10 September, reduced API prices, retired V4-Flash and V4-Flash-Vision-Exp, and routed the legacy names. MiniMax moved M3 from $0.60/$2.40 to $0.30/$1.20 as a "permanent 50% off" promotion with no effective date.

Three readings follow. First, the floor held while capability rose. V4.1-Flash is $0.15/$0.60 with 1M context and a **vendor-reported** Terminal-Bench 2.1 score of 90.6, against 87.9 for V4-Pro at $0.66/$1.98. If the comparison holds under a common harness — the vendor does not publish a cross-model harness note — the flash tier absorbed the previous flagship's agentic-coding position at roughly a quarter of the input price. Second, the mechanism changed more than the number: peak/off-peak, permanent discount, snapshot upgrade, regional lists, batch and priority tiers, cache-storage fees. Third, the tier boundary blurred: flash models now ship 1M context and flagship-class agentic claims, so "small model for small jobs, big model for big context" no longer describes the line.

What did not change is equally informative. No provider went below $0.15 input. Moonshot kept K3 at $3/$15. ByteDance kept CNY-only pricing. Four of six providers have no documented price-change event at all, a data limitation rather than a market fact. The clearest structural change is what the cheapest tier now includes: a 1M window, native vision at DeepSeek and Qwen, and open weights in two of the three floor models.

## Why It Matters

**Vendor selection is a workload-shape decision.** A support bot, a batch extractor and a coding agent should not shortlist the same models. Input-heavy batch work weights cache price and off-peak scheduling; output-heavy chat weights the output rate; latency-sensitive products price the speed tier separately.

**Architecture is a pricing lever.** Stable prefixes raise cache hits. Capping `max_completion_tokens` cuts output. Queueable jobs move off-peak. Chunking below 512K avoids MiniMax's cliff. Choosing Beijing over Singapore at Alibaba is worth 25–33% on Flash. These are engineering decisions with the same effect as a discount, sometimes larger. See [open weight versus API economics](/research/open-weight-vs-api-structural-analysis/).

**Migration risk is a cost line.** V4-Flash was released on 31 July and retired on 10 September — about six weeks. Legacy names still route, but the model underneath changed. A vendor 20% cheaper is not cheaper if it forces a migration every quarter. Version pinning, deprecation notice and a tested fallback belong in the decision.

At $0.09–$0.17 per 1M blended tokens, a 1.2B-token monthly workload on the three floor models costs $124–$229 — less than the engineering time to switch. Above roughly 10B tokens per month, a 2x difference is material and the rate card decides. China AI Hub analysis: below that threshold, procurement attention belongs on reliability, deprecation policy and output quality.

## Scenario analysis

Two workloads show how the same rate card produces different rankings. Both use official list prices and the cache-read rates above; neither includes retries, cache writes, storage or taxes. Token counts are assumed, not metered.

**Scenario A — customer-support assistant.** 1.2B input and 120M output tokens per month, a 70% cache hit, and requests in 09:00–18:00 Beijing time on weekdays. Synchronous, so no off-peak shift. DeepSeek is billed at a blend of seven peak hours and two off-peak (78% peak); the others at list.

**Scenario B — overnight document extraction.** 3B input and 300M output tokens per month, an 80% cache hit, and a batch window from 18:00 to 02:00 UTC. DeepSeek is billed entirely off-peak; Qwen in Singapore; GLM at standard international; MiniMax assumes every request stays below 512K.

| Model and basis | Scenario A monthly | Scenario B monthly | Annualized A |
|---|---:|---:|---:|
| DeepSeek V4.1-Flash, all off-peak | $128.52 | $277.20 | $1,542 |
| DeepSeek V4.1-Flash, 78% peak blend | $228.51 | — | $2,742 |
| Qwen3.8-Flash, Singapore | $123.84 | $269.40 | $1,486 |
| GLM-5.3-Flash, standard | $139.20 | $312.00 | $1,670 |
| MiniMax M3, ≤512K | $302.40 | $684.00 | $3,629 |

In Scenario A, Qwen is cheapest at $123.84, GLM $139.20, DeepSeek $128.52 all-off-peak and $228.51 at the realistic blend, MiniMax $302.40. Best versus worst is 2.4x. The largest driver is not a list price but DeepSeek's definition of peak: the same model costs about $100 more per month because the product is used when Chinese businesses are awake. The scheduling conclusion is China AI Hub analysis. The [DeepSeek versus Qwen3.8-Flash comparison](/comparisons/deepseek-v4-1-flash-vs-qwen38-flash/) shows the same trade at unit-price level.

In Scenario B, Qwen is again cheapest at $269.40, DeepSeek $277.20, GLM $312.00, MiniMax $684.00. The top three sit within 16%, and first versus second is 2.9% — inside tokenizer, retry and prompt variance. DeepSeek's cache is 5.3x cheaper per hit than Qwen's, but its output is 28% more expensive; at 10:1 and 80% cache, the saving does not cover the premium. The break-even is a 100% hit rate at this ratio. The "cheap" model is not the cheapest for this shape.

Two sensitivities matter more than the ranking. Beijing rather than Singapore would cut Qwen to roughly $100 in A and $221 in B — indicative only, because the Beijing cache-read price is not separately documented. If cache hit falls from 70% to 50%, Scenario A costs rise by about a quarter; if output share doubles to 20%, output becomes 60–72% of the bill and Qwen's output advantage widens. A buyer who has not measured both does not know which column applies. See [paying for Chinese AI APIs](/guides/paying-for-chinese-ai-apis/) for the billing mechanics.

## Limitations and Uncertainty

**List price is not effective price.** Free quotas, limited-time cache-storage waivers, console discounts and negotiated enterprise rates are outside the model. Alibaba's Singapore free quota of 1M tokens for 90 days, Zhipu's limited-time free cache storage and MiniMax's standing 50% discount all make effective price different from list.

**Cache economics are modelled on reads only.** Kimi charges cache writes at $3 per 1M tokens for a five-minute TTL or $6 for one hour; Alibaba charges cache creation at 125% of input; ByteDance bills storage hourly at ¥0.017 per 1M tokens. Frequent cache creation can erase the read discount. Token counts also vary 10–20% between tokenizers, the same order as some gaps discussed here.

**Regional and currency assumptions are coarse.** ByteDance prices only in CNY; 7.1 CNY/USD is indicative. Alibaba's Beijing cache-read price is not separately documented, so the Beijing sensitivity is an inference.

**The documented record is sparse, and official pages can conflict.** Five price events cannot establish a trend. DeepSeek's 10 September release note says V4-Pro requests would route to V4.1-Flash after 14 September until V4.1-Pro launches; the same-day change log says V4-Pro service continues with billing unchanged. Any production plan that depends on V4-Pro should test the endpoint rather than trust either page. The V4.1-Flash versus V4-Pro benchmark comparison is vendor-reported.

**The category is ours, and this is a snapshot.** "Flash tier" is an analytical construct; MiniMax-M3 is a flagship priced near the floor, not a flash model. Prices changed after 2026-09-20 in several of these product lines, so the pages should be re-read before any purchase order.

## China AI Hub Interpretation

The evidence supports a specific reading of the market, and it is narrower than "prices fell."

China AI Hub analysis indicates that the $0.15 flash tier has become the market's reference price rather than its profit center. Three independent providers converged on the same input number and 1M context window within months. That is what a reference price looks like: a point competitors match because buyers expect it, while margin is recovered in output tokens, cache reads, speed tiers and regional lists.

China AI Hub analysis indicates that the input-price floor is a procurement illusion for any workload with a meaningful output share. At 10:1, 43–56% of the bill is output. A team that selects on the $0.15 number and then generates long answers has optimized the smallest differentiated component of its cost.

China AI Hub analysis indicates that DeepSeek's peak/off-peak design turns the lowest list price in the market into the most expensive default for China-business-hours products. Peak covers seven of nine Beijing business hours. A synchronous product for Chinese users pays 2x almost continuously, which is why DeepSeek's blended Scenario A cost is 85% above Qwen's despite an identical off-peak input price.

China AI Hub analysis indicates that the next phase of competition will be fought over effective-price engineering — cache economics, scheduling classes, regional lists and batch modes — rather than another cut below $0.15.

China AI Hub analysis indicates that buyers should treat "1M context at $0.15" as a capability statement, not a cost forecast. It describes what the entry tier can hold; it says nothing about cost until output length, cache behaviour and scheduling are specified.

The counter-thesis deserves space. If a workload is input-dominated, cache-heavy and schedulable off-peak — classification, short-output extraction, retrieval over a stable corpus — DeepSeek's 2%-of-input cache wins, and the break-even maths shows it. If enterprise negotiations flatten list differences, or Zhipu and Alibaba cut output rather than input prices, the ranking changes without any change to the $0.15 headline. This is a reading of the current structure, not a forecast that it will hold.

## Conclusion

Three conclusions follow. **One:** the flash tier standardized at $0.15 input and 1M context across three providers, two open-weight — more capability at the floor rather than a lower floor. **Two:** the bill is set by output price, cache-hit share, scheduling and region, not the input rate; at 10:1, output is 43–56% of spend, and the cheapest input price can produce the most expensive synchronous bill. **Three:** the documented events were mechanism changes and repackaging, not a race below $0.15; the next competition is over effective-price engineering.

For a buyer, the sequence is: measure the input-to-output ratio and cache-hit rate before shortlisting; price the workload at its real scheduling window and region; treat speed, priority and batch as separate products; put version pinning and deprecation notice into the contract. Above roughly 10B tokens per month, run the break-even calculation for each candidate; below that, the difference is likely smaller than the cost of switching. See [choosing by price](/guides/choosing-by-price/) for the decision framework and the [MoE architecture research](/research/chinese-ai-moe-architectures/) for why sparse models make the floor sustainable.

The floor is real. The bill is not the floor.

## Sources

All sources verified 2026-09-20.

- [DeepSeek — Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing) — list prices, cache rates, peak/off-peak windows.
- [DeepSeek — Change Log](https://api-docs.deepseek.com/updates) — V4 releases and billing changes.
- [Alibaba Cloud Model Studio — pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing) — Qwen3.8 regional prices and cache rules.
- [Volcengine Ark — pricing](https://docs.volcengine.com/docs/ark/model-pricing?lang=zh) — Doubao Seed 2.1 CNY prices and low-priority tier.
- [MiniMax — pay-as-you-go pricing](https://platform.minimax.io/docs/guides/pricing-paygo.md) — M3 standard and priority tiers.
- [Kimi — pricing](https://platform.kimi.ai/docs/pricing/chat) — K3 and K2.7-Code rates, cache writes.
- [Z.ai — pricing](https://docs.z.ai/guides/overview/pricing) — GLM-5.3, Flash and FlashX rates; see the [Zhipu pricing record](/pricing/zhipu-ai/).
- [DeepSeek — V4.1-Flash announcement](https://www.deepseek.com/en/news/deepseek-v4-1-flash/) — 10 September release.

*Labels used above: **Official fact** (prices, dates and billing rules from vendor pricing pages and change logs), **Vendor-reported claim** (capability and benchmark statements published by the vendor), and **China AI Hub analysis** (our interpretation, always introduced as such).*
