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

The most important change in Chinese model pricing is not a single headline cut. It is the separation of the market into a low-cost flash tier, a mid-tier workhorse and a premium reasoning tier, with cache pricing and batch discounts layered on top. The tracked records now include 1M-context models at $0.15 per 1M input tokens and flagship models at $2–$3 per 1M input tokens. That is a 10–20x spread inside the same broad capability market, and it changes how a buyer should budget.

The second change is currency and packaging. Some records are priced in USD, others in CNY; some prices are per 1M tokens, others are per kit or per subscription; some include cache discounts and batch rates, others do not. A table that mixes these rows without labels is not a price comparison. China AI Hub analysis indicates that the buyer's real task is to normalize the unit, the currency and the cache assumption before comparing anything.

## What We Know

The database records API pricing at the model level. A representative slice:

| Model | Input /1M | Output /1M | Currency | Position |
|---|---:|---:|---|---|
| DeepSeek-V4.1-Flash | 0.15 | 0.60 | USD | low-cost flash |
| Qwen3.8-Flash | 0.15 | 0.47 | USD | low-cost flash |
| GLM-5.3-Flash | 0.15 | 0.50 | USD | low-cost flash |
| MiniMax-M3 | 0.30 | 1.20 | USD | low-cost multimodal |
| GLM-5.3 | 1.40 | 4.40 | USD | mid-tier flagship |
| Qwen3.8-Max | 2.00 | 6.00 | USD | premium generalist |
| Kimi K3 | 3.00 | 15.00 | USD | premium long-context |
| Kimi K3.1 Pro | 13.00 | 68.00 | CNY | China-platform flagship |
| Doubao Seed 2.1 Pro | 6.00 | 30.00 | CNY | consumer/cloud bundle |

The flash tier is not a smaller version of the flagship in a simple linear sense. It is a different product: lower price, sometimes lower context, sometimes fewer modalities, and often a different serving path. The premium tier buys reasoning, output length, modalities, support or a brand relationship; the buyer has to decide which of those is actually needed.

## What the Data Shows

The floor is real. Three records sit at $0.15 input per 1M tokens, and at that price the input side of a large evaluation is almost free relative to engineering time. The output side is where the bill accumulates: $0.47–$0.60 per 1M output tokens is still cheap, but an agent that writes long reports or patches can consume many more output tokens than input tokens.

The spread is not explained by context alone. A 1M-context flash model and a 1M-context flagship can differ by more than 10x on input price. The premium is attached to reasoning depth, modality, latency, brand and tooling, not to the window. A buyer who assumes "1M context means premium" will overpay.

The currency problem is structural. CNY and USD rows cannot be compared without an explicit conversion and a date. A CNY price can look large in nominal terms and small after conversion; a USD price can look small and still be more expensive once cache, batch and region are accounted for. The database preserves the original currency for this reason.

## What Has Changed

The market has moved from "which model is cheapest per token" to "which model is cheapest per completed task." That is a harder question because output length, retries, cache-hit rate and tool-call count all enter the denominator. The flash tier makes input cheap enough that the expensive parts are now orchestration and output.

The second change is the packaging of discounts. Batch inference, cache reads and volume tiers are no longer exceptions; they are part of the price architecture. A vendor that publishes only a headline price is hiding the part of the contract that determines the actual bill.

## Why It Matters

For a research team, the flash tier makes broad evaluation affordable. For a production team, the flagship tier may still be cheaper per completed task if it needs fewer retries and produces a usable answer on the first pass. The correct comparison is total cost per accepted output, not price per token.

For a procurement team, the currency and contract entity matter as much as the number. A CNY platform price may not be available to an international entity, and a USD list may exclude regional taxes or minimum commitments.

## Scenario analysis

**Scenario A — a 1B-token document pipeline.** A team processes 900M input tokens and 100M output tokens per month. At $0.15/$0.60, the raw token cost is about $135 input + $60 output = $195. At $2.00/$6.00, the same workload is $1,800 + $600 = $2,400. The flash model is not automatically better, but the price gap is large enough that the team should test whether the cheaper model meets the acceptance threshold before defaulting to the flagship.

**Scenario B — an agent that writes code.** A coding agent may consume 20M input tokens and 5M output tokens per month, but the output is judged by accepted patches, not tokens. A $3/$15 model that produces one accepted patch per attempt can be cheaper than a $0.15/$0.60 model that needs five retries and a human review. The unit economics move from token price to accepted-work price.

## Limitations and Uncertainty

The records do not include every discount, negotiated rate, tax or regional surcharge. Some prices are official list prices; some are vendor-reported and may change without a new model release. Historical price changes are recorded only where a source exists; this article does not assume a smooth trend from 2024 to 2026. Cache-hit rates and output lengths are workload-dependent and are not measured here.

## China AI Hub Interpretation

China AI Hub analysis indicates that the $0.15 input floor is now a structural feature of the Chinese market, not a temporary promotion. Once three credible providers occupy that price point, the floor becomes the reference price for commodity input.

China AI Hub analysis indicates that the premium tier will survive only if it sells something the flash tier cannot: reliable long output, stronger reasoning, modalities, enterprise support or a workflow. A premium price with the same output behaviour as a flash model is a brand tax.

China AI Hub analysis indicates that the next price competition will be in cache and batch mechanics, not headline tokens. The buyer who models cache hits and retries will see a different ranking from the buyer who reads the price table.

## Conclusion

Chinese model pricing has become a tiered market with a real commodity floor and a real premium ceiling. The useful comparison is not the lowest token price; it is the cost of a completed, accepted task after output length, cache and retries. Normalize the currency, state the cache assumption, and measure acceptance before choosing the cheap tier or the flagship.

