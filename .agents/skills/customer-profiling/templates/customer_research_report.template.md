# 客户调研报告：{{customer_name}}

> **前置**：基于合规的 `customer_profile.json`。分层/准入/商务建议须有 judgment JSON，否则只标待判断。  
> **来源**：正文事实与判断须标 `[S1]`…，并在「来源索引」展开；无编号 → 只能假设/待核验/删。

## 1. 信息可信度说明

- 主体：{{customer_name}} / {{customer_slug}}
- 报告日期：{{report_date}}
- 事实底稿：{{profile_json_path}}
- 判断底稿：{{judgment_json_path_or_none}}
- 可信度口径：`high` 高权重或多源交叉；`medium` 可回溯待补证；`low`/`unknown` 进待核验或风险。
- 主要缺口：{{top_gaps_summary}}

## 2. 核心结论

{{executive_summary_with_source_ids}}

## 3. 客户概览

- 客户名称：{{customer_name}}
- 官网 / 主体页：{{website_with_source_id}}
- 国家 / 区域：{{country_region_with_source_id}}
- 主要品类：{{main_categories_with_source_id}}
- 客户类型：{{customer_type_or_positioning_with_source_id}}
- 初步价值判断：{{priority_or_judgment_summary_with_source_id_or_pending}}

## 4. 主体与品牌关系

{{entity_resolution_summary_with_source_ids}}

- 已确认主体：{{confirmed_entities_with_source_ids}}
- 关联主体 / 别名：{{related_entities_or_aliases_with_source_ids}}
- 冲突或疑点：{{entity_conflicts_with_source_ids}}

## 5. 定位、渠道与市场

### 定位与客群

{{identity_positioning_summary_with_source_ids}}

### 渠道与运营模式

{{operating_model_summary_with_source_ids}}

### 市场覆盖

{{market_coverage_summary_with_source_ids}}

## 6. 产品、价格带与运营信号

{{product_and_operations_summary_with_source_ids}}

- 产品 / 品类证据：{{category_evidence_with_source_ids}}
- 价格带信号：{{price_band_signals_with_source_ids}}
- 规模 / 活跃度信号：{{scale_or_activity_signals_with_source_ids}}

## 7. 联系方式与触达路径

- 联系完整度：{{contact_completeness}}
- 可触达线索：{{contact_info_with_source_ids}}
- 推荐触达路径：{{recommended_outreach_path_with_source_ids_or_rationale}}
- 联系方式缺口：{{contact_gaps}}

## 8. 供应链、采购与合作线索

{{supplier_or_buying_signals_with_source_ids}}

## 9. 风险、冲突与待核验项

### 风险与冲突

{{risk_and_conflicts_with_source_ids}}

### 待核验问题

{{pending_verification_with_source_ids_or_attempt_refs}}

## 10. 后续建议

{{next_steps_with_judgment_source_ids_or_pending_basis}}

> 无 judgment JSON 时：本节仅补证与跟进建议，**勿**给确定性准入/分层/优先级。

## 11. 来源索引

| 编号 | 来源 / 页面 | URL | source_type | confidence | collected_at | 支持字段 |
|------|---------------|-----|-------------|------------|----------------|----------|
| S1 | {{source_title}} | {{source_url}} | {{source_type}} | {{confidence}} | {{collected_at}} | {{supported_fields}} |
