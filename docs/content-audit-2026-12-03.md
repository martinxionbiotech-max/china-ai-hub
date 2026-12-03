# SinoAIHub — Full Content Audit

Date: 2026-12-03  
Site: https://sinoaihub.com  
Repo: `/root/.openclaw/workspace/repos/china-ai-hub`  
Data repo: `/root/.openclaw/workspace/repos/china-ai-hub-data`

Read-only audit. No content, URL, schema, or data changes were made.

This audit supersedes the September 2026 content audit as a current-state snapshot. The older grading file is retained unchanged.

## 1. Build and inventory

Build exit code: 0

```text
184 HTML pages
181 sitemap URLs
3 noindex utility pages
```

Main content inventory:

| Collection | Files | Body words min / mean / median / max |
|---|---:|---:|
| models | 24 | 246 / 922.5 / 935 / 1,676 |
| companies | 12 | 585 / 753.7 / 768 / 927 |
| agents | 19 | 1,072 / 1,271.7 / 1,231 / 1,658 |
| apis | 6 | 328 / 341.8 / 340 / 358 |
| benchmarks | 5 | 442 / 579.8 / 579 / 725 |
| pricing | 6 | 365 / 417 / 413 / 507 |
| comparisons | 18 | 821 / 1,093.8 / 1,121 / 1,274 |
| guides | 23 | 510 / 941.8 / 913 / 1,254 |
| research | 18 | 0 / 956.3 / 973.5 / 2,165 |
| technologies | 18 | 470 / 538.5 / 530.5 / 649 |
| news | 4 | 100 / 215.5 / 135.5 / 491 |

Total content pages: 153.

## 2. P0 findings

### P0-1 — Six research pages have zero body content

These files contain frontmatter only. Their rendered pages are approximately 100–118 words.

```text
research/chinese-ai-context-windows.md
research/chinese-ai-model-companies-explained.md
research/chinese-ai-model-pricing-changed.md
research/chinese-ai-moe-architectures.md
research/chinese-ai-multimodal-capabilities.md
research/glm-agent-oriented-ai.md
```

Each has `author`, `research_question`, `sources`, `related_entities` and a date, but **no body** after the closing `---`.

This is the most important content-quality failure on the site: the pages look like research entries in listings and sitemaps but carry no article.

### P0-2 — Main/data/sitemap entity counts disagree

`python3 scripts/check-entity-counts.py` exits 1.

```text
Models:
  main files       24
  data records     22
  sitemap          21
  declared         22

Missing in data/declaration:
  kimi-k3.1-pro
  kimi-k3.1-pro-highspeed

Sitemap-excluded canonical variants:
  glm-53-flashx
  kimi-k27-code-highspeed
  minimax-m27-highspeed
```

The first two are a genuine data-mirror gap. The three canonical variants may be intentional exclusions; if so, the checker needs an explicit canonical-variant exclusion instead of reporting them as missing.

Benchmarks are a separate model mismatch:

```text
Main benchmark pages: 5
Data benchmark records: 18
Sitemap: 5
Declared: 18
```

The main site has five aggregate benchmark pages; the data site has eighteen individual benchmark records. Either the main site needs the missing individual pages, or the checker/schema needs to declare the aggregate-vs-record relationship. Right now the four-surface invariant is false.

### P0-3 — Entity relationships have dangling or stale references

`python3 scripts/entity-consistency-audit.py` exits 1.

Observed:

```text
agents/workbuddy.md
  underlying_models uses display names:
  MiniMax-M3, MiniMax-M2.7, Kimi K3, Kimi K2.7 Code, Kimi K2.6, DeepSeek-V4-Pro
  → model id not found

companies/moonshot-ai.md
  missing kimi-k3.1-pro
  missing kimi-k3.1-pro-highspeed

data/companies/tencent.md
  missing agent workbuddy
  missing foundation model hunyuan-hy4-preview

models/hunyuan-hy4-preview.md
  pricing_ref=tencent
  → pricing id not found
```

These are data integrity failures, not style issues. They will produce incorrect relationships, entity hubs and related-content sections.

## 3. P1 findings

### P1-1 — Entity body depth is uneven

The site's strongest editorial collections:

```text
agents          mean 1,272 words
comparisons     mean 1,094 words
guides          mean 942 words
research        mean 956 words (excluding six zero-body files)
```

The thinner entity collections:

```text
apis            328–358 words
pricing         365–507 words
benchmarks      442–725 words
technologies    470–649 words
companies       585–927 words
```

For data-first entity pages this can be acceptable, but the API and pricing pages are close to pure database records. If the site's goal is interpretation, these remain under-developed.

### P1-2 — Thin page scan

Site scan finds 16 pages under 300 rendered words. Most are expected index/utility routes:

```text
/agents
/api
/benchmarks
/companies
/disclosure
/news
```

The six research pages in P0-1 and the short news pages are the actual content findings. News pages at 100–139 words are acceptable as news briefs; zero-body research pages are not.

### P1-3 — News and research are mixed in thin-content counts

The thin-content total should not be read as 16 failing articles:

- 6 are zero-body research P0s.
- 3 are short news briefs (acceptable for the format).
- 7 are index/utility pages.

## 4. Content-quality strengths

### Duplication

Within-collection 4-gram Jaccard maximum:

```text
models       0.254
companies    0.109
agents       0.111
apis         0.056
benchmarks   0.004
pricing      0.009
comparisons  0.237
guides       0.043
research     0.037
technologies 0.061
news         0.058
```

No collection has a ≥0.50 pair. There is no broad template-duplication problem.

### AI mechanical phrases

Zero occurrences in the audited content for:

```text
comprehensive
However
Moreover
Furthermore
It is important to
In conclusion
In summary
high quality / premium quality / best quality
professional manufacturer / leading manufacturer / trusted supplier
```

One `However` appears in the technology collection; it is not systemic.

### Sources and authorship

```text
Content pages with no sources: 0
Editorial collections with no author: 0
```

Entity collections do not use `author` by design; their evidence is `source`, `last_verified` and `verification_status`.

### SEO shell

```text
Title >60: 0
Description >160: 0
Missing canonical: 0
H1 != 1: 0
Broken links: 0
Orphan pages: 0
JSON-LD parse errors: 0
```

Schema inventory:

```text
Organization: 197
WebSite: 184
BreadcrumbList: 137
FAQPage: 72
Article: 43
SoftwareApplication: 43
Dataset: 19
TechArticle: 18
OfferCatalog: 6
APIReference: 6
HowTo: 1
```

## 5. Data-site consistency assessment

Current state is not clean:

```text
check-entity-counts.py: FAIL
entity-consistency-audit.py: FAIL
```

The failures are concentrated in:

1. Kimi K3.1 Pro / Highspeed mirroring.
2. Benchmark aggregate-vs-record model.
3. WorkBuddy underlying model IDs.
4. Tencent relationships.
5. Hunyuan pricing reference.

No broad content corruption was found; these are structural consistency defects.

## 6. Priority matrix

### P0

1. Write the six missing research bodies. They need real Research sections, not frontmatter alone.
2. Mirror `kimi-k3.1-pro` and `kimi-k3.1-pro-highspeed` into the data site and declaration surfaces.
3. Resolve the benchmark 5-vs-18 model: add individual pages or explicitly declare aggregate pages.
4. Fix WorkBuddy model IDs, Moonshot relationship fields, Tencent data relationships and Hunyuan pricing reference.

### P1

1. Deepen API and pricing pages from database records into interpretive pages.
2. Decide whether canonical variants should be excluded from the count checker or represented differently.
3. Add explicit source/history notes for the newest Kimi models.

### P2

1. Keep news briefs short; do not pad them.
2. Add a final sitewide content audit after the P0 fixes.
3. Re-run the four-surface checker and entity consistency checker after every batch.

## 7. Verdict

SinoAIHub is **not a generic SEO content site**. It has:

```text
strong source discipline
low duplication
zero mechanical-phrase density
high analytical-opinion coverage
clean SEO shell
```

But it currently has two real content-integrity problems:

```text
1. Six research pages with no article body
2. Entity/data graph drift across the main and data sites
```

The correct next action is not more publishing. It is:

```text
fill the six research bodies
→ repair the Kimi/data mirror
→ resolve the benchmark model
→ fix the four relationship defects
→ re-run both integrity scripts
```

Until those are resolved, the site's visible research library and its structured entity graph are not in a publish-complete state.
