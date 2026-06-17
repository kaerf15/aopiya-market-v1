---
name: customer-discovery
description: Use when the user does not provide a finished customer list and needs active customer discovery from target conditions, product categories, channels, countries, trade clues, or sample customers.
version: "1.3.4"
stage: discovery
task-modes:
  - discover
  - hybrid
non-negotiables:
  - "Follow AGENTS.md and customer-orchestrator/references/tool-strategy.md."
default-deliverables:
  - templates/prospect_discovery.template.json
  - templates/prospect_discovery.schema.json
---

# Customer Discovery

海外客户**发现、归一、标注**（不淘汰候选）。产出可承接的候选池，供下游深描与判断。

## 总则

1. 遵守 **`AGENTS.md`**；停搜与缺口按 **`customer-orchestrator/references/tool-strategy.md`** 边际 + **`AGENTS.md`**。
2. **饱和召回**：无用户明确排除则不得主观丢候选；用 `priority_hint` 标质量，**禁止静默删除**。归一允许去重、主体合并、别名合并；禁止以「质量低」静默删。

## 工作流

默认循环：**搜索 → 归一与标注 → 反思与决策**。

- **可做**：去重、主体归一、别名/站点合并；按证据与命中标 `priority_hint`；记用户排除项与理由。
- **禁做**：静默删候选；无新词/新主体变体/新来源类型时机械重复搜；以「轮次够了」代替边际判断。

## 搜索与扩词

先定候选画像：**谁**（品牌方/零售/分销/集合店/电商等）、**卖什么**（品类+延伸）、**在哪卖**（国/区/城市）、**卖给谁**（客群/价格带）、**不要什么**（纯媒体/代理/物流/无经营痕迹）。

关键词覆盖：品类、客户类型、地区、渠道、风格/定位、竞对或供应链相关词。有样本客户时先抽共同特征再扩词。

## 何时再搜一轮（饱和补搜）

满足任一则继续，勿立刻停：**数量不足**；高价值命中多来自目录/低信聚合；**官网或官方面未核实**；主体不清/重名/品牌公司混淆；关键字段缺（官网、国、品类、渠道、官号）；页面骨架化或单页证据不足。

### Apify

依赖社媒/平台结构化（简介、帖、互动、Link-in-bio、地图店、电商面等）时：免费寻源锁定账号或 URL 后，按 **`customer-orchestrator/references/tool-strategy.md`** 用 `apify-ultimate-scraper`。

- **边界**：Apify 只扩入口，不替代归一与停搜决策；保留可回溯 URL；Actor 摘要≠高置信事实。
- **留痕**：`customer_progress.md` 记 Actor、输入、Run/Dataset、条数、有效/噪音原因。
- **禁**：无新词/变体/来源类型重复搜；把目录/聚合写成确证主体；以轮次代替 **`customer-orchestrator/references/tool-strategy.md`** 边际结论。

## 去重、归一、排序

防：**品牌与公司双记**、多国站重复、集团与子公司双记、店名与品牌主体混淆。

- 明确同一主体则合并；疑似关联保留备注不强并；集团与子品牌保留更贴近触达面的主体。

排序看命中度、证据质量、跟进价值。**加分**：品类/区域/渠道高度匹配、官网与官号完整、持续经营、采购或扩张线索。**降级**：仅目录无官锚、弱社媒无站、主营偏离、主体不清。

## 反思

每轮对照 **`customer-orchestrator/references/tool-strategy.md`**：是否机械重复？边际上是否还值得继续投入？检查：本轮新高价值候选、条件过宽、低效来源类型、最大缺口、下轮扩词/补证/停。

## 停还是继续

| 倾向继续 | 倾向停（须大体同时成立） |
|----------|---------------------------|
| 高质量候选明显不足；命中理由弱；国/品类/渠道/客户类型有维度空窗；结果扎堆目录；再搜大概率提质 | 足量高质候选；排序已清；主信源已看；再搜大概率噪音；缺口与下一步已写清可交下游 |

**不确定时**：默认再来一轮轻量补搜。仅当能说明「再投不怎么改质量」再停。

**硬性停前**：至少尝试过官网或官方面核验；做过交叉补搜；剩余多为低信噪音；缺口与未命中原因已记录。

## 输出契约

标准 JSON：`meta` + `discovery`。文件：`templates/prospect_discovery.template.json`；结构对照 `prospect_discovery.schema.json`。完整键、禁省略见 **`AGENTS.md`** 产物契约。

**`meta` 必填**：`customer_slug`、`record_status`、`task_mode`、`source_type`、`source_ref`。

**`discovery` 必填**：`customer_name`、`website`、`country_region`、`customer_type`、`main_categories`、`match_reason`、`screening_summary`、`evidence_snippets`、`priority_hint`、`candidate_maturity`、`gaps`、`pending_verification`、`next_step`。

**字段简释**：`match_reason`—为何命中需求；`screening_summary`—一两句画像摘，**无**淘汰/入围结论；`evidence_snippets`—短事实句；`priority_hint`：`high`/`medium`/`low`；`candidate_maturity`：`lead`（待核实）/`prospect`（主体与品类基本成立），**非**已判断客户；`gaps`；`next_step`：`profiling` / `hold` / `blocked`（正式移交**不得**写 `judgment`；批次 judgment 草稿须 orchestrator 另说明）。

**批量 / hybrid**：`meta.task_mode` 与 **`AGENTS.md`**「任务模式与阶段」一致；自名单生成的须在 `source_ref` 等标明基线，勿宣称已跑满发现循环。多份 `*.discovery.json` 时**勿**只产部分 slug 就停。排除某数据源须写入 `source_ref`/`gaps`/`pending_verification`。工具升级与多轮补搜维护 **`customer_progress.md`**。

可读物与 Excel 按 **`customer-orchestrator/references/deliverables.md`**；**须交 JSON**。

## 事实 / 匹配理由 / 推断

- **事实**：可回溯来源；**匹配理由**：基于事实为何像目标客户；**推断/存疑**：间接证据，勿写确证。三者勿混。

## 硬规则

- 勿把「像」写成「已是」；发现阶段**不做**完整深描；低质线索用 `priority_hint=low` **保留**；移交 profiling 与停搜由负责人按 **`customer-orchestrator/references/tool-strategy.md`** / **`AGENTS.md`** 定。

## 与下游

要求深描/判断时：按用户范围执行；未指定则优先 `priority_hint=high` 或 Top N 交调度深描；勿在本 skill 内膨胀成全流程。

**适用**：有明确品类、渠道与公开经营痕迹的消费品等。纯软件/咨询/无供应链痕迹场景可用本思路，但效率与证据常更差。

## 内部资料

- `templates/prospect_discovery.schema.json`、`templates/prospect_discovery.template.json`
- `references/discovery-rules.schema.json`
