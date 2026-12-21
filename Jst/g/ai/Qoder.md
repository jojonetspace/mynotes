
## 一、配置目录对照

| 用途       | Kiro                                                                         | Qoder                                                                                                                                  |
| -------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 项目级配置根目录 | `<仓库>/.kiro/`                                                                | `<仓库>/.qoder/`（另有根 `.mcp.json`、`AGENTS.md`）                                                                                            |
| 用户级配置根目录 | `~/.kiro/`                                                                   | `~/.qoder/`                                                                                                                            |
| 长期规则     | `.kiro/steering/*.md`（工作区）  <br>`~/.kiro/steering/*.md`（用户级）                 | `~/.qoder/rules/*.md`（用户级）  <br>`.qoder/rules/*.md`（项目级）                                                                               |
| 技能       | `.kiro/skills/<name>/SKILL.md`                                               | `~/.qoder/skills/<name>/SKILL.md`（用户级）  <br>`.qoder/skills/<name>/SKILL.md`（项目级）                                                       |
| 子代理      | `.kiro/agents/*.md`                                                          | `~/.qoder/agents/*.md`（用户级）  <br>`.qoder/agents/*.md`（项目级）                                                                             |
| Hook     | `.kiro/hooks/*.json`，每个 hook 一个文件                                            | 在 `~/.qoder/settings.json` 的 `hooks` 字段里配置（项目级可写在 `.qoder/settings.json` / `.qoder/settings.local.json`）                               |
| MCP 配置   | `~/.kiro/settings/mcp.json`（`mcpServers`）  <br>工作区 `.kiro/settings/mcp.json` | `~/.qoder/settings.json` 的 `mcpServers`（Desktop 由连接器界面管理）  <br>项目级：`.mcp.json` / `.qoder/settings.json` / `.qoder/settings.local.json` |
| 静态长期记忆   | 无独立文件（靠 steering `always`）                                                   | 项目根 `AGENTS.md`、`~/.qoder/AGENTS.md`                                                                                                   |

## 二、各配置类型格式差异

### 1. Steering → Rules

|项|Kiro steering|Qoder rule|
|---|---|---|
|文件位置|`.kiro/steering/*.md`|`~/.qoder/rules/*.md`|
|生效方式|frontmatter `inclusion: always`|frontmatter `trigger: always_on`|
|按模型判断|`inclusion: auto` + `description`|`trigger: model_decision` + `description`（必填）|
|按文件匹配|`inclusion: fileMatch` + `fileMatchPattern: [...]`|`trigger: glob` + `glob: "a,b"`（逗号分隔）|
|手动触发|无直接对应|`trigger: manual`（`@rule` 手动调用）|
|注入限制|无明确限制|规则上下文有体积限制（单文件约 8KiB、合计约 16KiB 内较稳）|
|用户级规则|`~/.kiro/steering`|`~/.qoder/rules`|

### 2. Skills

|项|Kiro skill|Qoder skill|
|---|---|---|
|路径|`.kiro/skills/<name>/SKILL.md`|`~/.qoder/skills/<name>/SKILL.md`（或项目 `.qoder/skills`）|
|frontmatter|`name`、`description`，可选 `keywords`|`name`、`description`（`keywords` 不是必需字段）|
|附属文件|同目录下可放 references/scripts 等|同样支持嵌套附属文件|
|触发|模型根据 description 调用|模型按 description 调用，也可 `/skill-name`|
|目录对应|目录名|目录名，且 `name` 最好与目录一致|

### 3. Agents / Subagents

|项|Kiro agent|Qoder subagent|
|---|---|---|
|路径|`.kiro/agents/*.md`|`~/.qoder/agents/*.md`|
|frontmatter|`name`、`description`、`tools: ["read","grep","list","execute"]`|`name`、`description`、`tools: [Read, Grep, Glob, Bash]`，可选 `permissionMode`、`model`、`maxTurns`、`disallowedTools`|
|工具名|小写 Kiro 工具名（`read`/`grep`/`list`/`execute`）|首字母大写 Qoder 工具名（`Read`/`Grep`/`Glob`/`Bash`/`Write`/`Edit`/`WebFetch`/`WebSearch`/`Agent`）|
|调用方式|`invoke_sub_agent`|`Agent` 工具（`subagent_type` 指定名称）或 `/agents` 面板|
|加载生效|文件存在即识别|新增/修改后需要 `/agents reload` 或新会话|

聚焦表格后，使用 ← / → 查看更多列

### 4. Hooks

|项|Kiro hook|Qoder hook|
|---|---|---|
|存放|`.kiro/hooks/*.json`，一个文件一个 hook|`settings.json` 里的 `hooks.<EventName>` 数组|
|结构|`{ version, hooks: [{ name, trigger, description, action: {type, prompt} }] }`|`{ hooks: { UserPromptSubmit: [{ hooks: [{type, ...}] }] } }`|
|动作类型|`action.type`（agent 等）|`command` / `http` / `prompt` / `agent` 四种 handler|
|输入/输出|由 Kiro 约定|handler 从 stdin 读事件 JSON；stdout 输出 JSON（如 `hookSpecificOutput.additionalContext`）注入上下文|
|事件名|`trigger` 字段|写进事件 key 名，如 `UserPromptSubmit`、`PreToolUse`、`PostToolUse`、`Stop` 等|
|当前迁移情况|`mosi-auto-recall`（agent hook）|已转成 `UserPromptSubmit` 的 `command` hook：`~/.qoder/hooks/mosi-auto-recall.mjs`，直接调 Hindsight recall 并注入 `additionalContext`|

### 5. MCP

|项|Kiro|Qoder|
|---|---|---|
|配置位置|`~/.kiro/settings/mcp.json` 的 `mcpServers`|`~/.qoder/settings.json` 的 `mcpServers`|
|字段|`command`/`args`/`env`/`url`/`disabled`/`disabledTools`/`autoApprove`|`command`/`args`/`env`/`cwd`/`url`/`disabled`/`timeout`（`disabledTools`、`autoApprove` 不适用）|
|工具命名|`mcp_<server>_<tool>`，如 `mcp_hindsight_tailscale_recall`|`mcp__<server>__<tool>`，如 `mcp__hindsight__recall`|
|客户端类型|stdio / remote|stdio / Streamable HTTP / SSE 等由 Qoder 管理|
|启用/禁用|`disabled: true/false`|同样 `disabled`，Desktop 里也可在连接器面板开关|
|当前迁移结果|—|`hindsight`、`g` 已启用可用；其余 7 个按原状态禁用|

聚焦表格后，使用 ← / → 查看更多列

## 三、当前 Qoder 用户级配置清单

|目录/文件|当前内容|
|---|---|
|`~/.qoder/rules/`|6 个：`mosi-work-modes.md`、`powershell-命令规范.md`（always_on）；`mosi-memory-usage.md`、`平台接口文档查阅规范.md`（model_decision）；`g-frontend-rules.md`、`商品刊登校验同步规范.md`（glob）|
|`~/.qoder/skills/`|27 个目录，其中 26 个是带 `SKILL.md` 的有效 Skill；`ticket/` 只有模板文件|
|`~/.qoder/agents/`|`mosi-code-reviewer.md`、`mosi-debugger.md`|
|`~/.qoder/hooks/`|`mosi-auto-recall.mjs`|
|`~/.qoder/settings.json`|`mcpServers`（9 个条目）+ `hooks.UserPromptSubmit`（自动记忆检索）+ `enabledPlugins`|
|`~/.qoder/ssh-servers.json`|从 Kiro 抄过来的 SSH 配置（ssh MCP 禁用中）|
|项目根 `AGENTS.md`|保持原样，未修改（团队共享）|

## 四、对你从 Kiro 迁移过来最需要注意的差异

1. **路径变了**：Kiro 看 `.kiro/`，Qoder 看 `.qoder/`；个人配置务必放 `~/.qoder/`，放仓库 `.qoder/` 会变成团队共享。
2. **规则关键词变了**：`inclusion` → `trigger`，`fileMatchPattern` → `glob`。
3. **工具名变了**：Kiro 的 `read_file`/`str_replace`/`fileSearch`/`execute_pwsh`/`invoke_sub_agent` 在 Qoder 里分别是 `Read`/`Edit`/`Glob`/`Bash`/`Agent`；旧配置里残留的工具名不会报错，但模型会照着做无效操作。
4. **MCP 工具名变了**：`mcp_hindsight_tailscale_recall` 这类旧名在 Qoder 要写成 `mcp__hindsight__recall`。已在迁移时全部替换。
5. **Hook 机制变了**：Kiro 的 agent hook 靠模型判断；Qoder 更适合写确定性 `command` 脚本，通过 stdout 返回 `additionalContext` 注入上下文。
6. **Qoder 多了 `AGENTS.md` 静态记忆和用户级 skills/agents/rules**：用户级配置跨项目生效，正好适合你这种“个人配置不入库”的用法。
7. **项目级 `.qoder/` 是团队共享的**：若以后有想团队共享的规则/技能，才放入仓库 `.qoder/` 并提交；个人内容放 `~/.qoder/`。