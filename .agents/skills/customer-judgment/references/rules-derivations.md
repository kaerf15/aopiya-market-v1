# Rules Derivations

说明 **`judgment-rules.schema.json`** 里的派生判断键。派生键**不是** JSON 产物中的真实路径，仅供规则表达。

## `*.contact_completeness_in`

判断 `assessment.contact_completeness` 是否属于某集合。

- 字段缺失 → 视为 `unknown`；否则按枚举参与集合判断。

例：`assessment.contact_completeness_in: ["unknown","severely_missing"]` ⟺ 值为 `unknown`/`severely_missing` 或字段缺失。
