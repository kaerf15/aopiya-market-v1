# Customer Progress

**过程账**：高价值事件。批量总状态以 **`run_manifest.md`** 为准；事实以**阶段 JSON** 为准。

## 状态对账

只记过程与 JSON/manifest 对齐说明。**禁**仅凭本文件宣称客户或批次完成。仅对应阶段 JSON 已完整落盘后写阶段完成说明。

## 留痕

记影响下游、工具链、证据或阻塞的事件；可追加，**不**替代 JSON。

## Events（优先记）

工具失败/截断/反爬/登录/地区/动载；工具升降级；平台抓取与小样本试跑；**显著**换词/语种/来源；主体冲突、重名、集团关系不清；**联系方式路径**与有效/证伪/待核验；停搜、BLOCKED、DEAD_END、FAILED 原因。

可省略：低风险同工具微调；不改变排序/主体/触点/风险的重复搜；已吸入 JSON 且无冲突的常规阅读。

格式示例：

```markdown
- `YYYY-MM-DD` | 阶段 | 工具/Actor | 关键词或 URL | 结果 | 归位 | 下一步
```

## 工具切换、Apify 闸门、联系方式挖掘、缺口

按需抄 **`customer-profiling/SKILL.md`** 与 **`references/tool-strategy.md`**（orchestrator 内 `references/`）：切换原因；Actor/输入/Run/Dataset/闸门级别；**## 联系方式挖掘**（目标、≥3 入口、结论）；gaps / pending_verification / publicly_unavailable / 归位结果。
