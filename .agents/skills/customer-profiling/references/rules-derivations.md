# Rules Derivations

说明 **`profiling-rules.schema.json`** 中的派生判断键。派生键**不是** JSON 真实路径，仅供规则表达。

## `*.value_empty`

某 `facts.*` 的 `value` 是否为空（任一即空）：`null`、 `""`、`[]`、`{}`。

例：`facts.website.value_empty` ⟺ `facts.website.value` 为空。

## `evidence_and_status.*_empty`

`evidence_and_status` 下列表是否为空数组 `[]`。

例：`gaps_empty` ⟺ `gaps` 为 `[]`；`pending_verification_empty`、`publicly_unavailable_empty` 同理。
