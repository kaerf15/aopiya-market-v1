---
name: customer-research-solo
description: >-
  海外客户研究：数据红线、阶段与落盘契约见本文件；工具分层与 Apify 见同目录
  references/tool-strategy.md；证据档位见 references/evidence-policy.md。
  JSON 事实账 + customer_progress/run_manifest（按需）；会话结束交付路径与缺口。
version: "1.2.3"
non-negotiables:
  - "本文件「总则」诸节"
  - "references/tool-strategy.md"
  - "references/evidence-policy.md"
flex-zones:
  - "单户且无交接时可弱化 run_manifest；一旦出现第二户、交接接手人或断点续跑，建议立即补齐 manifest 并与 JSON、progress 对账。"
  - "Brief 可先跑后补边界，非阻塞缺口入 gaps。"
---

# Customer Research

执行前读完与本文件同目录下的 **`references/tool-strategy.md`**、**`references/evidence-policy.md`**。JSON 字段结构以当前任务既有样例、`outputs/` 同类文件或用户提供的模板为准。

**与仓库总则**：规则分层与仓库根目录 **`AGENTS.md`** 一致——冲突时 **`AGENTS.md` > 本 `SKILL.md` > `references/*`**。Solo 会话里 **`负责人`** 通常即当前 **`用户`**；任务并入批量或由项目经理收口时，以 **`AGENTS.md`** 所指负责人裁决为准。

---

## 总则：红线与契约

### 数据质量红线

- **禁捏造**：正式 JSON 事实必须来自真实检索、抓取或用户材料；缺项保留键、`gaps` / `pending_verification`；禁止虚构联系人、规模、渠道、品类与商务判断。
- **低信源不高判**：官网、官号为锚；目录、聚合、SERP 快照、未核实数据集线索不得当确证，须低档或待核验（见 `references/evidence-policy.md`）。
- **JSON 唯一事实账**：报告、聊天、表格不得先于或顶替阶段 JSON；可读物须与 JSON 一致，不得瞒缺口、抬结论。
- **判断不逾证**：分层、准入、行动建议不得高于 `evidence_grade`；不足则降级或标补证。
- **禁脚本代事实**：检索、交叉、充分度与缺口自述由 Agent 完成；仅 **JSON → Excel / 可读物** 可写代码做机械导出。
- **探索与落盘**：检索中可有假设；**落盘保守**——未核实不入确认字段；存疑标 `confidence` / `source` / `verified_status` 或入 `pending_verification`；证伪、冲突与低权重线索勿静默删除，归入 `gaps` / `pending_verification` / 过程记录。

### 任务模式与阶段

| 模式 | 阶段产物 |
|------|-----------|
| `discover` | discovery |
| `enrich` | profiling |
| `judge` | judgment |
| `hybrid` | discovery → profiling；仅当用户明确要分层、准入、优先级或商务判断时再进 judgment |

`meta.task_mode`：跨阶段桥接；若上游曾为 `hybrid`，下游保持 `hybrid`，原因写入过程或阶段说明。

### 进入 judgment 的默认动作

- **不主动外扩检索**：除非用户明确要求回退上游补证；细则见 `references/tool-strategy.md`。
- **`evidence_grade` 为 C/D，或关键锚点仍待核验**：judgment 仅输出降级结论、候选优先级或「需上游补证」清单；**不得**写成与高信档位等价的分层/准入终裁。
- **用户明确要求出 judgment**：仍须在 judgment JSON 内与档位一致，并在 `gaps` / `pending_verification`（或等价）中写明推断边界。

### 产物与路径

- 阶段 JSON：`outputs/<task_name>/discovery/`、`profiling/`、`judgment/`。
- 批量 ≥2 户或部分完成：**建议** `run_manifest.md`（单户可并入 `customer_progress.md`）。
- **一旦出现第二户、交接（handoff）或断点续跑**：应有 **`run_manifest.md`**（或与 JSON、`customer_progress.md` 可对账的等价状态账），避免单靠会话记忆。
- 更新 JSON 须**完整闭合**；禁止「其余不变」式省略；无值保留键、置空。

#### 最小可比内核（跨任务对齐）

其余字段可按模板裁剪；闭合 JSON 中须能定位下列语义（路径可依模板等价迁移）：

- **`meta`**：`customer_slug`、`task_mode`、`record_status`；桥接字段见下节。
- **`evidence_grade`**（或等价）：定义见 `references/evidence-policy.md`。
- **`gaps`、`pending_verification`**（或等价）：如实占位，勿静默省略。
- **首要锚点**：客户标识与官网等业务约定的主体锚字段（如 `customer_name`、`website` 或与模板等价的首要锚点）。

### 桥接字段（勿清空、改名或改义）

`meta.customer_slug`、`meta.task_mode`、`meta.source_type`、`meta.source_ref`

建议对齐（字段名可依 schema 调整，语义不断）：

- 客户名：`discovery.customer_name` → `meta.customer_name` → judgment 内 `assessment.customer_name`（或等价）
- 网站：`discovery.website` → `facts.website.value` → `assessment.website`（或等价）
- 缺口：`discovery.gaps` → `evidence_and_status.gaps` → `assessment.gaps`（或等价）
- 联系完备度：`evidence_and_status.contact_completeness` → `assessment.contact_completeness`（或等价）

### 执行与会话收尾

边界已清且无硬性阻塞（未授权高额计费、缺 token、须人工登录或 CAPTCHA 等）时：**禁止**用空泛追问代替执行。

会话结束交付：**正式产物路径**（以 JSON 为主）+ **缺口与可恢复阻塞**。

无法安全完成时：记入 `gaps` / `pending_verification` / `meta.source_ref`（或等价），说明原因与下一步。用户明示跳过某补证时同样落盘；**不得**将跳过写成「已穷尽核验」。

**交付闭环**：应达阶段已执行；JSON 闭合；缺口与待核验落位；若使用 manifest/progress，须能与 JSON 对账；不以聊天冒充事实账。

### 停搜

是否加码检索、是否进下阶段、是否出可读交付物由**负责人**裁定——solo 会话即当前用户；与 **`AGENTS.md`** 批量/收口口径一致。技术侧参考停机理由见 `references/tool-strategy.md` 的**边际信息价值**。

---

## 检索与证据

细则见 **`references/tool-strategy.md`**、**`references/evidence-policy.md`**（与本 skill 同目录）。

---

## 留痕与长流程

| 层级 | 载体 | 默认 | 约束 |
|------|------|------|------|
| 事实账 | `outputs/<task>/discovery|profiling|judgment/*.json` | 必须 | 闭合、`record_status`、`gaps`/`pending_verification` 如实；更新须全文 JSON。 |
| 过程账 | `customer_progress.md` | 强烈建议 | 与 `references/tool-strategy.md`「留痕要求」一致；不替代 JSON。 |
| 状态账 | `run_manifest.md` | 多户/断点建议 | 与 JSON、progress 口径一致；单户可压进 progress。 |

`customer_progress.md` 状态字：`PENDING`、`DISCOVERING`、`PROFILING`、`JUDGING`、`STAGE_DONE`、`DEAD_END`、`FAILED`；宜与 JSON `meta.record_status` 一致。

---

## 编排弹性

- 阶段顺序可按任务裁切，无需固定批次话术。
- 可从上下文推断的边界先入 `meta`/`gaps`；**完全无法开张**再问用户。
- 可读物与导出路径由用户约定，结论须可追溯 JSON。
- 导出前自检：缺口未瞒、`evidence_grade` 未被抬高。

---

## 必读文件

1. `references/tool-strategy.md`
2. `references/evidence-policy.md`
