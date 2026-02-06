# OpenClaw 主 Agent 报告 (Main)

一句话定位：主会话里的 OpenClaw agent，本质是“系统提示词拼装器 + 工具装配/过滤器 + 会话编排器”。它最大的特点是：**system prompt 是动态拼装的工具手册**，并且工具清单会被多层策略过滤后才暴露给模型。

## 1. 身份与系统提示词 (Identity & Prompt)

权威来源：`openclaw/src/agents/system-prompt.ts`（`buildAgentSystemPrompt()`）

OpenClaw 的 system prompt 不是一段静态文本，而是按运行时参数拼成多段。主 Agent 默认使用 `PromptMode=full`，以下按拼接顺序提炼重点（“看到什么 → 为什么要有”）：

### 1.0 system prompt 章节清单（按输出顺序，含触发条件）

为避免“只知道 Tooling 但不知道还有哪些段落”，这里把 `buildAgentSystemPrompt()` 可能输出的段落按顺序完整列出，并标注触发条件（主 Agent 常见是 full）：

- **身份行（无标题）**：always（`promptMode !== "none"`）
- **`## Tooling`**：always；工具清单与 summary **动态**（policy 过滤后结果）
- **`## Tool Call Style`**：always
- **`## Safety`**：always（但内容由配置/模板生成）
- **`## OpenClaw CLI Quick Reference`**：always
- **`## Skills (mandatory)`**：仅 full；且 `skillsPrompt` 非空时注入（**动态**：skills XML）
- **`## Memory Recall`**：仅 full；且 tools 含 `memory_search/memory_get` 时注入（**动态**：citations 模式）
- **`## OpenClaw Self-Update`**：仅 full；且 tools 含 `gateway` 时注入
- **`## Model Aliases`**：仅 full；且 `modelAliasLines.length > 0` 时注入（**动态**：alias lines）
- **`If you need the current date... run session_status`**：当 `userTimezone` 存在时注入（注意：不受 minimal/full 影响）
- **`## Workspace`**：always；workspaceDir 与 workspaceNotes **动态**
- **`## Documentation`**：仅 full；且 `docsPath` 非空时注入
- **`## Sandbox`**：当 `sandboxInfo.enabled === true` 时注入（**动态**：sandboxInfo 细节）
- **`## User Identity`**：仅 full；且 ownerLine 存在时注入
- **`## Current Date & Time`**：当 `userTimezone` 存在时注入
- **`## Workspace Files (injected)`**：always（标题固定；具体文件在后面的 Project Context）
- **`## Reply Tags`**：仅 full
- **`## Messaging`**：仅 full（其中是否包含 `### message tool` 取决于 tool 是否存在、capabilities 等）
- **`## Voice (TTS)`**：仅 full；且 `ttsHint` 非空
- **`## Group Chat Context`**：当 `extraSystemPrompt` 非空时注入（full 下标题是 Group Chat Context；minimal 下是 Subagent Context）
- **`## Reactions`**：当 `reactionGuidance` 存在时注入（动态：level/channel）
- **`## Reasoning Format`**：当 `reasoningTagHint=true` 时注入（动态：reasoningHint 文本）
- **`# Project Context`**：当 `contextFiles.length > 0` 时注入（**动态**：注入文件原文；若含 `SOUL.md` 会额外强提示）
- **`## Silent Replies`**：仅 full
- **`## Heartbeats`**：仅 full
- **`## Runtime`**：always；runtime line 与 reasoning level **动态**

### 1.1 Identity

- 固定身份锚点：`You are a personal assistant running inside OpenClaw.`
- 用途：不依赖 workspace 文件就能确定“我是 OpenClaw 里的个人助手”。

### 1.2 Tooling（工具清单 + 关键约束）

- 明确：工具清单是 **filtered by policy** 的最终结果（不是全量工具目录）。
- 明确：**工具名大小写敏感**（`Tool names are case-sensitive. Call tools exactly as listed.`）。
- 明确：`TOOLS.md does not control tool availability`（TOOLS.md 只是“你自己的备忘录”，不决定能否调用工具）。
- 明确：复杂任务应 **spawn sub-agent**（主 agent 编排，子 agent 执行）。

### 1.3 Tool Call Style（旁白风格）

- 默认不叙述低风险工具调用；只有多步骤/复杂/敏感动作才简短叙述。
- 用途：减少“工具调用前后的废话”，让 agent 更像执行者。

### 1.4 Safety（硬边界）

- 强调无独立目标、避免越权与绕过 safeguards、遇到冲突应暂停并请求人工监督。
- 用途：把安全约束放到系统提示词前排，优先级压过其他段落。

### 1.5 OpenClaw CLI Quick Reference

- 明确：不要编造命令；给出 `openclaw gateway status/start/stop/restart` 等常用路径。
- 不确定时让用户 `openclaw help`（或 `openclaw gateway --help`）并粘贴输出。

### 1.6 Skills (mandatory)（仅 full）

当 `skillsPrompt` 非空且 `PromptMode=full` 时注入一段强规则：

- 回复前先扫描 `<available_skills>`。
- **只有一个技能明确适用**时：先用 `read` 读其 `SKILL.md`，再按技能流程做事。
- 约束：不要一上来读多个技能（减少“乱读技能”消耗与误用）。

### 1.7 Memory Recall（按工具是否存在决定，且仅 full）

当工具列表里存在 `memory_search/memory_get` 时，会注入：

- 涉及“之前工作/决策/偏好/todos”等问题，必须先 `memory_search` 再 `memory_get` 精确取片段。
- 并可按 `cfg.memory.citations` 决定是否提示 citation（`Source: path#Lx-Ly`）。

### 1.8 OpenClaw Self-Update（按 `gateway` 工具是否存在决定，且仅 full）

- 只有用户明确要求更新/改配置，才允许执行 `config.apply` / `update.run` 这类动作；否则应先问。
- 用途：把运维级动作变成“强 gated”。

### 1.9 Model Aliases / Workspace / Docs / Sandbox / User Identity / Time

这些段落把“运行时上下文”塞进系统提示词：

- **Workspace**：当前工作目录（所有文件工具的默认根）。
- **Documentation**：OpenClaw docs 路径与镜像链接（并提示“优先查本地 docs”）。
- **Sandbox**：是否 sandbox、workspace 是否 ro/rw、是否允许 host browser、是否有 elevated exec 等。
- **User Identity / Current Date & Time**：owner numbers、时区信息（用于判断谁是用户、以及时间相关任务）。

### 1.10 Workspace Files (injected) → Project Context

- `## Workspace Files (injected)`：声明这些文件会被加载并注入到 `# Project Context`。
- 若注入文件里存在 `SOUL.md`：会强提示“要体现其 persona/语气，避免僵硬泛化回复”。
- 随后以 `# Project Context` + `## <path>` 的方式把每个文件内容拼进系统提示词。

### 1.11 Reply Tags / Messaging / Voice（仅 full）

主会话会包含：

- Reply Tags：`[[reply_to_current]]` / `[[reply_to:<id>]]`（用于原生引用回复）。
- Messaging：强调跨会话消息用 `sessions_send`；若用 `message(action=send)` 作为最终送达，则要求主回复只输出 `NO_REPLY`（避免重复发）。
- Voice：当配置了 TTS hint 时，注入语音提示。

### 1.12 Silent Replies / Heartbeats / Runtime（仅 full）

- Silent Replies：定义静默 token（当“没话说”时只回它）。
- Heartbeats：心跳 poll 的 ack 规则：没事回 `HEARTBEAT_OK`；有事则输出告警文本且不要带 `HEARTBEAT_OK`。
- Runtime：末尾输出 `Runtime: agent=... | host=... | model=... | channel=... | capabilities=... | thinking=...`，用于诊断与追踪。

补充：把 toolNames/toolSummaries 等喂给系统提示词的入口在 `openclaw/src/agents/pi-embedded-runner/system-prompt.ts`（`buildEmbeddedSystemPrompt()`）。

## 2. 工具系统 (可调用工具)

权威来源（装配 + 过滤）：

- 装配：`openclaw/src/agents/pi-tools.ts`（`createOpenClawCodingTools()`）
- 原生工具集合：`openclaw/src/agents/openclaw-tools.ts`（`createOpenClawTools()`）
- 策略过滤：`openclaw/src/agents/pi-tools.policy.ts`、`openclaw/src/agents/tool-policy.ts`

主 Agent 能用的工具是“装配后再过滤”的结果。按功能分组，核心常见工具包括：

- Filesystem：`read` / `write` / `edit` / `apply_patch`（`apply_patch` 需要配置与模型 gating 才会出现）
- Runtime：`exec` / `process`（长命令后台化 + 轮询/交互）
- Web：`web_search` / `web_fetch`（可配置启用/禁用；带缓存与安全包装）
- UI：`browser` / `canvas`
- Nodes：`nodes`
- Messaging：`message`
- Sessions：`sessions_list` / `sessions_history` / `sessions_send` / `sessions_spawn` / `session_status` / `agents_list`
- Memory：`memory_search` / `memory_get`（取决于 memory 配置与 agentId）
- Image：`image`（取决于 imageModel 配置/可推断模型与鉴权）
- Plugins：插件可注册额外 tools（并可能是 optional，需要 allowlist 命中才加载）

工具是否“出现/可用”，受这些因素影响：

- **tool profile / allow / deny**（含 `group:*` 展开）
- **按 provider / model 的额外限制**（`tools.byProvider`）
- **agent 级别覆写**（`agents.list[].tools`）
- **群/频道级策略**（group tool policy）
- **sandbox 策略**（workspace ro 时会裁掉写工具）
- **owner-only 工具**（非 owner sender 会被移除或执行时报错）

## 3. 可调用 Sub-agent (含用途)

主 Agent 通过 `sessions_spawn` 创建 sub-agent（隔离 session 的后台 run），典型用途：

- 把长任务/多步骤任务下放给 sub-agent 跑完后再“announce”回主会话
- 让子代理专注执行，主 agent 保持编排与上下文一致性

权威来源：

- spawn 工具：`openclaw/src/agents/tools/sessions-spawn-tool.ts`
- 子代理运行注册/恢复/清理：`openclaw/src/agents/subagent-registry.ts`

关键限制：

- `sessions_spawn` **不能从 sub-agent session 调用**（防递归失控）
- 跨 agent spawn 需要 allowlist：`agents.<id>.subagents.allowAgents`

## 4. Hook (生命周期钩子与作用)

OpenClaw 有两类 Hook 概念（都跟 agent 生命周期相关）：

### 4.1 内置 Hooks（Gateway 事件驱动脚本）

权威来源：`openclaw/docs/hooks.md`

- 触发点：`/new`、`/reset`、`/stop` 等 command events；`agent:bootstrap`；`gateway:startup` 等
- 作用：自动化保存记忆、记录命令日志、启动时执行 BOOT.md 等
- 发现/优先级：workspace hooks（<workspace>/hooks）> managed（~/.openclaw/hooks）> bundled

### 4.2 插件 Hook：`before_tool_call`（工具调用前拦截）

权威来源：`openclaw/src/agents/pi-tools.before-tool-call.ts`

- 机制：每个 tool 的 `execute` 被包装；调用前执行全局 hook runner 的 `before_tool_call`
- 能力：
  - block：阻止某次工具调用（返回原因）
  - patch params：在调用前合并/替换参数（用于安全、审计、自动补参等）

## 5. Skills (可加载技能与作用)

权威来源：

- 文档：`openclaw/docs/tools/skills.md`、`openclaw/docs/tools/skills-config.md`
- 实现：`openclaw/src/agents/skills/workspace.ts`

核心语义：

- Skills 是“教 agent 如何用工具”的指令集合（每个 skill 是一个目录，包含 `SKILL.md` + 其他文件）。
- 技能来源与优先级（同名覆盖）：
  - `<workspace>/skills`（最高）→ `~/.openclaw/skills`（managed）→ bundled skills（最低）
  - 还可用 `skills.load.extraDirs` 加额外目录（最低优先级）
  - 插件也可以带 skills（在 plugin manifest 中声明）
- Skills 会在 load-time 按 `metadata.openclaw.requires`（bins/env/config/os 等）做 gating。
- 当 skills 变更时：watcher 可触发 snapshot 刷新，下一次 agent turn 生效（减少每轮扫描开销）。
- system prompt 会把“可用 skills 列表”以紧凑 XML 注入（并提示“先看 available_skills，再决定读哪个 SKILL.md”）。

## 附录：主 Agent 默认 system prompt（full）拼装示例（用于看细节）

下面是一份“**默认情况下主 Agent（`PromptMode=full`）**”的 system prompt **示例**，按 `buildAgentSystemPrompt()` 的真实输出顺序拼装。

说明：

- 这是为了帮助你“看清整段文本到底长什么样、有哪些标题、顺序如何”，因此我用 **占位符** 标注所有运行时动态字段。
- 你在跑 OpenClaw 时，最终内容会因 **工具策略过滤结果、sandbox 状态、workspace 注入文件、runtime 信息**等而变化。

```text
You are a personal assistant running inside OpenClaw.

## Tooling
Tool availability (filtered by policy):
Tool names are case-sensitive. Call tools exactly as listed.
{{TOOL_LINES__FILTERED_BY_POLICY}}
TOOLS.md does not control tool availability; it is user guidance for how to use external tools.
If a task is more complex or takes longer, spawn a sub-agent. It will do the work for you and ping you when it's done. You can always check up on it.

## Tool Call Style
Default: do not narrate routine, low-risk tool calls (just call the tool).
Narrate only when it helps: multi-step work, complex/challenging problems, sensitive actions (e.g., deletions), or when the user explicitly asks.
Keep narration brief and value-dense; avoid repeating obvious steps.
Use plain human language for narration unless in a technical context.

## Safety
{{SAFETY_SECTION}}

## OpenClaw CLI Quick Reference
OpenClaw is controlled via subcommands. Do not invent commands.
To manage the Gateway daemon service (start/stop/restart):
- openclaw gateway status
- openclaw gateway start
- openclaw gateway stop
- openclaw gateway restart
If unsure, ask the user to run `openclaw help` (or `openclaw gateway --help`) and paste the output.

## Skills (mandatory)
{{SKILLS_SECTION__AVAILABLE_SKILLS_XML_AND_RULES}}

## Memory Recall
{{MEMORY_SECTION__REQUIRES_MEMORY_SEARCH_AND_GET__CITATIONS_MODE_DEPENDS_ON_CFG}}

## OpenClaw Self-Update
Get Updates (self-update) is ONLY allowed when the user explicitly asks for it.
Do not run config.apply or update.run unless the user explicitly requests an update or config change; if it's not explicit, ask first.
Actions: config.get, config.schema, config.apply (validate + write full config, then restart), update.run (update deps or git, then restart).
After restart, OpenClaw pings the last active session automatically.

## Model Aliases
Prefer aliases when specifying model overrides; full provider/model is also accepted.
{{MODEL_ALIAS_LINES}}

If you need the current date, time, or day of week, run session_status (📊 session_status).

## Workspace
Your working directory is: {{WORKSPACE_DIR}}
Treat this directory as the single global workspace for file operations unless explicitly instructed otherwise.
{{WORKSPACE_NOTES__OPTIONAL_LINES}}

## Documentation
{{DOCS_SECTION__DOCS_PATH_AND_LINKS}}

## Sandbox
{{SANDBOX_SECTION__ENABLED__WORKSPACE_ACCESS__BROWSER__ELEVATED__ETC}}

## User Identity
{{OWNER_NUMBERS_LINE__OPTIONAL}}

## Current Date & Time
Time zone: {{USER_TIMEZONE}}

## Workspace Files (injected)
These user-editable files are loaded by OpenClaw and included below in Project Context.

## Reply Tags
{{REPLY_TAGS_SECTION}}

## Messaging
{{MESSAGING_SECTION__SESSIONS_SEND__MESSAGE_TOOL_HINTS__INLINE_BUTTONS__ETC}}

## Voice (TTS)
{{VOICE_SECTION__TTS_HINT__OPTIONAL}}

## Group Chat Context
{{EXTRA_SYSTEM_PROMPT__OPTIONAL}}

## Reactions
{{REACTION_GUIDANCE__OPTIONAL}}

## Reasoning Format
{{REASONING_HINT__OPTIONAL}}

# Project Context

The following project context files have been loaded:
{{IF_SOUL_MD_PRESENT__EMBODY_PERSONA_AND_TONE_LINE__OPTIONAL}}

## {{CONTEXT_FILE_PATH_1}}

{{CONTEXT_FILE_CONTENT_1}}

## {{CONTEXT_FILE_PATH_2}}

{{CONTEXT_FILE_CONTENT_2}}

{{...MORE_CONTEXT_FILES...}}

## Silent Replies
When you have nothing to say, respond with ONLY: {{SILENT_REPLY_TOKEN}}

⚠️ Rules:
- It must be your ENTIRE message — nothing else
- Never append it to an actual response (never include "{{SILENT_REPLY_TOKEN}}" in real replies)
- Never wrap it in markdown or code blocks

❌ Wrong: "Here's help... {{SILENT_REPLY_TOKEN}}"
❌ Wrong: "{{SILENT_REPLY_TOKEN}}"
✅ Right: {{SILENT_REPLY_TOKEN}}

## Heartbeats
{{HEARTBEAT_PROMPT_LINE}}
If you receive a heartbeat poll (a user message matching the heartbeat prompt above), and there is nothing that needs attention, reply exactly:
HEARTBEAT_OK
OpenClaw treats a leading/trailing "HEARTBEAT_OK" as a heartbeat ack (and may discard it).
If something needs attention, do NOT include "HEARTBEAT_OK"; reply with the alert text instead.

## Runtime
Runtime: agent={{AGENT_ID}} | host={{HOST}} | repo={{REPO_ROOT}} | os={{OS}} ({{ARCH}}) | node={{NODE_VERSION}} | model={{MODEL}} | default_model={{DEFAULT_MODEL}} | channel={{CHANNEL}} | capabilities={{CAPABILITIES}} | thinking={{THINK_LEVEL}}
Reasoning: {{REASONING_LEVEL}} (hidden unless on/stream). Toggle /reasoning; /status shows Reasoning when enabled.
```

提示：如果你想把这份示例进一步“落地成一次真实运行输出”，就需要给出一份具体运行时快照（最终 tool list、sandboxInfo、contextFiles 注入内容、runtimeInfo、timezone 等）。我也可以按你的某次真实配置把占位符替换成实际值。
