# 海外客户检索工作流

在 **Cursor** 或 **Trae** 的 Agent 对话中粘贴下方提示词，将 `<在此粘贴你的 APIFY_TOKEN>` 替换为你的 Apify Token 后发送。

```
请在本机完成「海外客户检索工作流」的本地部署（适用于 Cursor 与 Trae），全部落在项目目录内；Skills 使用 `.agents/skills/`，勿写入全局用户目录（`~/.cursor/skills`、`~/.trae/skills` 等）。

仓库地址：https://github.com/kaerf15/aopiya-market-v1

若当前工作区尚无该仓库，请先执行：
git clone https://github.com/kaerf15/aopiya-market-v1.git
并在 Cursor / Trae 中打开克隆后的项目根目录。

我的 Apify API Token 是：<在此粘贴你的 APIFY_TOKEN>
（Token 获取：https://console.apify.com/settings/integrations）

按顺序执行并汇报每步结果：

1. 环境变量
   - 确认 `.env.example` 存在且包含 `APIFY_TOKEN=`
   - 创建 `.env`（若已存在则只更新 APIFY_TOKEN 行），写入我提供的 token
   - 创建或更新 `.gitignore`，确保 `.env`、`.env.local`、`.DS_Store` 被忽略

2. Apify CLI
   - 检测 `apify --version`；未安装则执行 `npm install -g apify-cli`（或项目内 `npm install apify-cli` 并说明如何用 npx 调用）
   - 用 `APIFY_TOKEN` 验证：`apify info --json`（stderr 可重定向）

3. 产物目录
   - 创建 `outputs/`（可在其中简短说明 `task_name` 命名规则）

4. Skills（`.agents/skills/` 为唯一 Skill 目录，Cursor 与 Trae 均直接兼容，勿复制到 `.cursor/skills/` 或 `.trae/skills/`）
   - 确认 orchestrator、discovery、profiling、judgment、customer-research-solo、apify-ultimate-scraper 齐全
   - 保持每个 skill 的 `SKILL.md`、`references/`、`templates/` 结构完整

5. 工作区入口
   - 确认根目录 `AGENTS.md` 存在
   - Cursor / Trae 均可通过自然语言触发，或引用 `.agents/skills/customer-orchestrator/SKILL.md`

6. 验收清单（逐项打印 PASS/FAIL）
   - `.env` 含 APIFY_TOKEN 且未被 git 跟踪
   - `apify info` 认证成功
   - `outputs/` 已创建
   - `.agents/skills/customer-orchestrator/SKILL.md` 存在且可被 Agent 发现
   - 给出一条可直接复制的「试运行」任务话术（hybrid 单户示例）

约束：勿提交 `.env`；勿修改 git config；未要求时不要 git commit。
```
