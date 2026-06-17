# Profiling Field Mapping

画像类需求（体量、渠道、品类、价位、供应链、竞品、禁忌等）可参考下表落盘。细处见 **`customer-profiling/SKILL.md`**。

| 需求 | 主要字段 | 证据优先 |
|------|----------|----------|
| 客户画像 | `facts.identity_positioning`、`facts.operating_model` | 官网 About/品牌故事、官号、媒体包、FAQ |
| 体量（多 proxy） | `facts.operations`、`team_and_fulfillment`、`stores_showrooms`、`social_metrics` | 门店/市场/招聘/流量/融资新闻等组合 |
| 销售渠道 | `facts.operating_model`、`stores_showrooms`、`market_coverage` | Where to buy、Wholesale、卖场店址、平台店 |
| 偏好品类 | `facts.main_categories`（可补 `facts.operations`） | 产品页、类目导航 |
| 色系 | 默认 `facts.operations`；仅归纳 → `opinions` | 系列页、陈列 |
| 价位 | `facts.operations` | 商品页、价区、促销规则 |
| 供应链 | 事实 `supplier_facts`；信号 `supplier_side_signals`；进出口 `customs_summary` | 合作披露、认证、关务 |
| 竞品 | 默认 `opinions`；有对标证据可进 `identity_positioning`/`operating_model`+`source` | 对标报道、简介 |
| 禁忌 | 事实 `risk_facts`；未证高风险 `pending_verification` | Wholesale terms、退货/邮务、合规/可持续、FAQ |

**`social_metrics`**：可同时承载 (a) 触达线索——须再落入 **`contact_info`** 才算联络事实；(b) **规模 proxy**——不得单独等同采购链已证实。

## 供应链（建议结构）

- **`supplier_side_signals.value`**：`procurement_model`、`china_dependency_level`、`notes`  
- **`supplier_facts.value`** 每条建议：`type`、`name`、`country_region`、`relationship`、`evidence_level`（confirmed|probable|hint）、`proof_points`（URL）。`confirmed` 须高信链接。

## 风险与禁忌（建议结构）

- **`risk_facts.value`**：`type`（compliance|commercial|channel|ip|material|other）、`statement`、`scope`。须可回溯；否则 `pending_verification`。与供应链相关时同步 `supplier_side_signals`。
