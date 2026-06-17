# Deliverables

正式产物与可读交付物的**唯一协议**。

## 产物层级

1. **正式事实层**  
   Discovery：`outputs/<task_name>/discovery/<customer_slug>.discovery.json`  
   Profiling：`outputs/<task_name>/profiling/<customer_slug>.customer_profile.json`  
   Judgment：`outputs/<task_name>/judgment/<customer_slug>.key_account_assessment.json`

2. **过程与状态层**  
   `run_manifest.md`（批量必需）、`customer_progress.md`、可选 `README.md` / `orchestration.md` / `retrieval_strategy.md`

3. **可读交付层**  
   Excel/汇总表、单客报告 `reports/<customer_slug>.research_report.md`、批量报告 `reports/batch_research_report_<YYYYMMDD>.md`

## 生成顺序

- **先**正式 JSON 合规，**再** Excel/报告/汇总表。
- **仅** Excel 允许写代码从 JSON 转换。
- 报告/汇总须从正式 JSON 映射；**禁**从聊天、Dataset、临时表或未归位线索直接写。
- 可读物前负责人接受证据与缺口口径；回溯 progress 与 JSON，防早期线索遗漏。
- 批量可过 `customer-orchestrator/templates/closeout-checklist.md`（相对 `.agents/skills/`）自检；清单辅助，不代替放行。

## 报告

- 核心事实与判断按 **`evidence-policy.md`** 维护 `[S1]` 等来源索引。
- 分层、准入、优先级、商务建议须基于 **judgment JSON**；无则只标「待判断/待补证」。
- 低信、冲突、未核实进「待核验与风险」，勿写死结论。

## 命名

- 多任务/批次须独立 `outputs/<task_name>/`，名建议含 `YYYYMMDD` 或代号。
- Excel、报告、汇总用**新文件名**（含日期或代号）。**禁止**覆盖历史交付物。
