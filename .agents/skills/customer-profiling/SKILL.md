---
name: customer-profiling
description: Use when the user already has a customer, brand, website, or trade clue and needs customer information completion, verification, iterative multi-round evidence gathering, or standardized customer profiling before business judgment.
version: "1.5.0"
stage: profiling
task-modes:
  - enrich
  - hybrid
non-negotiables:
  - "Follow AGENTS.md and customer-orchestrator/references/tool-strategy.md."
default-deliverables:
  - templates/customer_profile.template.json
  - templates/customer_profile.schema.json
  - templates/customer_research_report.template.md
---

# Customer Profiling

海外客户**深描与补证**。产出可复审、可入库、可横向比较的**事实底稿**，再交下游判断。

**路径**：下文 `customer-orchestrator/...` 均相对于仓库内 **`.agents/skills/`**（与仓库根目录 `AGENTS.md` 口径一致）。

## 总则

1. **`AGENTS.md`** + **`customer-orchestrator/references/tool-strategy.md`**。
2. **Profiling 特有**
   - `facts.*.confidence`：`high` / `medium` / `low` / `unknown`。
   - **边际止搜**：再搜一轮**很可能**不改主体/触点/档位时，缺口进 JSON，manifest 写 `blocking_issue`/`next_action` 即可收口。
   - **联系方式**：边际内须换词、按 **`customer-orchestrator/references/tool-strategy.md`** 约定工具序升级至 **`agent-browser`**；穷尽或无增量则停，路径写入 **`customer_progress.md`**（`severely_missing` 须满足下文「联系方式挖掘」登记）。
   - 刻意收集支撑 judgment 的**六维**（身份、规模、市场、增长、运营、架构）；**勿**因「表上未结案」机械无限搜——先看边际（同上工具策略）。
   - 键名、缺字段置空、禁省略：**`AGENTS.md`** 产物契约与状态。

## 工作流

默认：**主体归一 → baseline → 缺口补证 → 决策**。

## 一步到位

标记「一步到位」或未要求分轮时：**同会话**做完检索与结构化，**禁止**以「是否再搜」结束；工具升级严格按 **`customer-orchestrator/references/tool-strategy.md`**；须一次性产出 **`customer_profile.json`** + **`customer_progress.md`**；报告须在 profile 合规后再生成。

## 硬门槛（与边际一致）

1. 边际内若下一动作**仍可能**改主体、触点、风险或档位 → 继续；**勿**因「搜过了」停，也**勿**因「未移交下游」无限搜。
2. 触点须尽「联系方式挖掘」；公开极限时 `severely_missing` / `FAILED` / `DEAD_END` 按 **`AGENTS.md`** 与负责人意图；**勿**把 `record_status=completed` 与尚存合理补证混为一谈。
3. 无合规 JSON + 配套 progress，**勿**用聊天凑交付。

### 联系方式挖掘（强制）

- **`facts.contact_info.value`**：数组，每项至少 `channel`、`value`。凡明显有助触达即可写入；**有价值**＝能缩短销售触达或佐证主体。
- **须覆盖**（并行，勿跳步宣称「已充分」）：① 有官网：动加载/验证码等上 `agent-browser`。② 无站或无联系模块：按工具策略 **`customer-orchestrator/references/tool-strategy.md`** 升降级。③ 官号简介、置顶、Link-in-bio。④ 海关/展会/稿中的 info@/电话。⑤ 仍无有价值线索：穷尽工具层与边际后再标 `severely_missing`，且 progress 须有 **`## 联系方式挖掘`**：已试路径 + 失败原因。⑥ 主体死胡同：至少 3 个不同入口（站变体、社媒、权威目录/稿）仍无解 → 可 `DEAD_END`，`gaps`/`pending_verification`/`publicly_unavailable` 如实记。

**与 `contact_completeness`**：`partial`/`complete` 须至少一条 Agent 认可的**有价值**线索；`severely_missing` 仅在上列穷尽后，且 progress 须含「## 联系方式挖掘」。

### 存疑与有价值的边缘信息

- 疑似同名、低信目录等：**保留**在 `facts`（配 `low`/`unknown`+`source`）或 `uncertain_items`/`conflicts`；`risk_facts`/`gaps`/`pending_verification` 写清为何存疑。**同位原则**：存疑键上 `confidence` 勿虚高，`source` 给 URL。
- 「有价值但暂不入 `facts`」：未核实 → `pending_verification`；推断 → `opinions`/`supplier_based_inferences`；冲突 → `conflicts`；过程与失败 → **`customer_progress.md`**（关键词、URL、原因）。**禁**：不入账、只聊不写、无 URL 不登记。

## 主体归一

输出：**主画像主体**、关联主体清单、别名/关键词、关系说明。主体不清可留待核验关联，**禁止**硬把品牌/进口方/母公司混成一个。

## Baseline

优先：官网 About/Contact/Careers/Stores/Press、官号、公开海关、决策与组织线索。本阶段只搭**关键骨架**，不追求字段全满。

## 业务维度落盘

画像类需求（渠道、品类、价位、供应链、竞品、禁忌等）按证据强度：**核实** → `facts.*`+`source`；可回溯未核实 → `pending_verification`；推断 → `opinions`/`supplier_based_inferences`；冲突 → `conflicts`（点明字段）。映射见 **`references/profiling-field-mapping.md`**。

### 最小可比骨架（须同时满足）

1. `facts.website`：有站或 `gaps`+progress 写清尝试与失败。  
2. `facts.country_region`：有口径；仅推断 → `pending_verification`。  
3. `facts.main_categories`：≥1 品类；若仅目录摘要则 `confidence=low`+gaps 注缺官网/产品页。  
4. `facts.identity_positioning`：`positioning` 或 `target_audience` 其一 + 来源；仅概括推断 → `opinions`。  
5. `facts.operating_model.channels`：≥1 渠道+证；无则 gaps 写「渠道不明」。  
6. `facts.market_coverage`：≥1 覆盖信号；无则 `pending_verification`。  
7. `facts.operations.scale_signals`：≥3 条不同类型规模信号+来源；不足须升级工具或 gaps「规模证据不足」。  
8. `facts.contact_info`：若 `contact_completeness` 为 partial/complete，须 ≥1 可触达线索+来源。  
9. `evidence_and_status.gaps`：列影响 judgment 的**前 3** 缺口；未补齐须在 **progress** 逐条记尝试（词/URL/工具/失败）。  
10. 桥接字段只读继承；上游缺须修；`meta.task_mode` 按 **`AGENTS.md`**（`hybrid` 保留）。

## 缺口补证

只补**影响判断**的缺：主体冲突、类型不清、决策人弱、海关连续性不足、供方补证缺失。每轮记：新增事实、新增待核验、主体关系变化、最大缺口、下轮优先字段。

## 检索升级

触发再搜：**关键字段仍空**；结果多低信；触点仅目录/未交叉验证；单源与高信冲突；截断/动态加载/地区切换致内容不全。按 **`customer-orchestrator/references/tool-strategy.md`** 升级；停补看边际，高价值过程进 **progress**。

### Apify（补证）

关键事实依赖社媒/平台结构化时：免费寻源锁定 URL/账号后按 **`customer-orchestrator/references/tool-strategy.md`** 启用 scraper。

- **用途优先**：触点从简介/置顶/bio/外链析出，**与官网等交叉后**入 `facts.contact_info`；粉丝/发帖等为**规模 proxy**，入 `facts.social_metrics` 等，**不得**单凭粉丝抬高 `contact_completeness` 或「采购人已证实」。
- 失败/登录墙/`not_found` → `gaps`/`pending_verification`/progress，**禁**造邮/电。
- 落盘须带 `source`/`confidence`；平台/目录数据默认 ≤`medium`，缺官锚则为 `low`/`unknown`。Actor 不匹配或成本失控 → progress 记原因，再按工具策略降级或 `agent-browser`。

## 输出

结构：**`meta`、`entity_resolution`、`facts`、`opinions_and_uncertainties`、`evidence_and_status`、`judgment_reserved`**。模板 **`customer_profile.template.json`** / **`customer_profile.schema.json`**；报告 **`customer_research_report.template.md`**。

**报告**：须在 profile 之后；分层/准入/优先级须基于 judgment JSON，否则只写待判断/补证建议。章节映射见模板与 **`customer-orchestrator/references/deliverables.md`**、**`customer-orchestrator/references/evidence-policy.md`**。

**默认交付**：`customer_profile.json`、`customer_progress.md`；若要求报告：`reports/<customer_slug>.research_report.md`。`meta` 须含 `customer_name`、`customer_slug`、`task_mode`、`source_type`、`source_ref`；事实/观点/存疑分开写。

### 结案前自检

通读 **progress**；每条有价值线索须已在 **facts**（带 source/confidence）、**pending_verification/conflicts**、或 **excluded_entities**/证伪说明 之一；否则补齐再宣称完成。

## 硬规则

完成主体归一；工具与移交由 **`customer-orchestrator/references/tool-strategy.md`** / **`AGENTS.md`** / 负责人；三账与状态见 **`AGENTS.md`**；**禁静默删冲突**，须入 `conflicts`。

## 内部资料

- `references/profiling-rules.schema.json`
- `templates/customer_profile.schema.json`、`customer_profile.template.json`、`customer_research_report.template.md`
