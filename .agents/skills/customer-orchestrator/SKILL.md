---
name: customer-orchestrator
description: Route overseas customer tasks across customer-discovery, customer-profiling, and customer-judgment. Use when the user asks to find customers, enrich known customers, evaluate customer quality, perform hybrid discovery-to-profiling workflows, asks for one-shot delivery, says not to rewrite requirements twice, or needs stage routing and batch state tracking.
version: "2.6.0"
stage: orchestrator
task-modes:
  - discover
  - enrich
  - hybrid
  - judge
non-negotiables:
  - "Follow AGENTS.md and references/tool-strategy.md."
default-deliverables:
  - templates/orchestration-checklist.md
  - templates/batch-readme.md
  - templates/customer-progress.template.md
  - templates/run-manifest.template.md
  - templates/closeout-checklist.md
---

# Customer Orchestrator

在 discovery / profiling / judgment 三阶段之间做**任务判别、链路编排、批次状态**。**不设机械门禁**：移交与结案由负责人定；须保证 `AGENTS.md` 红线（禁捏造、JSON 先于可读物等）不被绕过。

三阶段 skill **可单独调用**；仅在要判别模式、多阶段串联、批量或「一步到位」时用本 orchestrator。不替代各阶段 skill 的内部执行细节。

## 何时使用

未指定单阶段，或涉及找客户、画像、判断、报告、Excel、批量、阶段移交、「一步到位」时优先用本 skill。

职责：**补 brief → 路由阶段 → 按 `references/tool-strategy.md` 与 `AGENTS.md` 记停搜与缺口（移交由人）→ 维护 `run_manifest.md` / `customer_progress.md`**。

## 启动前

读根目录 `AGENTS.md`（含 Quickstart、Apify 指针、`## 执行节奏`）及 `references/tool-strategy.md` 的 `## Apify（工具能力说明）`。无硬性阻塞时，勿用「选哪几步」代替执行。

本 skill 只做：判别模式、定阶段、在 JSON/manifest 显性记缺口。**仅当** `AGENTS.md` 定义的硬性阻塞（未授权高风险计费、缺 token、须人工登录/CAPTCHA 等）才可追问用户；禁止泛泛「下一步怎么做」替代可执行的抓取与落盘。

### 单次会话结案（免二次「继续」）

用户一轮需求（含「按需求做」「一步到位」「少写提示词」）且为 **hybrid / 清单+画像+判断+Excel 或报告** 时，默认同会话跑完，**不得**停在中间等人说「继续」。清单可来自表、文本、粘贴。

1. 按清单推进（串行或并行）；批量**禁止**只做 1～2 户就收束。  
2. 产物按 `AGENTS.md` 阶段边界；是否进下游负责人定。  
3. 批量**必须** `run_manifest.md`。  
4. 结尾交付正式产物或**唯一阻塞**；勿以「需要再说」为主收尾。

**完成定义**：同 `AGENTS.md` `## 执行节奏` 中的 **交付闭环**。跑全程 = 产物与三账（批量时）已更新并**如实**反映缺口与阻塞；不要求「全员主观通过」。

### 最少追问

首轮缺口分三类：**可安全默认** | **须写清边界/假设** | **须回问**（国别/品类空到无法执行、输出冲突、违反硬规则）。须回问时说明：为何不能默认、强默认的误差、卡在哪一步。

**信息不足时优先分流，勿直接问用户：**

- **证据缺口**（默认不回问）：页不全、反爬、缺联系方式等 → 按 `references/tool-strategy.md` 升级；高价值过程写入 `customer_progress.md`。  
- **非核心缺口**（尽量少问）：渠道口径、输出格式等 → 安全默认，写入边界/`gaps`，继续干。  
- **须回问**：完全无目标国/区域或品类且无法从上下文推断；输出冲突或阻执行；违反红线/合规；必须用户交互（登录/验证码/授权）。

## 核心职责

1. 模式与默认链路：见 `AGENTS.md`「任务模式与阶段」。  
2. 阶段衔接：事实不足不宣称下游完成；JSON 未闭合不宣称阶段写完；`judge` 可降级并在 `gaps` 列待补证，勿死锁回退。  
3. 正式交付：按 `references/deliverables.md`、`templates/closeout-checklist.md`；不绕 JSON、不对乱三账。  
4. 默认 brief：国别/区域、品类、客户类型、渠道、批量范围、是否判断/分层、输出格式、报告深度、数据源边界。

## 过程自由与收口

阶段 skill 自定搜索路径与工具顺序；orchestrator 只在 **首轮 brief 判别、批量对账与阻塞显化、可读物前的 deliverables/closeout 提醒** 介入。

## 默认工作流

1. 提取 brief（市场、品类、类型、渠道、批量、是否判断、格式、深度、数据源边界）。  
2. 判别 `discover` / `enrich` / `hybrid` / `judge`（映射见 `AGENTS.md`）。  
3. 路由阶段；需分层/准入/商务判断时再 judgment。  
4. 阶段 skill 执行检索、画像或判断。  
5. 停搜与缺口习惯对齐 `references/tool-strategy.md` 与 `AGENTS.md`。  
6. 按 `references/deliverables.md` 产出 JSON 与可读物。

国别、品类缺失须回问；其余优先安全默认并写入边界。给名单/品牌池/Top N/表默认按批量处理。

## 编排硬规则

- 不跳阶段、不跳过 Agent 自判。  
- 不把辅助视图当正式交付。  
- 不把过程记录吹成「客户已完成」；完成以阶段 JSON 的 `record_status` 与 manifest **人手约定**为准。

## 批量任务

- 推进到可比画像骨架的公开检索；停与缺口依 `AGENTS.md` + `references/tool-strategy.md`（边际）。  
- **联系方式**：须由 Agent 自证为有价值线索后再标完成。  
- 用户排除某数据源须显式记录。

## 参考文件

- 总则：根目录 `AGENTS.md`  
- 批次说明：`templates/batch-readme.md` → `outputs/<task_name>/README.md`  
- 状态机：`templates/run-manifest.template.md` → `run_manifest.md`  
- 收口：`templates/closeout-checklist.md`（相对本 skill 目录，即 `.agents/skills/customer-orchestrator/templates/`）  
- 证据：`references/evidence-policy.md`  
- 工具：`references/tool-strategy.md`  
- 交付：`references/deliverables.md`
