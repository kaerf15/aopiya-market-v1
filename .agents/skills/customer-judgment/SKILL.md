---
name: customer-judgment
description: Use when the user needs customer tiering, importance marking, admission review, or next-step recommendations based on already collected facts, especially when structured judgment JSON is required and insufficient facts must trigger downgraded conclusions or a return to upstream evidence gathering.
version: "2.4.4"
stage: judgment
task-modes:
  - judge
  - hybrid
non-negotiables:
  - "Follow AGENTS.md; judgment stage does not initiate new external searches."
default-deliverables:
  - templates/key_account_assessment.template.json
  - templates/key_account_assessment.schema.json
---

# Customer Judgment

基于**已有事实**做重要性标记、分层、准入与动作建议。本阶段**不主动外搜**。

## 原则

- **先分层 → 再评分 → 再建议**；分层须综合身份、规模、市场、增长、运营、架构六维，**不能**只看采购额。
- **三套分开写**：客户层级、重要性标记、准入结论——勿混。
- 只对**已知事实**判断；缺失标待补充/待核验。供应商与竞对仅辅助格局，**不**替代客户主体事实。

## 总则

1. **`AGENTS.md`**。
2. **Judgment 特有**：不主动检索；读上游 `facts` 时按信源分高/低信，冲突须降级。字段与桥接遵守 **`AGENTS.md`**（产物契约、桥接字段、状态）。填模板前从上游拷贝 `meta`，归一 `meta.task_mode`（上游 `hybrid` 则保持 `hybrid`），**勿**用模板默认覆盖桥接字段。

## 模块（按目标选）

| 模块 | 作用 | 典型场景 |
|------|------|----------|
| A 重要性标记 | 按矩阵标优先级 | 海关名单、客户池、批量的筛客 |
| B 判断用画像整理 | 统一成可判断视图 | 入 CRM/卡片/知识库 |
| C 准入评分 | 量化分 + 准入 | 已有层级或至少候选层级 |
| D 画像标签与行动建议 | 标签、风险、下一步 | 建议须匹配优先级与层级 |

## 衔接前置

- **发现阶段**：名单、命中理由、基础事实、缺口 → 可先 A/B 或候选层级。
- **深描阶段**：归一、`facts`、待核验、供应商侧补证 → 再做分层、C、D。
- **批量**：结构化表逐行判断，可先总表结论再重点企业摘。

规则：事实够可 A→B→C→D；不够可只做 A/B，勿硬上 C。关键缺则评分须写「待补充」「层级待核验」。

## 降级（须写进 JSON）

- `assessment.evidence_grade`：`A`/`B`/`C`/`D`（**`customer-orchestrator/references/evidence-policy.md`**）。
- `downgrade_reason`、`cannot_recommend`（证据不足而不能给的高结论）、`missing_evidence`（上调须补什么）。

低等级**不得**支撑高确定性建议；要更高建议须**回上游补证**，禁止在 judgment 补搜。

## 须回退上游、勿硬判全量

仅碎片品牌词/国别/采购额；无主体归一；无基本联络或官网锚；关键事实多来自供方线索或低信聚合；不足以支撑层级/重要性/准入中**任一**核心判断 → **回退**，勿假装判完。

## 结果口径（勿混叫法）

| 项 | 含义 |
|----|------|
| 客户层级 | 按画像标准归哪一类 |
| 重要性标记 | 当前销售投入优先级 |
| 准入结论 | 按评分规则的合作准入 |

勿用「高优先级客户」偷换层级；勿把层级直接写成准入。

## 证据强度

统一 **`customer-orchestrator/references/evidence-policy.md`**。业务矩阵的确定性**上限**须与 `assessment.evidence_grade` 一致；细则 **`references/AOPIYA-judgment-matrix.md`**「与 `evidence_grade` 的对齐（硬约束）」。

## 输出契约

默认 **`templates/key_account_assessment.template.json`**。须分清事实 / 判断 / 建议；`meta` 保留 `customer_slug`、`record_status`、`task_mode`、`source_type`、`source_ref`；层级判断覆盖六维中已知部分；`evidence_grade` 与降级字段与确定性一致。可读物按 **`customer-orchestrator/references/deliverables.md`**。不满足则降级。

## 适配输入

海关名单、纪要、展会线索、Excel、经销商资料、邮函与官网摘要、供应商/竞对线索等。批量表默认顺序 A→B→C→D。

## 内部资料

- **`references/AOPIYA-judgment-matrix.md`**（分层、评分、重要性）
- `references/judgment-rules.schema.json`
- `templates/key_account_assessment.schema.json`、`key_account_assessment.template.json`
