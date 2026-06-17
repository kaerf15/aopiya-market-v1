---
name: apify-ultimate-scraper
description: Universal AI-powered web scraper for any platform. Scrape data from Instagram, Facebook, TikTok, YouTube, LinkedIn, X/Twitter, Google Maps, Google Search, Google Trends, Reddit, Airbnb, Yelp, and 15+ more platforms. Use for lead generation, brand monitoring, competitor analysis, influencer discovery, trend research, content analytics, audience analysis, review analysis, SEO intelligence, recruitment, or any data extraction task.
---

# Universal web scraper

AI-driven data extraction from ~100 Actors across 15+ platforms via the Apify CLI.

## 本仓库集成规则

在本仓库中，本 skill 是 `customer-orchestrator/references/tool-strategy.md` 下的 **「社媒与平台触点」优先的强抓取层**，不是独立业务阶段。

### Apify 在本仓库里**主要干什么**

- **主战场（社媒 / 开放平台）**：对 **Instagram、Facebook、TikTok、YouTube、LinkedIn、X/Twitter、Reddit** 等平台上的**官方或候选账号**，抓取结构化数据：档案字段、发帖与样本评论、caption/hashtag/提及、**bio / Linktree 类型外链**，以及可选的互动与认证类 proxy；从中析出**联系人/联系方式线索**与**链路**（须经交叉验证后方可写入 `facts.contact_info` 等高置信字段，见 `.agents/skills/customer-profiling/SKILL.md`）。
- **辅战场**：**Google Maps、电商公开页、评论站**等可用的 Apify Actor，用于平台侧线索与本仓库 KPI 定义的「平台化抓取」——**不改变「客户信息首先从社媒/平台触点用 Apify 补」的总体约定**（细则见 **`customer-orchestrator/references/tool-strategy.md`** 中 **`## Apify（工具能力说明）`** 与 **`## Apify 成本闸门`**）。
- **不当作主线**：把整批 **`facts.website` 官网列表**投喂 **通用「网站通讯录/爬虫」Actor**、并把其当作本仓库语境下 「Apify 主客户信息来源」——**与总则冲突**（官网触点用精读 / Firecrawl / 浏览器链路解决）。

### 执行与发问（对齐 `AGENTS.md`）

- 用户在会话中已说明**批量范围或补证种类**（如「本批 N 户全做某种社媒抓取」），且 **`APIFY_TOKEN` 就绪**、计费在可预见范围内——Agent **应对清单内目标客户直接执行同一种合适的社媒 Actor 编排**，不必为「要不要全跑」「下一步做什么」做空洞追问；未完成部分写入 JSON 缺口与 manifest。
- **仍须停机请示**的情形：**高风险 PPE**/预算不可预见、未配置 `APIFY_TOKEN`、或必须由用户完成的登录/CAPTCHA，以及其它 **`AGENTS.md` 规定的硬性阻塞**。**不得**在正常可执行情形下用泛泛的「你希望下一步怎样做」代替落盘交付。

### 必须遵守

1. **阶段边界**：只能服务 `customer-discovery` 和 `customer-profiling` 的证据获取；`customer-judgment` 默认不主动抓取，如事实不足，应由 orchestrator 回退到上游阶段。
2. **证据权重**：Apify 输出只是可回溯线索。平台官网、官方账号、官方商户页可作为较高权重来源；平台搜索结果、目录站、聚合页、评论抽取默认不得直接写成高置信确认事实。
3. **留痕要求**：每次使用前后必须写入对应批次/客户的 `customer_progress.md`，至少记录 Actor、关键词/输入、Run ID、Dataset ID、结果数量、有效线索、失败原因或噪音类型。
4. **正式产物**：抓取结果必须归位到 discovery/profiling 的正式 JSON 字段、`pending_verification`、`conflicts` 或 `gaps`；不得用 Dataset、CSV 或聊天摘要替代阶段 JSON。
5. **成本与配额**：运行 PPE、付费或大规模 Actor 前，先读 `references/gotchas.md` 并限制结果量；成本/配额不可控时，记录原因并改用其他工具层。
6. **预算闸门**：默认先用免费寻源工具确认账号、主页、帖子或平台 URL；Apify 只在社媒/平台数据对候选发现、画像补证、联系方式链路、市场热度或报告结论有明确增益时启用。
7. **小样本与安全扩展**：新 Actor、新平台、新关键词**首次试用**应保持小样本；在用户已明示批量授权或已为固定 Actor 付费路径的情况下，可对**已由寻源锚定的账号/URL** 扩大至全批客户。**不得**仅凭「先试 1～3 家」推脱已授权的全批任务。
8. **授权与冲突处理**：计费模型不清、单次 Run 可能造成不可预估扣费或违反平台条款的大规模抓取——必须先停止并向用户索要明确授权后再续跑。本 skill 若与 **`AGENTS.md`**、`customer-orchestrator` 或其 `references` 冲突，以 **`AGENTS.md` 为最高优先级。

**Rules for every `apify` command:**
1. Pass `--json` for machine-readable output (stable across CLI versions).
2. Pass `--user-agent apify-agent-skills/apify-ultimate-scraper` for telemetry attribution.
3. Redirect stderr with `2>/dev/null` (stderr contains progress messages that break JSON parsers).

## Prerequisites

- Apify CLI v1.5.0+ (`npm install -g apify-cli`)
- Authenticated session (see below)

## Authentication

If a CLI command fails with an auth error, authenticate using one of these methods:

1. **OAuth (interactive):** `apify login` (opens browser)
2. **Environment variable:** `export APIFY_TOKEN=your_token_here`
3. **From .env file:** `source .env` (if the file contains `APIFY_TOKEN=...`)

Generate token: https://console.apify.com/settings/integrations

## Workflow

### Step 1: Understand goal and select Actor

Identify the target platform and use case. Read `references/actor-index.md` to find the right Actor.

If the task involves a multi-step pipeline, also read the matching workflow guide:

| Task involves... | Read |
|-----------------|------|
| leads, contacts, emails, B2B | `references/workflows/lead-generation.md` |
| competitor, ads, pricing | `references/workflows/competitive-intel.md` |
| influencer, creator | `references/workflows/influencer-vetting.md` |
| brand, mentions, sentiment | `references/workflows/brand-monitoring.md` |
| reviews, ratings, reputation | `references/workflows/review-analysis.md` |
| SEO, SERP, crawl, content, RAG | `references/workflows/content-and-seo.md` |
| analytics, engagement, performance | `references/workflows/social-media-analytics.md` |
| trends, keywords, hashtags | `references/workflows/trend-research.md` |
| jobs, recruiting, candidates | `references/workflows/job-market-and-recruitment.md` |
| real estate, listings, hotels | `references/workflows/real-estate-and-hospitality.md` |
| price monitoring, e-commerce, products | `references/workflows/ecommerce-price-monitoring.md` |
| contact enrichment, email extraction | `references/workflows/contact-enrichment.md` |
| knowledge base, RAG, LLM data feed | `references/workflows/knowledge-base-and-rag.md` |
| company research, due diligence | `references/workflows/company-research.md` |

If no Actor matches in the index, search dynamically:

    apify actors search "KEYWORDS" --user-agent apify-agent-skills/apify-ultimate-scraper --json --limit 10 2>/dev/null

From results: `items[].username`/`items[].name` (Actor ID), `items[].title`, `items[].stats.totalUsers30Days`, `items[].currentPricingInfo.pricingModel`.

### Step 2: Fetch Actor schema and check gotchas

Fetch the input schema dynamically:

    apify actors info "ACTOR_ID" --user-agent apify-agent-skills/apify-ultimate-scraper --input --json 2>/dev/null

Also read `references/gotchas.md` to check for common pitfalls for the selected Actor.

For Actor documentation: `apify actors info "ACTOR_ID" --user-agent apify-agent-skills/apify-ultimate-scraper --readme`

### Step 3: Configure and run

**Skip user preferences** for simple lookups (e.g., "Nike's follower count"). Go straight to running with quick answer mode.

For larger tasks, confirm output format (quick answer / CSV / JSON) and result count.

For this repository, prefer a small sample when **first** using a new Actor/platform/keyword combo. If the user has **already** stated batch scope or Apify authorization for the full list (see `AGENTS.md`「一步到位」), run the full anchored list without asking for redundant confirmation.

**Standard run (blocking):**

    apify actors call "ACTOR_ID" -i 'JSON_INPUT' --user-agent apify-agent-skills/apify-ultimate-scraper --json 2>/dev/null

From output: `.id` (run ID), `.status`, `.defaultDatasetId`, `.stats.durationMillis`

**Fetch results:**

    apify datasets get-items DATASET_ID --user-agent apify-agent-skills/apify-ultimate-scraper --format json

For CSV: `apify datasets get-items DATASET_ID --user-agent apify-agent-skills/apify-ultimate-scraper --format csv`

**Quick answer mode:** Fetch results as JSON, pick top 5, present formatted in chat.

**Save to file:** Fetch results, use Write tool to save as `YYYY-MM-DD_descriptive-name.csv` or `.json`.

**Large/long-running scrapes:**

    apify actors start "ACTOR_ID" -i 'JSON_INPUT' --user-agent apify-agent-skills/apify-ultimate-scraper --json 2>/dev/null

Poll: `apify runs info RUN_ID --user-agent apify-agent-skills/apify-ultimate-scraper --json 2>/dev/null` (check `.status` for `SUCCEEDED`).

### Step 4: Deliver results

Report: result count, file location (if saved), key data fields, and links:
- Dataset: `https://console.apify.com/storage/datasets/DATASET_ID`
- Run: `https://console.apify.com/actors/runs/RUN_ID`

For this repository, also update `customer_progress.md` before using the results in downstream JSON. Include:
- Actor ID and input summary
- Run/Dataset links or IDs
- `maxResults` / `limit`
- pricing model / PPE risk if known
- why Apify was worth the cost
- whether further paid scraping needs authorization
- Which fields were usable and where they were placed
- Which outputs stayed low-confidence or pending verification

For multi-step workflows: suggest the next pipeline step from the workflow guide.

## Troubleshooting

Common errors and pitfalls are documented in `references/gotchas.md`. Read it before running PPE (pay-per-event) Actors.
