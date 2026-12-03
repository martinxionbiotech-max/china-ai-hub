---
title: "Multimodal Chinese Models: Vision, Video, Computer Use"
author: "SinoAI Hub Research Team"
description: "Multimodal capability across Chinese models in 2026: vision, video and computer use, with the benchmark evidence and the gaps vendors do not advertise."
published_date: "2026-09-22"
updated_date: "2026-09-22"
research_question: "Which Chinese frontier models actually support vision, video and computer-use in 2026, and how does multimodal capability distribute across price tiers and vendors?"
related_entities:
  - deepseek-v4-1-flash
  - deepseek-v4-pro
  - doubao-seed-2-1-pro
  - glm-5.3
  - glm-5.3-flash
  - kimi-k3
  - minimax-m3
  - qwen3.8-max
  - qwen3.8-flash
author_view: true
image: "/images/ai/models-glm-5.3-flash.webp"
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
  - source_name: "Volcengine Ark — Seed 2.1 model docs"
    source_url: "https://docs.volcengine.com/docs/ark/seed-2-1-pro"
    source_type: official
    last_verified: "2026-09-20"
    confidence: high
---

This article draws on the China AI Hub model database — 24 records across seven vendors, audited 2026-12-03 — and the sources listed at the end.

## Executive Summary

China's multimodal market in late 2026 has a specific mismatch: capability is abundant, evidence is not. The database records 24 model entries; 12 list image input, five list video, four list computer use, and none list audio. The cheapest tier now carries the widest stack. DeepSeek-V4.1-Flash and GLM-5.3-Flash both list vision at $0.15 per million input tokens, and GLM-5.3-Flash adds video and computer use at that price, while their flagships — DeepSeek-V4-Pro and GLM-5.3 — are text-only.

The procurement question changes: not which model is most capable, but which documents the modality at the tier and region you can use. The harder question is reliability. Every multimodal benchmark row in the multimodal record is vendor-reported, and preprocessing choices dominate the scores. Confusing the two leads buyers to overpay for flags and under-budget validation.

## What We Know

"Multimodal" here covers four input capabilities — image, video, computer use and audio — and they are not interchangeable. A model that reads a chart cannot necessarily operate a browser, and one that accepts video frames cannot necessarily track events across a 40-minute recording. The database records each as a separate boolean. A flag says an input type is accepted, not how well it works.

Official pages confirm the flags. Z.ai lists GLM-5.3-Flash input as video, image, text and file, with a 1M-token context and 128K output. QwenCloud lists Qwen3.8-Max input as image, text and video, with a 991K maximum input and 128K output; Qwen3.8-Flash lists the same modalities at 991,808 input and 131,072 output. Volcengine's Ark model list describes Doubao Seed 2.1 Pro (260915) as supporting multimodal understanding and GUI task handling, with a 1,024K context and 256K maximum answer. Kimi K3's README describes native vision and video in a 2.8T-parameter MoE with 104B activated and a 1,048,576-token context.

Benchmark evidence is far thinner. The site's [multimodal benchmark record](/benchmarks/multimodal-benchmarks/) holds four rows, all Moonshot: Kimi K3 at MMMU-Pro 81.6 (83.4 with tools) and Video-MME 90.0 with subtitles, and Kimi K2.5 at 78.5 and 87.4. No other tracked model publishes a multimodal score there. MMMU-Pro has roughly 3,460 questions; Video-MME has 900 videos across short, medium and long durations. Four rows from one vendor are not a market-wide reliability picture.

The distinction is availability versus reliability. Availability is a documented input type plus an endpoint that accepts it. Reliability is the probability of a correct output on a defined task, at a defined resolution, with a defined retry and review budget. The database records the first; the second, barely. The [multimodal AI technology page](/technology/multimodal-ai/) calls this coverage, not quality; the [multimodal model selection guide](/guides/multimodal-model-selection/) turns it into a selection procedure.

## What the Data Shows

Ten data points frame the market. Counts are from the 24-record collection (audited 2026-12-03); prices are per million tokens.

1. **Modality coverage.** 12 of 24 records list vision (50%), five list video (21%), four list computer use (17%), none list audio (0%).
2. **Vision by vendor.** Moonshot 4, ByteDance 3, Alibaba 2, DeepSeek 1, Zhipu 1, MiniMax 1.
3. **Video set.** GLM-5.3-Flash, Kimi K3, MiniMax-M3, Qwen3.8-Flash, Qwen3.8-Max. Qwen is the only vendor with video at both flagship and flash tiers.
4. **Computer-use set.** Doubao Seed 2.1 Pro, Turbo and Evolving, plus GLM-5.3-Flash. Every computer-use record also lists vision — GUI control needs a perception layer.
5. **Vision price floor.** $0.15 input on [DeepSeek-V4.1-Flash](/models/deepseek-v4-1-flash/), GLM-5.3-Flash and Qwen3.8-Flash (Singapore). Qwen3.8-Flash in Beijing is $0.113 input / $0.382 output.
6. **Flagship premium.** Qwen3.8-Max lists $2.00 input, 13.3x the floor; GLM-5.3 $1.40, 9.3x; Kimi K3 $3.00, 20x. Video is available at the floor (GLM-5.3-Flash) and at flagship prices (Qwen3.8-Max, Kimi K3).
7. **Cache spread.** A hit costs $0.003 on V4.1-Flash (2% of its $0.15 miss), $0.03 on GLM-5.3-Flash (20%), and $0.25 implicit on Qwen3.8-Max (12.5%). Repeated visual context is cheap only when the prefix is stable.
8. **Context and output.** Qwen3.8-Max 991K/128K; Qwen3.8-Flash 991,808/131,072; GLM-5.3-Flash 1M/128K; Doubao Seed 2.1 Pro 1,024K/256K; Kimi K3 1,048,576/1,048,576; MiniMax-M3 1M with at least 512K guaranteed usable and a price step at 512K input.
9. **Maximum-output bill.** At Kimi K3's $15 output price, a full 1,048,576-token response lists at about $15.73 in output tokens alone, before input. The ceiling is a capability, not a budget target.
10. **Pipeline pricing.** DeepSeek sells OCR and file parsing at $0.225 per 1,000 pages, speech-to-text at $0.116 per audio hour, and text-to-speech at $0.45 per 10,000 characters. Document and audio handling can be bought outside the chat model.

The distribution follows product strategy, not technical maturity. ByteDance's three computer-use flags are a platform feature: Ark advertises GUI task handling across the Seed 2.1 family, served from cn-beijing in CNY. Zhipu puts the full perception stack into a flash model and keeps the text flagship clean. Moonshot spreads vision across K3 and K3.1 records. Alibaba puts video on both tiers and prices by region. DeepSeek puts vision only on the flash model and sells OCR, ASR and TTS separately. Each portfolio is a different theory of where perception belongs.

The flag map also undercounts. Kimi K3's vendor README publishes OSWorld-Verified 84.8 and OSWorld 2.0 58.3 — GUI benchmarks — yet the record carries no computer_use flag. DeepSeek-V4.1-Flash has no computer_use flag but posts AutomationBench 54.8, higher than GLM-5.3-Flash's 48.8, which does carry the flag. Both scores are vendor-reported and neither is independent. Flags describe product declarations; benchmark rows describe vendor-selected tasks. They do not line up.

## What Has Changed

First, multimodality moved from specialist vision-language models into general models. The earlier pattern — a vision encoder bolted to a language model — gave way to general models listing image, video and GUI input as standard.

Second, the capability moved down the price stack. DeepSeek's first vision API model arrived in the flash tier: V4.1-Flash, released 2026-09-10, lists vision at $0.15 while V4-Pro supports none. Zhipu followed the same path in one generation: GLM-5.3 (2026-08-18) is text-only, GLM-5.3-Flash (2026-08-26) lists vision, video and computer use. The assumption that the flagship carries every modality is false at two of seven vendors, in the same direction both times.

Third, video remains scarce and audio is absent. Five of 24 records list video; zero list audio. The answer to audio is a pipeline, not a model: DeepSeek meters ASR, TTS and OCR separately. "Multimodal model" in China still usually means vision and sometimes video, not a unified omni-modal interface.

Serving details have moved too. Doubao Seed 2.1 Pro's 260915 version carries 1,024K context; the 260628 version is listed at 256K. Qwen3.8-Flash prices differ by region ($0.113 Beijing, $0.15 Singapore) and batch inference is supported in Beijing but not the other listed regions. DeepSeek's pricing page now lists a V4.1-Flash-1017 build with 384K maximum output, while the model record carries 393,216. These details decide whether a workflow is deployable in a jurisdiction.

What has not changed is disclosure. Multimodal rows remain vendor-reported, and the [computer use](/technology/computer-use/) page records no independent, shared-benchmark evaluation of GUI success rates. The instruments improved — MMMU-Pro closes the text-only shortcut that weakened MMMU — but reporting norms have not caught up.

## Why It Matters

For buyers, the price spread now exceeds any verifiable capability gap. Vision at the floor costs $0.15 input; the flagship tier costs $1.40 to $3.00. That is a 9x to 20x multiplier for text reasoning, not perception. A team buying a flagship to read invoices pays for reasoning it may not need and still has no field-level accuracy number. Buy the cheapest model that documents the modality, then spend the difference on a test set and human review.

For architects, multimodal is the perception layer of an agent. A GUI agent needs vision to see the screen, tool calling to act, and structured output to report state. All four computer-use flags sit on models that also list vision; the dependency is structural. A text-only model cannot close that loop, however strong its reasoning scores.

For risk owners, modality is inseparable from jurisdiction and currency. Doubao Seed 2.1 Pro is cn-beijing only and priced in CNY. Qwen3.8-Max and Qwen3.8-Flash list six regions, including Singapore, Frankfurt, Tokyo and Virginia. GLM-5.3-Flash lists international and China service. A model that cannot be served where the data must stay is not a candidate. Open weights change the calculus — GLM-5.3-Flash is Apache-2.0 per repo metadata — but add a 320B/18B serving burden.

## Scenario analysis

Two workflows show how the gap plays out: one high-volume and asynchronous, one interactive and stateful.

**Scenario 1: claims-document intake.** An insurer processes 1,000 scanned claim forms a month, mixing print, handwriting, checkboxes and poor scans. The output is a JSON record per claim with a confidence score and an exception queue. Candidates are [GLM-5.3-Flash](/models/glm-53-flash/) (vision, 1M context, $0.15/$0.50, open weights) and [Qwen3.8-Flash](/models/qwen38-flash/) (vision and video, 991,808 input, $0.15/$0.47 Singapore, $0.113/$0.382 Beijing). Both document image input; neither publishes field-level accuracy on insurance forms.

Assume 1,000 input tokens per page and 200 output tokens per record — an assumption, not a vendor figure. A thousand pages consume 1M input tokens ($0.15 at the floor) and 200K output tokens (about $0.09 at $0.47 per million), roughly $0.24 before retries, OCR fallback and review. The binding cost is the reviewer, not the model. The engineering priority is preprocessing and confidence calibration: deskew, crop, route low-confidence records to OCR or a human, and log field-level mismatches. Test on 100 documents from the insurer's archive, scored on exact match. MMMU-Pro's academic questions do not predict a handwritten date or checkbox grid, and the [benchmark methodology research](/research/benchmark-methodology-divergence/) explains why harness differences defeat cross-vendor comparison.

**Scenario 2: browser-based back-office agent.** A finance team reconciles supplier invoices through a portal with no API. The agent logs in, navigates 20–40 screens, reads totals, fills forms, downloads receipts and escalates mismatches. Candidates are [Doubao Seed 2.1 Pro](/models/doubao-seed-2-1-pro/) (GUI handling, computer use, 1,024K context, ¥6/¥30, cn-beijing) and GLM-5.3-Flash (BUA/CUA, computer use, 1M context, $0.15/$0.50, international and China service). [Kimi K3](/models/kimi-k3/) publishes OSWorld scores but carries no computer-use flag or documented GUI product surface, so it should not be shortlisted on benchmark numbers alone.

Retries, not tokens, dominate the economics. At roughly 1,000–2,000 input tokens per screenshot, 30 steps consume 30K–60K tokens — cents at the floor. But per-step reliability compounds: at 95% per-step success, 30 steps yield about 21% end-to-end success (0.95^30); at 99%, about 74% (0.99^30). Those are arithmetic illustrations, not measurements. They explain why a GUI agent needs checkpointing, idempotent actions and human escalation: the failure mode is a half-completed workflow that must be unwound. Doubao's China-only, CNY service suits a domestic team but forecloses overseas deployment. GLM-5.3-Flash's international availability and downloadable weights help with residency reviews but require GPU capacity for a 320B/18B model. Neither vendor publishes success rates on this portal, and no independent shared-benchmark evaluation exists in the database. Run a supervised pilot with a measured task-success rate.

| Capability | Documented | Independent reliability evidence | Still unproven |
|---|---|---|---|
| Image and document understanding | 12 of 24 records; GLM-5.3-Flash, Qwen3.8-Flash, V4.1-Flash at $0.15 input | None; MMMU-Pro rows vendor-reported, Moonshot only | Field-level accuracy on forms, handwriting, poor scans |
| Video understanding | Five records; Kimi K3 Video-MME 90.0 with subtitles | None; vendor-reported | Long-duration, no-subtitle performance; frame-sampling effects |
| GUI and computer use | Four flags; K3 and DeepSeek post vendor OSWorld/AutomationBench scores | No independent shared-benchmark evaluation | Multi-app recovery, error compounding, auditability |
| Audio input | Zero flags; DeepSeek sells ASR/TTS separately | None | Unified audio reasoning; diarization, noisy channels |
| Structured output at scale | Doubao, GLM, Qwen document JSON/schema output | No published schema-compliance or malformed-output rates | Retry cost and validation burden at volume |
| Long-context multimodal | 1M context on several; MiniMax guarantees ≥512K usable | No independent visual needle-in-a-haystack results | Retrieval accuracy over images and video at depth |

## Limitations and Uncertainty

The central limitation is evidence, not capability. No independent multimodal benchmark evidence is recorded. MMMU-Pro and Video-MME rows are vendor-reported, and the only third-party-adjacent number — an Artificial Analysis index cited by Zhipu for GLM-5.3-Flash — is an aggregate intelligence score, not a multimodal accuracy measurement.

The benchmarks are system-level tests with undisclosed preprocessing. Resolution, frame sampling, subtitles and OCR tooling can change scores more than model differences do. MMMU-Pro embeds questions in screenshots but does not standardize resolution or tool access. Video-MME's overall score hides a duration curve: short clips flatter a model that degrades on long recordings.

Flag absence is not capability absence. Kimi K3 publishes OSWorld scores without a computer-use flag, and agent products can deliver screen control with a text model plus external tooling. Conversely, a flag is not a product: a model can accept images without the vendor offering a document pipeline, confidence calibration or review workflow.

Several conflicts remain unresolved as of 2026-12-03. Kimi K3's architecture table says "Text, Image" while its README prose also describes video. DeepSeek's pricing page lists V4.1-Flash-1017 with 384K maximum output; the model record carries 393,216. Qwen3.8-Flash's official page supports batch inference in Beijing but not other regions; the record says batch is unsupported. Volcengine's Seed 2.1 deep link returned 404, so facts were verified against the Ark model list. Each warrants re-verification before production.

No latency, error rate, SLA or per-image token price is recorded for any multimodal model. Those are the numbers a production owner needs, and they are not public. The market publishes capability faster than operational evidence.

## China AI Hub Interpretation

China AI Hub analysis indicates that the multimodal race has shifted from capability acquisition to capability distribution: flagships no longer hold the modality monopoly, and the $0.15 flash tier is where vision, video and computer use now ship. Price is therefore a poor proxy for multimodal capability.

China AI Hub analysis indicates that the flagship/vision inversion at DeepSeek and Zhipu is a structural choice, not a packaging accident. Reasoning-specialized flagships shed modality to protect text performance and price, while newer cheap models inherit the full perception stack. If that holds, the next multimodal capability will appear first in a flash or mid-tier model, not at the top of the line.

China AI Hub analysis indicates that the binding constraint on enterprise adoption is reliability evidence, not model access. The database records availability flags and vendor-reported scores; it does not record field-level accuracy, task-success rates or failure taxonomies. Until it does, the credible strategy is a small owned evaluation set and a staged rollout, not a benchmark-ranked shortlist.

China AI Hub analysis indicates that computer use should be evaluated as a platform commitment rather than a model feature. The flag bundles a model, a serving region, a pricing currency and a tool-orchestration stack. Doubao's cn-beijing-only service and GLM-5.3-Flash's international, open-weight option are not interchangeable even though both list computer use.

China AI Hub analysis indicates that audio input is the clearest remaining gap. Zero records list it, and the vendors' answer is a pipeline of separate ASR, TTS and OCR APIs. That is reasonable engineering, but the omni-modal label should be treated as a roadmap claim until a model accepts audio natively and publishes accuracy on a named benchmark.

## Conclusion

The 2026 Chinese multimodal market is broad, cheap and under-measured. Twelve of 24 records accept images, five accept video, four declare computer use, and the cheapest tier carries the widest stack. The flagship/vision inversion is the signal: perception has become a volume feature, not a premium one. But four vendor-reported benchmark rows, no independent GUI evaluation and no field-level accuracy data cannot certify a production workflow.

Three checks follow. Verify the modality per record, not per tier; the flagship may be text-only. Test on your own documents, screenshots or video; a 100-item sample beats a leaderboard. Treat computer use and audio as platform decisions, with region, currency and pipeline components in the comparison. Availability is easy to find. Reliability is the work.

## Sources

- [DeepSeek API docs — Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing)
- [DeepSeek API Change Log](https://api-docs.deepseek.com/updates)
- [Z.ai docs — GLM-5.3-Flash model page](https://docs.z.ai/guides/vlm/glm-5.3-flash)
- [Z.ai docs — GLM-5.3 model page](https://docs.z.ai/guides/llm/glm-5.3)
- [Kimi API Platform — quickstart](https://platform.kimi.ai/docs/get-your-api-key.md)
- [Kimi K3 GitHub README](https://github.com/MoonshotAI/Kimi-K3)
- [QwenCloud — Qwen3.8-Max-0902 model page](https://www.qwencloud.com/models/qwen3.8-max-0902)
- [Alibaba Cloud Model Studio — Qwen3.8-Flash](https://www.alibabacloud.com/help/en/model-studio/qwen3-8-flash)
- [Volcengine Ark — model list](https://docs.volcengine.com/docs/ark/model-list?lang=zh)

*Labels used above: **Official fact** (capability flags, context limits and list prices from vendor pages), **Vendor-reported claim** (benchmark scores published by vendors), and **China AI Hub analysis** (our synthesis, always introduced as such). No independent multimodal benchmark evidence is currently recorded in this collection.*
