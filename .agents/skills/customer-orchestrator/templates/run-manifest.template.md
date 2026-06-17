# Run Manifest：`outputs/<task_name>/`

复制为 **`run_manifest.md`**。批量**状态账**；人手复盘为准；**禁**聊天替代路径与阻塞。

## 批次元信息

任务名 / 日期 / 模式 / 数据源边界 / 备注

## 客户状态表

| customer_slug | customer_name | current_stage | status | discovery_json | profile_json | judgment_json | report_path | blocking_issue | next_action | last_checked_at |
|---------------|---------------|---------------|--------|----------------|--------------|---------------|-------------|----------------|-------------|-----------------|
| `<slug>` | `<name>` | discovery / profiling / judgment / report | PENDING…FAILED | `discovery/<slug>.discovery.json` | `profiling/<slug>.customer_profile.json` | `judgment/<slug>.key_account_assessment.json` | `reports/<slug>.research_report.md` | | | `YYYY-MM-DD` |

## 收口（可选）

- [ ] 声明范围客户均有产物路径
- [ ] FAILED/DEAD_END 有阻塞与下一步
- [ ] 工具细节高价值条目在 **progress**（如有）
- [ ] 批量交付未覆盖历史文件
