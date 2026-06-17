# Tool Strategy

跨阶段工具策略的**唯一协议源**。discovery / profiling 按此文；**judgment 不主动外搜**（仅 orchestrator 决定回退上游时再补证）。

回答：**何时升级、降级、留痕**。不规定固定搜索路径；阶段 skill 可按市场/语种/平台自排。

## 第一性原理与业务对齐

| 原理 | 含义 | 对工具 |
|------|------|--------|
| 可复核 | 正式 JSON 能还原来源与档位 | 优先稳定 URL/Dataset；不可回溯摘要不当事实账（**`evidence-policy.md`**） |
| 可移交 | 下游不靠会话记忆 | 批量：**JSON + manifest + progress**；Apify 切换须进过程账 |
| 边际信息价值 | 多一轮/多一工具须能实质改排序、主体、触点、层级或风险 | 「已 N 轮」不是停机理由 |
| 诚实缺口 | 无证据不编造 | 空键、gaps、`pending_verification` 优于像真占位 |
| 可先收口 | 公开侧到边际且 gaps 落位可停检索 | judgment/Excel **负责人定** |

**硬约束摘要**：正式 JSON 是唯一事实账；表与报告仅派生（**`AGENTS.md`**）。海外碎片化 → 第 1 层 **`WebSearch` ∥ Tavily`** 作召回对冲（非为并行而并行）。证据档位真实存在 → **官网精读链**与 **Apify 擅开放平台** 并列：前者定高置信从哪读，**后者**定哪些 URL 值得 Actor 规模化。成本/授权 → 在不破坏可复核前提下控费。

**工具一句话**：饱和双轨 → 给可证 URL；Fetch/Jina/Firecrawl → 读正文与站点结构；Apify → 已锁定账号/URL 时批量结构化；`agent-browser` → 交互/动筛门槛。

**常见误判**：Apify 擅社媒 ≠ 官网不重要（官网常更高档）；不必形式主义双轨；上一层失败要先问边际再堆下一工具。

**边际操作**：每轮升级前自问能否改 **排序/主体 URL/触点/风险**。不能则落盘缺口或收手。同 URL 精读+结构化已闭环则少堆同源 Actor；触点瓶颈在采购人时优先可追踪首触再在有 URL 时补 Jina/Apify；批量按 manifest/`blocking_issue` 分配精力。连续两轮四维无新增可读证据 → **progress** 一两句说明为何停/降级。

**与 `ljg-*` 等**：默认只约束本仓库 customer-* 链路；若任务合体且事实写入阶段 JSON 或作采购依据，仍以 **本文 + `AGENTS.md` + `evidence-policy.md`** 为准。

## 工具分层

「先广后深、先公开后平台、先简单后交互」。层内可并行，层间常有序。

### 1. 饱和寻源 / 速读

| 动作 | 说明 |
|------|------|
| 双轨 | **`WebSearch`** 与 **`Tavily`（MCP）** 同级；成本与延迟允许时**同轮并行** |
| 单调结果 | 一端差不代表跳过另一端 |
| 已知 URL | **`WebFetch`**；截断再上第 2 层 |

可只跑一端或串行：工具不可用、用户限流、或明确只读固定 URL。

**LinkedIn 公司页**：以已落账的 `entity_resolution.legal_name` / `meta.customer_name` / `facts.website` / 国别城市为扣。优先 **`WebSearch` ∥ `Tavily`**（如 `site:linkedin.com/company` + 法人或品牌，或官网主域）；并行官网精读页脚/About 是否已有公司链。**高信写入前**与已知主体交叉；冲突 → `conflicts`/`pending_verification`。无合适页勿硬编；可 `gaps`。多候选时可在用户授权与中～高成本闸门下试 Store 公司搜索 Actor，产出作**候选/低信**。

### 2. 深度精读

| 场景 | 工具 |
|------|------|
| 单页截断、需读全 | **Jina** |
| 多页/站点结构 | **Firecrawl** |

### 3. 社媒与平台（Apify）

须在**已能指到账号或 URL** 之后。细则 **`## Apify`**、**`## Apify 成本闸门`**。登录墙/不匹配则第 4 层或回 1～2 层。

公开触点主干汇报顺序：**`Lk`→`FB`→`INS`→`TK`→`WA`**（常见 `wa.me`、`api.whatsapp.com`、`+62…` 明示）→ 按需 YouTube、X、Reddit 等；同轮多 URL 可并行。落账仍按 **`evidence-policy.md`**；**勿**把岗位/简介当采购授权已证实。

### 4. 复杂交互

点击、翻页、验证码、登录、地区、动载且 1～3 不足 → **`agent-browser`**。

---

## Apify（工具能力说明）

引用 **`apify-ultimate-scraper`** 时以本节为能力与边界说明（与 orchestrator quickstart、`AGENTS.md` 一致）。

**官网（自有域）**：主体对齐后的 **`facts.website`** 通常属最高优先级信源之一。**路径**：`WebFetch` → `Jina`/`Firecrawl` → 必要时 `agent-browser`。与「上不上 Apify」**正交**：官面事实先精读落定，再用社媒交叉或补缺。

**开放平台（Actor 形态优势）**：主干顺序 **`Lk`→`FB`→`INS`→`TK`→`WA`** → 按需 YouTube/X/Reddit；同轮多 URL 可并行。常取：档案、帖、评论样本、bio/Link-in-bio、互动 proxy；WA 以可回溯 URL 或同框号码为准。**用途**：补触点、内容声量、规模 proxy；**规模 proxy 单独≠采购决策已证实**。

**地图/电商/评论面**：有 URL/账号入力时可用对应 Actor；目录/聚合**降置信**。不推荐把整批官网丢进「仅扫邮箱」类 Actor 当主任务；若用站内联系页 Actor，**次要补线**，不替代 Fetch/Jina/Firecrawl/browser 主链。

### 调用顺序与编排

1. **首轮默认不直接 Apify**：先第 1 层 + 对 **`facts.website`** 跑齐 **Fetch→Jina/Firecrawl→（必要时）browser**；并行收 **`Lk`** 及 FB/INS/TK/店铺/`WA` URL。**勿**在未精读官网（或已记 `publicly_unavailable`）前仅以社媒宣称「公开侧已穷尽」。
2. 多户头待抓：按 **`Lk→FB→INS→TK→WA`** 排 Actor 与 **progress** 顺序；某台无 URL/not_found/封锁则记缺口顺延。
3. **输入**：优先账号级/URL 级；避免无账号时对全平台关键词扫荡（discover 下 orchestrator 明示的探索除外）。
4. **Facebook 页联系信息** Actor `apify/facebook-page-contact-information`：合法输入 **`pages`**（URL 或 vanity 数组），可选 **`language`**。`startUrls`/`urls` 等不符 schema → `INVALID INPUT`。以 Store 官方 input-schema 为准。
5. **LinkedIn**：Store 无 `apify/` 官方 Lk Actor，多为 community、PPE、易空/风控——见 **`apify-ultimate-scraper/references/gotchas.md`**、**`actor-index.md` § LinkedIn**；跑前核对 input-schema。流程：按 §1 找公司页 → 授权下可公司搜索类 Actor 产候选 → **`harvestapi/linkedin-company`** 等读结构化字段；与 **`facts.website`** 交叉。个人主页仅在有确凿 `profileUrls` 且任务需要时；**禁**无授权泛搜人像替主体研究。大批量/单价不明按 **成本闸门「高」** 先授权或小样本。
6. 操作入口：**`.agents/skills/apify-ultimate-scraper/SKILL.md`**。

### 产出落盘

进 **discovery/profiling 正式 JSON** + **`customer_progress.md`**；批量与 **`run_manifest`**、JSON **三账一致**。字段须有 `confidence`/`source`；可疑 → `pending_verification`/`gaps`/`conflicts`（**`evidence-policy.md`**）。

## Apify 成本闸门

| 级别 | 条件 |
|------|------|
| **低** | 已明确账号/URL；limit 明确；小样本。可执行并留痕。 |
| **中** | 多客户/账号/平台/发散词。宜小样本；用户已对本批与同 Actor 授权则可全批并留痕。 |
| **高** | PPE/规模大/计费不可估。**先停并报用户**授权。 |

编排优先账号级/URL 级输入。新课 Actor 建议 `maxResults<=20` 试质量。

## 降级与替代

| 卡点 | 处理 |
|------|------|
| 第 1 层不足 | 换轨并行 + 已知 URL Fetch → 仍不足进 2 |
| 第 2 层不足 | 记截断原因 → 换全文路径 → 仍不足进 3 |
| 第 3 层不足 | Actor/成本问题记原因 → 换词精读已知 URL 或进 4 |
| 第 4 层不可完成 | 记交互阻塞 → `pending_verification`/`publicly_unavailable`；可 `DEAD_END` |

降级**不改变**信源权重；置信始终以 **`evidence-policy.md`** 为准。

## 留痕要求

**`customer_progress.md`** 只记高价值事件。

**建议必记**：工具失败/截断/反爬/登录/地区/动载缺口；升级降级替代（尤其进 Jina/Firecrawl/Apify/browser）；Apify：Actor、输入、Run/Dataset、成本与质量；显著改方向的换词/语种/来源；冲突、主体歧义；触点挖掘路径与有效/证伪/待核验；停搜、BLOCKED、DEAD_END、FAILED 原因。

**可省**：同工具低风险微调；不改变排序/主体/层级/触点/风险的重复搜；已吸入 JSON 且无冲突的常规阅读。

**单条建议字段**：阶段；工具/Actor；关键词或 URL；失败/升级原因；Run/Dataset；有效线索与噪音；下一步。
