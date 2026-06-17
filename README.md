# 海外客户检索工作流

把开放式海外客户检索（发现 → 画像 → 判断）收敛为**可复核、可移交、可批量交付**的 Agent 工作流。事实以阶段 JSON 为准；表与报告仅为派生可读物。

---

## 你能做什么

| 场景 | 模式 | 说明 |
|------|------|------|
| 从条件找客户 | `discover` | 按国别、品类、渠道等主动发现候选池 |
| 已有名单做背调 | `enrich` | 对已知客户补全画像与触点 |
| 发现 + 画像一条龙 | `hybrid` | 默认最常见；用户明确要求时再进判断 |
| 分层 / 准入 / 优先级 | `judge` | 基于画像 JSON 做商务判断（不主动外扩检索） |

**入口 Skill**：`customer-orchestrator`（多阶段编排）或 `customer-research-solo`（单会话轻编排）。

---

## 前置条件

| 项 | 必需 | 说明 |
|----|------|------|
| **Apify API Token** | 是（社媒/平台抓取） | [Apify Console → Integrations](https://console.apify.com/settings/integrations) 生成 |
| **Apify CLI** | 推荐 | `npm install -g apify-cli`（v1.5.0+） |
| **Node.js** | 推荐 | 用于安装 Apify CLI |
| **Tavily MCP** | 可选 | 与内置 `WebSearch` 并行做饱和寻源；见下方可选增强 |

---

## 项目结构

```
.
├── AGENTS.md                          # 仓库总则（红线、产物契约、三账）
├── .agents/skills/                    # Skill 源码（Cursor 可直接索引）
│   ├── customer-orchestrator/         # 编排入口
│   ├── customer-discovery/            # 发现阶段
│   ├── customer-profiling/            # 画像阶段
│   ├── customer-judgment/             # 判断阶段
│   ├── customer-research-solo/        # 单会话版
│   └── apify-ultimate-scraper/        # Apify Actor 编排
├── .trae/skills/                      # Trae 项目级 Skill（部署时由 AI 同步）
├── .cursor/skills/                    # Cursor 项目级 Skill（可选镜像，见部署说明）
├── outputs/<task_name>/               # 正式产物根目录（部署时创建）
│   ├── discovery/
│   ├── profiling/
│   ├── judgment/
│   └── reports/
├── .env                               # 本地密钥（勿提交；含 APIFY_TOKEN）
└── .env.example                       # 环境变量模板
```

**产物路径**（详见 `.agents/skills/customer-orchestrator/references/deliverables.md`）：

- 发现：`outputs/<task_name>/discovery/<customer_slug>.discovery.json`
- 画像：`outputs/<task_name>/profiling/<customer_slug>.customer_profile.json`
- 判断：`outputs/<task_name>/judgment/<customer_slug>.key_account_assessment.json`
- 批量状态：`outputs/<task_name>/run_manifest.md`、`customer_progress.md`

---

## 快速开始（手动）

### 1. 配置 Apify

```bash
cp .env.example .env
# 编辑 .env，填入你的 APIFY_TOKEN
```

验证（需已安装 Apify CLI）：

```bash
export APIFY_TOKEN=你的token   # 或 source .env
apify info --json 2>/dev/null
```

### 2. 在 Cursor 中打开本项目

- 根目录 `AGENTS.md` 会作为工作区规则生效。
- Skills 位于 `.agents/skills/`，Agent 会自动发现。

### 3. 在 Trae 中打开本项目

- 首次使用请运行下方 **Trae 一键部署提示词**，将 Skills 同步到 `.trae/skills/`。
- 在 Trae 中可用 `@skills/customer-orchestrator/SKILL.md` 或自然语言触发。

### 4. 发起任务（示例话术）

**单户画像（hybrid）**

```
按 customer-orchestrator 执行 hybrid：
目标：美国市场户外家具零售商
客户：Patagonia（或给我官网）
产出：discovery + profiling JSON，缺口写清
任务名：us-outdoor-20250617
```

**批量名单 enrich**

```
我有一份客户清单（见下方/附件），按 enrich 模式逐户画像。
批量维护 run_manifest.md 和 customer_progress.md。
任务名：batch-enrich-20250617
```

**带判断**

```
在 profiling 完成后进入 judgment，输出分层与准入建议；
证据不足须降级，不得抬高 evidence_grade。
```

会话结束应交付：**正式 JSON 路径** + **缺口与阻塞**（如有），而非仅聊天摘要。

---

## 一键部署（让 AI 在项目内自动配置）

下面两段提示词分别用于 **Cursor** 与 **Trae**。复制到对应 IDE 的 Agent 对话中，**把 Apify Token 替换为你的真实密钥**（或先留占位符，部署完成后再填入 `.env`）。

### Cursor 一键部署提示词

```
请在本项目内完成「海外客户检索工作流」的本地部署，不要改全局用户目录（不要写入 ~/.cursor/skills 等），全部落在当前仓库根目录。

我的 Apify API Token 是：<在此粘贴你的 APIFY_TOKEN>

按顺序执行并汇报每步结果：

1. 环境变量
   - 若不存在 `.env.example`，创建并包含 `APIFY_TOKEN=`
   - 创建 `.env`（若已存在则只更新 APIFY_TOKEN 行），写入我提供的 token
   - 创建或更新 `.gitignore`，确保 `.env`、`.env.local`、`.DS_Store` 被忽略

2. Apify CLI
   - 检测 `apify --version`；未安装则执行 `npm install -g apify-cli`（或项目内 `npm install apify-cli` 并说明如何用 npx 调用）
   - 用 `APIFY_TOKEN` 验证：`apify info --json`（stderr 可重定向）

3. 产物目录
   - 创建 `outputs/` 及说明用的占位（可在 outputs 下放 README 片段说明 task_name 命名规则）

4. Cursor Skills（项目内）
   - 确认 `.agents/skills/` 下 orchestrator、discovery、profiling、judgment、customer-research-solo、apify-ultimate-scraper 齐全
   - 可选：将 `.agents/skills/*` 镜像到 `.cursor/skills/`（用符号链接或复制，优先符号链接；若平台不支持 symlink 则复制）
   - 不要删除或移动 `.agents/skills/` 源码

5. 工作区规则
   - 确认根目录 `AGENTS.md` 存在；若 Cursor 需要 `.cursor/rules`，创建一条规则引用 `AGENTS.md` 与 `.agents/skills/customer-orchestrator/SKILL.md` 作为入口

6. 验收清单（逐项打印 PASS/FAIL）
   - `.env` 含 APIFY_TOKEN 且未出现在 git 跟踪中
   - `apify info` 认证成功
   - `outputs/` 已创建
   - Skills 可被本仓库 Agent 发现
   - 给出一条可直接复制的「试运行」任务话术（hybrid 单户示例）

约束：勿提交 `.env`；勿修改 git config；未要求时不要 git commit。
```

### Trae 一键部署提示词

```
请在本项目内完成「海外客户检索工作流」的 Trae 本地部署，Skills 仅安装在当前项目（`.trae/skills/`），不要写入全局 `~/.trae/skills/`。

我的 Apify API Token 是：<在此粘贴你的 APIFY_TOKEN>

按顺序执行并汇报每步结果：

1. 环境变量（与 Cursor 相同）
   - `.env.example`、`.env`（写入 APIFY_TOKEN）、`.gitignore` 忽略 `.env`

2. Apify CLI
   - 安装并验证 `apify-cli`，用我提供的 token 跑 `apify info --json`

3. Trae Skills（项目级）
   - 创建 `.trae/skills/` 目录
   - 将 `.agents/skills/` 下全部 skill 目录同步到 `.trae/skills/`（优先符号链接；不行则复制）
   - 保持每个 skill 的 `SKILL.md` 与 `references/`、`templates/` 结构完整
   - 源目录 `.agents/skills/` 保留为权威副本，勿删

4. 产物目录
   - 创建 `outputs/` 目录树说明

5. Trae 使用说明（简短写入回复，不必新建 md 除非必要）
   - 自然语言触发：如「按 customer-orchestrator 做美国户外家具 discover」
   - 显式引用：`@skills/customer-orchestrator/SKILL.md`
   - 入口总则：根目录 `AGENTS.md`

6. 验收清单（逐项 PASS/FAIL）
   - `.trae/skills/customer-orchestrator/SKILL.md` 存在
   - Apify 认证成功
   - `.env` 未进 git
   - 给出一条试运行话术

约束：项目内部署；勿提交 `.env`；勿改 git config；未要求时不要 commit。
```

---

## 可选增强

### Tavily MCP（饱和寻源）

与内置 `WebSearch` 同级，用于并行召回。在 Cursor：**Settings → MCP → Manual Add**，配置 Tavily 官方 MCP 并填入 `TAVILY_API_KEY`。未配置时工作流仍可使用 `WebSearch` 与其它工具层。

### Firecrawl / Jina / agent-browser

按 `.agents/skills/customer-orchestrator/references/tool-strategy.md` 在精读链与交互层按需使用；非部署必需项。

---

## 红线（摘要）

完整版见 `AGENTS.md`。

1. **禁捏造**：正式 JSON 须来自真实检索；缺口写入 `gaps` / `pending_verification`。
2. **JSON 唯一事实账**：报告、Excel、聊天不得替代 JSON。
3. **低信源不高判**：目录、聚合、Apify 摘要须交叉验证后再写入高置信字段。
4. **禁脚本代事实**：检索与判断由 Agent 完成；仅 JSON → Excel/报告 可写转换代码。
5. **Apify 成本**：大规模或 PPE Actor 前须符合成本闸门；见 `tool-strategy.md` 中「Apify 成本闸门」。

---

## 常见问题

**Q：没有 Apify Token 能跑吗？**  
可以跑发现与官网精读等层，但社媒/平台结构化抓取会阻塞；须在 `gaps` 中记账，勿假装已抓取。

**Q：Cursor 和 Trae 的 Skill 路径不一致？**  
权威源码在 `.agents/skills/`。Trae 部署同步到 `.trae/skills/`；Cursor 通常直接读 `.agents/skills/`，可选镜像到 `.cursor/skills/`。

**Q：产出放在哪？**  
始终在项目内 `outputs/<task_name>/`，便于版本管理与移交。

**Q：Token 泄露了怎么办？**  
在 Apify Console 立即吊销并重新生成，更新本地 `.env`，确认未提交到 git。

---

## 延伸阅读

| 文档 | 路径 |
|------|------|
| 仓库总则 | `AGENTS.md` |
| 编排入口 | `.agents/skills/customer-orchestrator/SKILL.md` |
| 工具分层与 Apify | `.agents/skills/customer-orchestrator/references/tool-strategy.md` |
| 证据档位 | `.agents/skills/customer-orchestrator/references/evidence-policy.md` |
| 交付命名 | `.agents/skills/customer-orchestrator/references/deliverables.md` |
| Apify Actor 索引 | `.agents/skills/apify-ultimate-scraper/references/actor-index.md` |
