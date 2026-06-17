# 批次说明：`outputs/<task_name>/`

复制为 **`README.md`**。输入载体不限（表、名单、粘贴等）；本文只记**本批实际方式**与可追溯信息。

**目录名** `<task_name>` 建议含 **YYYYMMDD 或代号**，全库唯一。

## 快速链接

- 状态机：`run_manifest.md`（自 `templates/run-manifest.template.md`）
- 可选：`retrieval_strategy.md`、`orchestration.md`
- **边界**：公开/排除数据源/登录未授权等（与 **`AGENTS.md`** 一致）；是否与单客 `meta.source_ref` 等一致

## 本批输入摘要（选填）

- 载体、客户范围/slug 规则、日期/责任人

## 收口（若已结）

- 交付物按 **`references/deliverables.md`**（`customer-orchestrator/references/`，相对 `.agents/skills/`）执行（先 JSON，后 Excel/报告；新文件名；例外注明）
- 收口：引用 `run_manifest` 范围与阻塞；重大阻塞单列
