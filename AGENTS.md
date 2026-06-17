# 海外客户检索总则

本仓库把开放式海外客户检索收敛为可复核、可移交、可批量交付的流程。下文未写全路径时，**`customer-orchestrator/…`**、**`customer-discovery/…`** 等均相对于 **`.agents/skills/`**。

入口：`.agents/skills/customer-orchestrator/SKILL.md`；阶段 skill 在 `.agents/skills/`。**不设机械门禁**：阶段移交与是否产出 Excel/报告由**负责人**定；Agent 须遵守下文红线与契约。

## 目的

检索与背调服务**商业决策**，非填表。何时停搜见 `customer-orchestrator/references/tool-strategy.md`（边际信息价值）。缺口写入 JSON；批量时同步 `run_manifest.md`、`customer_progress.md`。

## Quickstart

1. 用 `customer-orchestrator` 判别模式：`discover` / `enrich` / `hybrid` / `judge`。
2. 正式 JSON：`outputs/<task_name>/discovery/`、`profiling/`、`judgment/`。
3. 表、报告、聊天仅作辅助；**事实以阶段 JSON 为准**。
4. Excel / 报告 / 汇总表：须在 JSON 结构闭合、缺口已写清后由负责人决定是否生成；内容与 JSON 一致，遵守证据档位，不得瞒缺口、抬结论。
5. 仅 **JSON → Excel / 可读交付物** 可写代码；检索、判断、充分度校验由 Agent 完成，勿用脚本替代。
6. **Apify**：以 `customer-orchestrator/references/tool-strategy.md` 中 `## Apify（工具能力说明）` 及下同节为**唯一细则源**。
7. **饱和寻源**：内置 `WebSearch` 与 Tavily（MCP）同级，成本与延迟允许时宜同轮并行；见同文件 `## 工具分层` 第 1 层。
8. 工具与证据总纲：`customer-orchestrator/references/tool-strategy.md` 的 `## 第一性原理与业务对齐` + 同目录 `evidence-policy.md`。

## 执行节奏

任务边界已清、无硬性阻塞（未授权高额计费、缺 token、须人工登录或 CAPTCHA 等）时：**禁止**用空泛追问代替执行。本会话内按模式**执行并落盘**，结尾交付 **正式产物路径**（含批量时与 manifest 一致）与 **缺口、可执行阻塞**（如有）。**禁止**以「需要再说」收束而无上述内容。

**无法本会话安全完成时**：跳过并记账（登录墙、未授权工具、须人工或回执的核验等），勿用「要不要继续」搪塞。写入 `gaps` / `pending_verification` / `meta.source_ref`（或等价字段）；批量须 **JSON、run_manifest、customer_progress 三账一致**：写清**原因**与**如何恢复**。用户明示跳过某补证时同样落盘；**不得**将跳过写成已穷尽核验。

**交付闭环**（「跑完全程」≠ 每户主观完美）：应达阶段已执行；JSON 结构闭合、缺口与待核验已落位；批量维护 `run_manifest.md` 且可与 JSON、`customer_progress.md` 对账；不以聊天或辅助表冒充事实账。生成可读物仍须 **JSON 在先**、结论不逾证据档位；本文**不设**「门禁 PASS」前提。

## 规则分层

1. **`AGENTS.md`**：仓库底线与产物契约。
2. **阶段 `SKILL.md`**：检索、补证、画像、判断的具体做法。
3. **`customer-orchestrator/references/*`**：跨阶段协议（工具、证据、交付命名等）。
4. **`.agents/skills/*/references/*`**：阶段补充与模板。

冲突时：`AGENTS.md` > `SKILL.md` > `references`。

## 仓库级红线

1. **禁捏造**：正式 JSON 中的事实须来自真实检索、抓取或用户材料；缺信息保留键并写缺口；禁虚构联系方式、规模、渠道、类型与判断。
2. **低信源不高判**：优先官网、官号、权威行业源；目录、聚合、搜索快照、数据集线索勿作确证，须低置信或待核验。
3. **JSON 唯一事实账**：报告、表、聊天不得替代或先于 JSON。
4. **判断不逾证**：分层、准入、建议不得高于 `evidence_grade`；不足则降级或标待补证。
5. **阶段可分盘**：discovery、profiling、judgment 产物须可追溯；下游是否接续由负责人定。
6. **禁脚本代事实工作**：Schema、rules、derivations 仅供自判与人工对照；禁用语义等价脚本替代检索、判断与缺口自述。

## 探索与落盘

检索中可有假设与候选；**落盘须保守**：未核实不入确认字段；存疑标 `confidence`、`source`、`verified_status`（见 `customer-orchestrator/references/evidence-policy.md`）或入 `pending_verification`；证伪、冲突、低权重线索勿静默删除，归入 `gaps`、`pending_verification` 或过程记录。

## 任务模式与阶段

- `discover` → discovery  
- `enrich` → profiling  
- `judge` → judgment  
- `hybrid` → discovery → profiling；用户明确要分层、准入、优先级或商务判断时再进 judgment  

`meta.task_mode` 为跨阶段桥接；下游可归一，但上游曾为 `hybrid` 则下游须保持 `hybrid`，原因写入过程或阶段说明。

## 产物契约

- 阶段 JSON：事实、缺口、判断、`record_status` 的唯一来源。
- 可读交付物：基于 JSON，路径与命名见 `customer-orchestrator/references/deliverables.md`。
- 批量 ≥2 户或部分完成：建议 `run_manifest.md`。
- 更新 JSON 须输出**完整闭合** JSON；禁止「其余不变」式省略；无值保留键、置空。

## 桥接字段（禁止清空、改名或改义）

- `meta.customer_slug`、`meta.task_mode`、`meta.source_type`、`meta.source_ref`

建议路径对齐：  
customer_name：`discovery.customer_name` → `meta.customer_name` → `assessment.customer_name`  
website：`discovery.website` → `facts.website.value` → `assessment.website`  
gaps：`discovery.gaps` → `evidence_and_status.gaps` → `assessment.gaps`  
contact_completeness：`evidence_and_status.contact_completeness` → `assessment.contact_completeness`

## 三账

| 账 | 载体 | 作用 |
|---|------|------|
| 事实账 | 阶段 JSON | 事实、缺口、判断、`record_status` |
| 状态账 | `run_manifest.md` | 客户、阶段、路径、阻塞、下一步 |
| 过程账 | `customer_progress.md` | 工具失败/升级、换源换词、冲突、触达路径、低信线索、抓取降级、阻塞等；**不**替代 JSON 与 manifest |

## 进度状态字

`customer_progress.md` 仅使用：`PENDING`、`DISCOVERING`、`PROFILING`、`JUDGING`、`STAGE_DONE`、`DEAD_END`、`FAILED`。

- **STAGE_DONE**：JSON 建议 `meta.record_status=completed`；批量宜与 manifest、progress 一致。  
- **FAILED**：JSON 可保持 `in_progress`；在缺口与 progress 中写明原因、已试入口、下一步。  
- **DEAD_END**：默认对应 `in_progress`；仅明确从候选池移出时 JSON 可 `archived`。

## 停搜与移交

是否继续检索、是否进下阶段、是否出报告由**负责人**定。技术侧参考 `customer-orchestrator/references/tool-strategy.md` 的边际信息价值；勿以「已搜若干轮」机械停。

## 批量收口

批量导出可读物前建议过 `customer-orchestrator/templates/closeout-checklist.md`（辅助，不代替人手放行）。路径均相对 `.agents/skills/`。禁止仅凭聊天摘要、单份 JSON 或局部状态宣称批量完成；导出前宜 manifest（如有）、JSON、progress 可对账，重要线索已归位、证伪或待核验。
