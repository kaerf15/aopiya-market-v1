# Evidence Policy

跨 discovery / profiling / judgment / report 共用的**证据原子与来源口径**。非 schema 校验器；由 Agent 对照执行。

## 证据原子

写入正式 JSON、报告核心结论或汇总表的事实，须可归约为：

- `value`（未找到保留键、置空）
- `source_url`（线下则文件名/页/行或用户入口）
- `source_type`：`official_website` / `official_social` / `marketplace` / `directory` / `news` / `customs` / `trade_show` / `user_provided` / `apify_dataset` / `other`
- `confidence`：`high` / `medium` / `low` / `unknown`
- `verified_status`：`verified` / `cross_checked` / `single_source` / `pending` / `conflicted` / `unavailable`
- `collected_at`：建议 `YYYY-MM-DD`
- `notes`：歧义、地区差、页面限制、低信原因等

阶段 JSON 字段路径可不同，但已确认事实须能找到上述信息的等价表达。

## 置信度

- **high**：官网、官号、官商户、财报、连续海关或多源交叉。
- **medium**：可回溯公开源，缺官锚或交叉。
- **low**：目录、聚合、SERP 摘要、未核实评论、单一二手。
- **unknown**：来源在但主体/含义/范围不清。

低信**不得**支撑高确定性判断；须进 `pending_verification`、`conflicts`、`gaps` 或报告「待核验与风险」。

## 证据等级 `evidence_grade`

表达事实能支撑多硬的业务结论；**不代替**负责人对阶段衔接的裁定。

- **A**：官锚成立，关键事实多源或高信，联络可触达，可支撑高确定性行动建议。
- **B**：官锚成立，主体与品类清，但规模/增长/决策人/供应链等仍有缺口 → 候选级判断。
- **C**：主体基本成立，关键事实多单源/低信/待核验 →  mainly 补证推进。
- **D**：主体、官锚或核心事实不清 → 线索池、阻塞或死胡同。

报告、Excel、judgment **不得**高于 `evidence_grade` 允许的确定性；要更高建议须**上游补证**。

## 来源索引（报告/批量汇总）

- 稳定编号 `S1`、`S2`…；正文事实或判断后标 `[S1]`。
- 索引表至少：编号、标题/页面、URL、source_type、confidence、collected_at、支撑字段。

无编号来源的结论 → 改成假设、待核验或删除。
