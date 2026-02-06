# OpenClaw 子 Agent 报告 (Sub-agent)

一句话定位：OpenClaw 的 sub-agent 是由 `sessions_spawn` 生成的“隔离会话后台执行单元”。它使用更精简的 system prompt（`PromptMode=minimal`），并且在工具层面有默认 deny 护栏：**不给它会话编排/运维/记忆检索/调度类能力**，让它更像专注执行的 worker。

## 1. 身份与系统提示词 (Identity & Prompt)

权威来源：`openclaw/src/agents/system-prompt.ts`（`buildAgentSystemPrompt()`）

sub-agent 通常使用 `PromptMode=minimal`。相对主 Agent（full），它的系统提示词仍然是同一个拼装器，但大量段落会被 `isMinimal` 分支直接跳过。按拼接顺序提炼重点如下：

### 1.1 System prompt 到底“动态拼装”了什么？

不是只有 `## Tooling` 是动态的。`buildAgentSystemPrompt()` 的输出可以理解成：

- **固定骨架**：Identity + 一套固定章节标题顺序
- **动态开关**：由 `promptMode`（full/minimal/none）与运行时参数决定“哪些章节出现”
- **动态填充**：同一章节里填入运行时信息（workspace 路径、sandbox 状态、工具清单、注入文件内容、runtime 行等）

sub-agent 的关键在于：**PromptMode=minimal 会“跳过一大批章节”，但剩下的章节里仍然有大量运行时动态字段。**

### 1.2 sub-agent 实际可能看到的 system prompt 章节（按输出顺序逐条列出）

下面按 `buildAgentSystemPrompt()` 的真实拼接顺序列出所有章节，并标注：

- **minimal 是否会出现**
- **哪些字段是动态的**
- **触发条件**

> 约定：PromptMode=none 时只有一句身份行，其余全无（这里不展开）。

#### (1) 身份行（无标题）

- **出现**：always（只要 `promptMode !== "none"`）
- **内容**：固定 `You are a personal assistant running inside OpenClaw.`

#### (2) `## Tooling`

- **minimal 是否出现**：会
- **动态内容**：
  - 工具清单 `toolLines`：由“装配后的 tools”再经 policy 过滤得到（每次 run 可能不同）
  - 工具 summary：来自 tool 的 `description/label`（tool 本身可被配置/插件改变）
- **触发条件**：always（`promptMode !== "none"`）

#### (3) `## Tool Call Style`

- **minimal 是否出现**：会
- **动态内容**：基本固定（主要是行为规范文本）
- **触发条件**：always

#### (4) `## Safety`

- **minimal 是否出现**：会
- **动态内容**：基本固定（安全宪法式约束）
- **触发条件**：always

#### (5) `## OpenClaw CLI Quick Reference`

- **minimal 是否出现**：会
- **动态内容**：基本固定（提示不要编造命令、常用 gateway 子命令）
- **触发条件**：always

#### (6) `## Skills (mandatory)`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：skillsPrompt（XML 技能清单）是否为空 + 内容
- **触发条件**：`promptMode=full` 且 `skillsPrompt` 非空

#### (7) `## Memory Recall`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：
  - 是否出现取决于 tools 里是否包含 `memory_search/memory_get`
  - citations 模式取决于 `cfg.memory.citations`
- **触发条件**：`promptMode=full` 且 tools 含 `memory_search`/`memory_get`

#### (8) `## OpenClaw Self-Update`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：是否出现取决于是否有 `gateway` 工具
- **触发条件**：`promptMode=full` 且 tools 含 `gateway`

#### (9) `## Model Aliases`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：alias lines（来自运行时模型别名配置）
- **触发条件**：`promptMode=full` 且 `modelAliasLines.length > 0`

#### (10) `If you need the current date... run session_status`

- **minimal 是否出现**：会（注意：这行不受 isMinimal 控制）
- **动态内容**：是否出现取决于 `userTimezone` 是否存在
- **触发条件**：传入了 `userTimezone`

#### (11) `## Workspace`

- **minimal 是否出现**：会
- **动态内容**：
  - `Your working directory is: <workspaceDir>`
  - `workspaceNotes`（可注入多条运行时备注）
- **触发条件**：always

#### (12) `## Documentation`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：`docsPath`（本地 docs 路径）与一组固定链接
- **触发条件**：`promptMode=full` 且 `docsPath` 非空

#### (13) `## Sandbox`

- **minimal 是否出现**：会（只要 sandbox enabled）
- **动态内容**：sandboxInfo（workspace 只读/挂载点/browser bridge/noVNC/host browser allow/elevated 等）
- **触发条件**：`sandboxInfo.enabled === true`

#### (14) `## User Identity`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：owner numbers 汇总行（`Owner numbers: ...`）
- **触发条件**：`promptMode=full` 且 ownerLine 存在

#### (15) `## Current Date & Time`

- **minimal 是否出现**：会（如果传了 timezone）
- **动态内容**：`Time zone: <userTimezone>`
- **触发条件**：`userTimezone` 非空

#### (16) `## Workspace Files (injected)`

- **minimal 是否出现**：会
- **动态内容**：标题固定，但“实际注入哪些文件”由后面的 `# Project Context` 决定
- **触发条件**：always

#### (17) `## Reply Tags`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：固定说明文本
- **触发条件**：`promptMode=full`

#### (18) `## Messaging`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：
  - `message` 工具是否存在会决定是否注入 `### message tool` 子段
  - inline buttons 是否启用取决于 runtime capabilities
  - messageToolHints 可追加渠道提示
- **触发条件**：`promptMode=full`

#### (19) `## Voice (TTS)`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：`ttsHint` 文本（若存在）
- **触发条件**：`promptMode=full` 且 `ttsHint` 非空

#### (20) `## Subagent Context`

- **minimal 是否出现**：可能出现（取决于有没有 extraSystemPrompt）
- **动态内容**：`extraSystemPrompt`（由上游把“请求者信息/任务上下文”塞进来）
- **触发条件**：`extraSystemPrompt` 非空（且标题在 minimal 下固定是 `## Subagent Context`；full 下是 `## Group Chat Context`）

#### (21) `## Reactions`（可选）

- **minimal 是否出现**：可能出现
- **动态内容**：`reactionGuidance`（level/channel 不同生成不同指导文本）
- **触发条件**：传入了 `reactionGuidance`

#### (22) `## Reasoning Format`（可选）

- **minimal 是否出现**：可能出现
- **动态内容**：`reasoningTagHint` 触发的强制格式说明（要求 `<think>...</think><final>...</final>`）
- **触发条件**：上游传入 `reasoningTagHint=true`

#### (23) `# Project Context`（可选，但非常关键）

- **minimal 是否出现**：可能出现（只要有 contextFiles）
- **动态内容**：
  - `The following project context files have been loaded:`
  - 若包含 `SOUL.md` 会追加“体现 persona/语气”的强提示
  - 对每个文件输出 `## <path>` + 原文内容（内容完全动态）
- **触发条件**：`contextFiles.length > 0`

#### (24) `## Silent Replies`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：静默 token（`NO_REPLY`）与规则
- **触发条件**：`promptMode=full`

#### (25) `## Heartbeats`

- **minimal 是否出现**：不会（minimal 直接跳过）
- **动态内容**：`heartbeatPrompt`（心跳匹配字符串）会被注入进提示词
- **触发条件**：`promptMode=full`

#### (26) `## Runtime`

- **minimal 是否出现**：会（总在结尾）
- **动态内容**：
  - `Runtime: agent=... | host=... | repo=... | os=... | node=... | model=... | channel=... | capabilities=... | thinking=...`
  - `Reasoning: <level>`
- **触发条件**：always

结论：sub-agent 虽然 minimal，但动态拼装至少包含 **工具清单、workspace、sandbox、注入的上下文文件、extra subagent context、runtime 行** 这些关键变量；不是只有 Tooling 会变。

## 2. 工具系统 (可调用工具)

权威来源（子代理默认 deny）：

- `openclaw/src/agents/pi-tools.policy.ts`（`DEFAULT_SUBAGENT_TOOL_DENY`）

sub-agent 的默认 deny（核心护栏）包括：

- **会话编排**：`sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`
- **系统/运维**：`gateway`, `agents_list`, `whatsapp_login`
- **状态与调度**：`session_status`, `cron`
- **记忆检索**：`memory_search`, `memory_get`

含义：

- 子代理不能“再 spawn 子代理”、也不能自由浏览/操控其他 session。
- 子代理不能做 gateway 运维、不能做 cron 调度。
- 子代理不被允许直接读长期记忆（主 agent 应把必要上下文写进 spawn prompt）。

通常 sub-agent 仍然会保留用于执行的工具（具体以运行时 policy 过滤为准）：

- Filesystem：`read/write/edit`（sandbox ro 时会裁掉写工具）
- Runtime：`exec/process`（用于跑命令与后台管理）
- 以及部分非编排类 OpenClaw 原生工具（是否保留取决于 profile/allow/deny）

## 3. 可调用 Sub-agent (含用途)

sub-agent **不能**再调用 sub-agent：

- 工具层面：默认 deny `sessions_spawn`
- 运行时层面：`sessions_spawn` 工具本身也会拒绝来自 sub-agent session 的调用

权威来源：`openclaw/src/agents/tools/sessions-spawn-tool.ts`

因此 sub-agent 的“用途”更聚焦：

- 拿到明确任务与必要上下文后，执行（读写文件、跑命令、产出结论）
- 等待完成后由主流程做 announce/汇总

## 4. Hook (生命周期钩子与作用)

sub-agent 同样会经过工具包装层，因此：

- **`before_tool_call` 插件 hook**依旧会在每次工具调用前运行（可 block/patch 参数）
  - 来源：`openclaw/src/agents/pi-tools.before-tool-call.ts`

但“内置 hooks（/new /reset 等 command events）”更多发生在主会话/网关事件上，sub-agent 通常只是被动执行者。

## 5. Skills (可加载技能与作用)

技能系统在运行时依然可能被加载（技能本身属于 OpenClaw 的 workspace/managed/bundled 机制），但有两个关键点：

- 在 `PromptMode=minimal` 下，system prompt 默认不注入 Skills 指导段落（不会强提示“先看 available_skills 再读 SKILL.md”）。
- 是否仍然把“技能列表 XML”注入 prompt，取决于调用方是否把 `skillsPrompt` 传入以及 promptMode；minimal 默认会跳过该段落。

权威来源：

- `openclaw/src/agents/system-prompt.ts`（`buildSkillsSection()`：minimal 直接返回空）
- `openclaw/docs/tools/skills.md`、`openclaw/src/agents/skills/workspace.ts`（技能来源、优先级、gating 规则）
